## 一、整体架构 & 技术选型

### 1. 调用协议设计

1. **整体业务接口：JSON-RPC**

   * App / Web 前端 和 后端业务接口主要通过 **JSON-RPC over HTTP(S)** 通信。
   * 适合进行：

     * 账号登录 / 登出
     * 列表文件 / 搜索文件
     * 获取分享信息
     * 管理租户 / 子账号 / 配额
     * 查询上传任务状态等
   * 优点：

     * 接口语义统一（method + params）
     * 前后端可以方便自动生成客户端 SDK
     * 复杂业务（比如批量操作、事务性操作）可以统一走 JSON-RPC

2. **文件上传 / 下载接口：RESTful**

   * 文件流量大、需要浏览器 / 客户端直接使用 HTTP 流式上传/下载，因此单独用 RESTful：
   * 示例：

     * `POST   /api/v1/files/upload`         （初始化上传 / 获取上传URL）
     * `PUT    /api/v1/files/upload/{id}`    （真正的流式上传 / 分片上传）
     * `GET    /api/v1/files/{file_id}`      （下载文件 / 重定向到 S3 Pre-signed URL）
   * JSON-RPC 返回的结果中，只返回 **上传任务 id / 预签名 URL / 进度信息**，文件流本身走 REST。

> 简单理解：
>
> * **控制面（Control Plane）** → JSON-RPC
> * **数据面（Data Plane，文件流）** → REST

---

### 2. 后端存储

1. **对象存储：S3 / S3 兼容**

   * 所有 **原始文件 & 缩略图** 都存放在 S3。
   * 建议按以下方式组织：

     * Bucket 示例：`app-media-prod`
     * Key 结构：

       * 原始文件：`{user_id}/{yyyy}/{mm}/{dd}/{uuid}_orig`
       * 缩略图：`{user_id}/{yyyy}/{mm}/{dd}/{uuid}_thumb_{size}`
   * 使用 **Server-side Encryption（SSE）** 或 客户端加密（视安全需求而定）。
   * 上传/下载统一通过 **Pre-signed URL** 或 网关中转。

2. **元数据存储：PostgreSQL**

   * 负责存储：

     * 应用基础信息（名称、Logo、配置等）
     * 文件元数据（文件名、MIME、大小、所属用户、S3 Key 等）
     * 缩略图的引用信息
     * 分享记录（分享链接、密码、过期时间、下载次数限制）
     * 用户、配额信息
   * 事务性要求强、需要复杂查询，用 PG 比较合适。

---

## 二、核心数据模型（PG 设计草案）

只列核心表（字段可后续细化）：

1. **app_info（应用信息）**

   * `id`
   * `app_name`                 // 应用名称
   * `app_logo_url`             // 应用 Logo URL
   * `app_description`          // 应用描述
   * `max_file_size_bytes`      // 单文件大小限制
   * `allowed_mime_types`       // 允许的文件类型（JSON 数组）
   * `created_at`, `updated_at`

2. **users（用户）**

   * `id`
   * `username`
   * `password_hash`
   * `role`                     // admin / user
   * `user_quota_bytes`         // 用户配额上限
   * `used_bytes`               // 已使用空间
   * `is_active`
   * `created_at`, `updated_at`

3. **files（文件元数据，逻辑文件）**

   * `id`
   * `owner_user_id`
   * `parent_folder_id`         // 目录结构，可后续支持
   * `filename`
   * `mime_type`
   * `size_bytes`
   * `s3_key`                   // 对应 S3 中的实际对象 key
   * `has_thumbnail`            // 是否有缩略图（图片/视频）
   * `is_deleted`               // 软删除
   * `created_at`, `updated_at`

4. **file_thumbnails（缩略图元数据）**

   * `id`
   * `file_id`
   * `size_type`                // small / medium / large
   * `s3_key`                   // 缩略图在 S3 的 key
   * `width`, `height`
   * `created_at`

5. **shares（分享记录）**

   * `id`
   * `file_id`
   * `share_code`               // 用于生成分享链接的短码，例如 a-z0-9 8位
   * `is_public`                // 是否公开（true = 无密码）
   * `password_hash`            // 有密码时存 hash
   * `max_download_times`       // 最大下载次数（null = 不限制）
   * `downloaded_times`         // 当前已下载次数
   * `expire_at`                // 分享过期时间（可选）
   * `created_at`, `created_by`

6. **upload_sessions（上传会话，可选，为断点续传/大文件做准备）**

   * `id`
   * `user_id`
   * `file_temp_name`
   * `total_size_bytes`
   * `uploaded_bytes`
   * `status`                   // init / uploading / completed / failed
   * `s3_key_temp`              // 临时对象 KEY（如使用 S3 multipart upload）
   * `created_at`, `updated_at`

---

## 三、功能设计（S01 版本）

### S01-1. 文件上传与下载

#### 上传（REST）

1. **初始化上传（JSON-RPC + REST 结合）**

   * JSON-RPC 方法：`file.initUpload`
   * 入参：

     * `filename`
     * `mime_type`
     * `size_bytes`
   * 校验：

     * 当前用户 **剩余配额** 是否足够
   * 返回：

     * `upload_session_id`
     * 若使用 S3 直传：返回 pre-signed URL 或 multipart upload 信息

2. **执行上传（RESTful）**

   * `PUT /api/v1/upload/{upload_session_id}`
   * 请求头中带上 JWT / Token 或者在初始化阶段已绑定。
   * 后端将流转发或客户端直接传 S3（后端只负责签名）。

3. **完成上传**

   * JSON-RPC 方法：`file.completeUpload`
   * 后端：

     * 根据 `upload_session` 信息，在 PG 的 `files` 表中插入记录
     * 更新 `users.used_bytes`
     * 若为图片或视频，加入 “生成缩略图” 任务队列

#### 下载（REST）

1. **私有文件下载**

   * `GET /api/v1/files/{file_id}`
   * 身份认证：用户需登录，且必须是文件所有者或管理员。
   * 后端：

     * 查询 `files` 元数据，校验权限
     * 生成 S3 pre-signed URL / 或直接流式返回
     * 若是缩略图下载，则还需支持 `GET /api/v1/files/{file_id}/thumbnail?size=small`

---

### S01-2. 图片缩略图生成

1. **触发机制**

   * 在 `file.completeUpload` 中，如果 `mime_type` 是图片（或后续支持视频首帧缩略图），则：

     * 写入消息队列
     * 消息内容包含：`file_id`, `s3_key`, `tenant_id`, `desired_sizes[...]`

2. **处理服务（Thumbnail Worker）**

   * 独立的后台进程/服务：

     * 从 S3 下载原图
     * 使用图像处理库（如 Go 的 imaging / bimg）生成缩略图
     * 上传缩略图到 S3，生成对应 `s3_key`
     * 在 `file_thumbnails` 表中插入记录
     * 将 `files.has_thumbnail` 置为 true

3. **前端展示**

   * 文件列表 API 返回文件时，如果 `has_thumbnail = true`，同时提供缩略图 URL（或再调用接口获取）。
   * 缩略图URL可以是后端的 `/thumbnail` 接口，内部转为 S3 pre-signed URL。

---

### S01-3. 文件分享功能

支持三种模式：

1. **public 无密码分享**

   * 创建分享：

     * JSON-RPC：`share.create`
     * 入参：

       * `file_id`
       * `mode = "public"`
       * 可选：`expire_at`, `max_download_times`
     * 服务端：

       * 生成 `share_code`
       * 在 `shares` 表写入一条记录，`is_public = true`
     * 返回：

       * 分享链接：`https://app-domain.com/s/{share_code}`

2. **有密码分享**

   * 创建分享时：

     * `mode = "protected"`
     * `password_plain`（明文密码，仅用于本次请求）
   * 服务端：

     * 对 `password_plain` 做 hash 后存到 `password_hash`
   * 访问流程：

     * 访问 `/s/{share_code}` 时，前端先展示输入密码页面
     * 用户提交密码：

       * JSON-RPC：`share.verifyPassword`
       * 校验通过后，发放一个短期访问 token 或在当前 session 标记已通过
     * 下载 / 预览文件时：

       * 后端检查该 session / token 是否已校验密码

3. **限制下载次数**

   * `shares.max_download_times` & `shares.downloaded_times`
   * 每次通过分享链接下载文件之前：

     * 检查 `downloaded_times < max_download_times`
     * 若超出：返回分享已失效
   * 下载成功后：

     * `downloaded_times = downloaded_times + 1`

---

### S01-4. 管理后台设计

#### 单一管理员模型

* 系统采用单一管理员架构，只有一个 **admin 用户** 负责管理所有普通用户。

#### 后台 admin 账号

1. **admin 账号初始化**

   * admin 账号在系统首次启动时通过配置文件初始化（例如 `config.yml`）：

     * `bootstrap_admin.username`
     * `bootstrap_admin.password_hash`
   * 或在数据库中设置第一个 `role = 'admin'` 的用户。

2. **admin 管理功能**

   * admin 用户（`users.role = 'admin'`）拥有以下权限：

     * 创建普通用户
     * 为用户设置 `user_quota_bytes`
     * 冻结 / 启用用户账户
     * 设置应用基础信息（名称、Logo、配置等）
     * 查看所有用户的文件和使用情况
   * JSON-RPC 接口示例：

     * `admin.createUser` - 创建用户
     * `admin.updateUserQuota` - 更新用户配额
     * `admin.listUsers` - 列出所有用户
     * `admin.updateAppInfo` - 更新应用信息

3. **应用信息管理**

   * admin 可以通过 JSON-RPC 接口管理应用基础信息：

     * `admin.updateAppInfo` - 更新应用信息
       * 入参：`app_name`, `app_logo_url`, `app_description`, `max_file_size_bytes`, `allowed_mime_types`
     * `app.getInfo` - 获取应用信息（公开接口，无需登录）
       * 返回：`app_name`, `app_logo_url`, `app_description` 等

4. **配额控制**

   * 创建文件前，检查：

     * `user.used_bytes + file_size <= user.user_quota_bytes`
   * 上传完成后：

     * 更新用户的 `used_bytes`

---

## 四、JSON-RPC 接口示例（只列几个典型）

```jsonc
// 获取应用信息（公开接口）
{
  "jsonrpc": "2.0",
  "method": "app.getInfo",
  "params": {},
  "id": 1
}
// 返回示例
{
  "jsonrpc": "2.0",
  "result": {
    "app_name": "PocketCloud",
    "app_logo_url": "https://cdn.example.com/logo.png",
    "app_description": "简单易用的文件分享工具",
    "max_file_size_bytes": 104857600,  // 100MB
    "allowed_mime_types": ["image/*", "video/*", "application/pdf"]
  },
  "id": 1
}

// 登录
{
  "jsonrpc": "2.0",
  "method": "auth.login",
  "params": {
    "username": "user1",
    "password": "******"
  },
  "id": 2
}

// 初始化上传
{
  "jsonrpc": "2.0",
  "method": "file.initUpload",
  "params": {
    "filename": "photo.jpg",
    "mime_type": "image/jpeg",
    "size_bytes": 345678
  },
  "id": 3
}

// 创建分享
{
  "jsonrpc": "2.0",
  "method": "share.create",
  "params": {
    "file_id": "xxxxxxxx",
    "mode": "protected",
    "password": "123456",
    "max_download_times": 5
  },
  "id": 4
}

// admin 创建用户
{
  "jsonrpc": "2.0",
  "method": "admin.createUser",
  "params": {
    "username": "newuser",
    "password": "******",
    "user_quota_bytes": 10737418240  // 10GB
  },
  "id": 5
}

// admin 更新应用信息
{
  "jsonrpc": "2.0",
  "method": "admin.updateAppInfo",
  "params": {
    "app_name": "PocketCloud",
    "app_logo_url": "https://cdn.example.com/new-logo.png",
    "app_description": "全新的文件分享体验",
    "max_file_size_bytes": 209715200,  // 200MB
    "allowed_mime_types": ["image/*", "video/*", "application/*"]
  },
  "id": 6
}
```

（实际定义可以再细化成 API 文档）

---

## 五、S01 版本范围 & 后续扩展

### S01 范围（必须完成）

1. ✅ 文件上传下载（含配额校验）
2. ✅ 图片缩略图生成 & 展示接口
3. ✅ 文件分享（无密码 / 有密码 / 下载次数限制）
4. ✅ 单一管理员模型

   * admin 账号从配置文件初始化
   * admin 创建用户 & 设置空间配额
   * admin 管理应用基础信息
5. ✅ 应用信息接口

   * `app.getInfo` - 获取应用名称、Logo、配置等
   * `admin.updateAppInfo` - admin 更新应用信息
6. ✅ 基本的鉴权 / 授权（JWT / Session）

