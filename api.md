# PocketCloud API 文档

版本：v1.0
最后更新：2025-11-23

## 目录

- [概述](#概述)
- [认证机制](#认证机制)
- [通用约定](#通用约定)
- [错误码](#错误码)
- [公共接口](#公共接口)
- [认证接口](#认证接口)
- [用户接口](#用户接口)
- [文件管理接口](#文件管理接口)
- [分享接口](#分享接口)
- [Admin 接口](#admin-接口)
- [RESTful 接口](#restful-接口)

---

## 概述

PocketCloud API 采用混合架构设计：

- **JSON-RPC 2.0**：用于业务逻辑接口（账号、文件管理、分享等）
- **RESTful**：用于文件上传/下载等数据流操作

### 基础 URL

- **JSON-RPC**：`https://api.example.com/api/v1/rpc`
- **RESTful**：`https://api.example.com/api/v1/`

---

## 认证机制

### JWT Token 认证

大部分接口需要在请求头中携带 JWT Token：

```http
Authorization: Bearer <jwt_token>
```

### Token 获取流程

1. 调用 `auth.login` 获取 access_token 和 refresh_token
2. 使用 access_token 访问受保护接口
3. access_token 过期后，使用 refresh_token 调用 `auth.refreshToken` 获取新 token

### Token 有效期

- **access_token**：2 小时
- **refresh_token**：7 天

---

## 通用约定

### JSON-RPC 请求格式

```jsonc
{
  "jsonrpc": "2.0",
  "method": "方法名",
  "params": {
    // 参数对象
  },
  "id": 1  // 请求 ID，可以是数字或字符串
}
```

### JSON-RPC 响应格式

**成功响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    // 返回数据
  },
  "id": 1
}
```

**错误响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32600,
    "message": "错误描述",
    "data": {
      // 额外错误信息（可选）
    }
  },
  "id": 1
}
```

### 分页参数

需要分页的接口统一使用以下参数：

```jsonc
{
  "page": 1,        // 页码，从 1 开始
  "page_size": 20   // 每页数量，最大 100
}
```

分页响应格式：

```jsonc
{
  "items": [],           // 数据列表
  "total": 100,          // 总数量
  "page": 1,             // 当前页码
  "page_size": 20,       // 每页数量
  "total_pages": 5       // 总页数
}
```

---

## 错误码

### JSON-RPC 标准错误码

| 错误码 | 含义 | 描述 |
|--------|------|------|
| -32700 | Parse error | JSON 解析错误 |
| -32600 | Invalid Request | 无效请求 |
| -32601 | Method not found | 方法不存在 |
| -32602 | Invalid params | 无效参数 |
| -32603 | Internal error | 内部错误 |

### 业务错误码

| 错误码 | 含义 | 描述 |
|--------|------|------|
| 1000 | Unauthorized | 未登录或 token 无效 |
| 1001 | Permission Denied | 权限不足 |
| 1002 | Invalid Credentials | 用户名或密码错误 |
| 1003 | User Not Found | 用户不存在 |
| 1004 | User Already Exists | 用户已存在 |
| 1005 | User Inactive | 用户已被禁用 |
| 2000 | File Not Found | 文件不存在 |
| 2001 | Quota Exceeded | 配额不足 |
| 2002 | File Too Large | 文件过大 |
| 2003 | Invalid File Type | 不支持的文件类型 |
| 2004 | Upload Failed | 上传失败 |
| 3000 | Share Not Found | 分享不存在 |
| 3001 | Share Expired | 分享已过期 |
| 3002 | Share Password Required | 需要密码 |
| 3003 | Share Password Incorrect | 密码错误 |
| 3004 | Share Download Limit Exceeded | 下载次数已达上限 |
| 4000 | Invalid Parameter | 参数错误 |
| 4001 | Missing Parameter | 缺少必需参数 |

---

## 公共接口

### app.getInfo

获取应用基础信息（无需认证）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "app.getInfo",
  "params": {},
  "id": 1
}
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "app_name": "PocketCloud",
    "app_logo_url": "https://cdn.example.com/logo.png",
    "app_description": "简单易用的文件分享工具",
    "max_file_size_bytes": 104857600,
    "allowed_mime_types": [
      "image/*",
      "video/*",
      "application/pdf"
    ],
    "version": "1.0.0"
  },
  "id": 1
}
```

---

## 认证接口

### auth.login

用户登录

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "auth.login",
  "params": {
    "username": "user1",
    "password": "password123"
  },
  "id": 1
}
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 7200,
    "user": {
      "id": "uuid-1234",
      "username": "user1",
      "role": "user",
      "quota_bytes": 10737418240,
      "used_bytes": 1024000,
      "is_active": true,
      "created_at": "2025-01-01T00:00:00Z"
    }
  },
  "id": 1
}
```

**错误示例**：

```jsonc
{
  "jsonrpc": "2.0",
  "error": {
    "code": 1002,
    "message": "Invalid username or password"
  },
  "id": 1
}
```

---

### auth.logout

用户登出

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "auth.logout",
  "params": {},
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "success": true
  },
  "id": 1
}
```

---

### auth.refreshToken

刷新访问令牌

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "auth.refreshToken",
  "params": {
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "id": 1
}
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 7200
  },
  "id": 1
}
```

---

## 用户接口

### user.getProfile

获取当前用户信息

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "user.getProfile",
  "params": {},
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "id": "uuid-1234",
    "username": "user1",
    "role": "user",
    "quota_bytes": 10737418240,
    "used_bytes": 1024000,
    "available_bytes": 10736394240,
    "is_active": true,
    "created_at": "2025-01-01T00:00:00Z",
    "updated_at": "2025-01-01T00:00:00Z"
  },
  "id": 1
}
```

---

### user.updatePassword

修改密码

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "user.updatePassword",
  "params": {
    "old_password": "oldpass123",
    "new_password": "newpass456"
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "success": true
  },
  "id": 1
}
```

---

### user.getUsage

获取存储使用情况统计

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "user.getUsage",
  "params": {},
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "quota_bytes": 10737418240,
    "used_bytes": 1024000,
    "available_bytes": 10736394240,
    "file_count": 25,
    "usage_by_type": {
      "image": {
        "count": 15,
        "bytes": 512000
      },
      "video": {
        "count": 5,
        "bytes": 256000
      },
      "document": {
        "count": 5,
        "bytes": 256000
      }
    }
  },
  "id": 1
}
```

---

## 文件管理接口

### file.initUpload

初始化文件上传

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "file.initUpload",
  "params": {
    "filename": "photo.jpg",
    "mime_type": "image/jpeg",
    "size_bytes": 1024000,
    "parent_folder_id": null  // 可选，目录 ID
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "upload_session_id": "upload-uuid-1234",
    "upload_url": "https://api.example.com/api/v1/upload/upload-uuid-1234",
    "expires_at": "2025-01-01T01:00:00Z",
    "method": "PUT"
  },
  "id": 1
}
```

**错误示例**：

```jsonc
{
  "jsonrpc": "2.0",
  "error": {
    "code": 2001,
    "message": "Quota exceeded",
    "data": {
      "required_bytes": 1024000,
      "available_bytes": 512000
    }
  },
  "id": 1
}
```

---

### file.completeUpload

完成文件上传

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "file.completeUpload",
  "params": {
    "upload_session_id": "upload-uuid-1234"
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "file_id": "file-uuid-5678",
    "filename": "photo.jpg",
    "mime_type": "image/jpeg",
    "size_bytes": 1024000,
    "s3_key": "user123/2025/01/01/uuid_orig",
    "has_thumbnail": false,
    "created_at": "2025-01-01T00:00:00Z",
    "download_url": "https://api.example.com/api/v1/files/file-uuid-5678"
  },
  "id": 1
}
```

---

### file.list

列出文件

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "file.list",
  "params": {
    "parent_folder_id": null,  // 可选，目录 ID，null 表示根目录
    "page": 1,
    "page_size": 20,
    "sort_by": "created_at",   // created_at, filename, size_bytes
    "sort_order": "desc"       // asc, desc
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "items": [
      {
        "id": "file-uuid-1",
        "filename": "photo1.jpg",
        "mime_type": "image/jpeg",
        "size_bytes": 1024000,
        "has_thumbnail": true,
        "thumbnail_url": "https://api.example.com/api/v1/files/file-uuid-1/thumbnail?size=small",
        "download_url": "https://api.example.com/api/v1/files/file-uuid-1",
        "created_at": "2025-01-01T00:00:00Z",
        "is_shared": true
      },
      {
        "id": "file-uuid-2",
        "filename": "document.pdf",
        "mime_type": "application/pdf",
        "size_bytes": 512000,
        "has_thumbnail": false,
        "download_url": "https://api.example.com/api/v1/files/file-uuid-2",
        "created_at": "2025-01-02T00:00:00Z",
        "is_shared": false
      }
    ],
    "total": 25,
    "page": 1,
    "page_size": 20,
    "total_pages": 2
  },
  "id": 1
}
```

---

### file.getInfo

获取文件详细信息

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "file.getInfo",
  "params": {
    "file_id": "file-uuid-1234"
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "id": "file-uuid-1234",
    "owner_user_id": "user-uuid-5678",
    "filename": "photo.jpg",
    "mime_type": "image/jpeg",
    "size_bytes": 1024000,
    "s3_key": "user123/2025/01/01/uuid_orig",
    "has_thumbnail": true,
    "thumbnails": [
      {
        "size_type": "small",
        "width": 200,
        "height": 150,
        "url": "https://api.example.com/api/v1/files/file-uuid-1234/thumbnail?size=small"
      },
      {
        "size_type": "medium",
        "width": 600,
        "height": 450,
        "url": "https://api.example.com/api/v1/files/file-uuid-1234/thumbnail?size=medium"
      }
    ],
    "download_url": "https://api.example.com/api/v1/files/file-uuid-1234",
    "created_at": "2025-01-01T00:00:00Z",
    "updated_at": "2025-01-01T00:00:00Z"
  },
  "id": 1
}
```

---

### file.delete

删除文件（软删除）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "file.delete",
  "params": {
    "file_id": "file-uuid-1234"
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "success": true,
    "freed_bytes": 1024000
  },
  "id": 1
}
```

---

### file.search

搜索文件

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "file.search",
  "params": {
    "keyword": "photo",
    "mime_type": "image/*",  // 可选，筛选文件类型
    "page": 1,
    "page_size": 20
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "items": [
      {
        "id": "file-uuid-1",
        "filename": "photo1.jpg",
        "mime_type": "image/jpeg",
        "size_bytes": 1024000,
        "has_thumbnail": true,
        "thumbnail_url": "https://api.example.com/api/v1/files/file-uuid-1/thumbnail?size=small",
        "created_at": "2025-01-01T00:00:00Z"
      }
    ],
    "total": 5,
    "page": 1,
    "page_size": 20,
    "total_pages": 1
  },
  "id": 1
}
```

---

## 分享接口

### share.create

创建文件分享

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "share.create",
  "params": {
    "file_id": "file-uuid-1234",
    "mode": "protected",              // public, protected
    "password": "123456",             // mode=protected 时必需
    "expire_at": "2025-12-31T23:59:59Z",  // 可选，过期时间
    "max_download_times": 10          // 可选，最大下载次数，null 表示不限制
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "share_id": "share-uuid-9012",
    "share_code": "a1b2c3d4",
    "share_url": "https://app.example.com/s/a1b2c3d4",
    "is_public": false,
    "has_password": true,
    "expire_at": "2025-12-31T23:59:59Z",
    "max_download_times": 10,
    "downloaded_times": 0,
    "created_at": "2025-01-01T00:00:00Z"
  },
  "id": 1
}
```

---

### share.getInfo

获取分享信息（无需认证，但不返回敏感信息）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "share.getInfo",
  "params": {
    "share_code": "a1b2c3d4"
  },
  "id": 1
}
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "share_code": "a1b2c3d4",
    "file": {
      "filename": "photo.jpg",
      "mime_type": "image/jpeg",
      "size_bytes": 1024000,
      "has_thumbnail": true,
      "thumbnail_url": "https://api.example.com/api/v1/files/file-uuid-1234/thumbnail?size=small"
    },
    "is_public": false,
    "has_password": true,
    "expire_at": "2025-12-31T23:59:59Z",
    "max_download_times": 10,
    "downloaded_times": 5,
    "is_available": true,
    "created_at": "2025-01-01T00:00:00Z"
  },
  "id": 1
}
```

**错误示例**：

```jsonc
{
  "jsonrpc": "2.0",
  "error": {
    "code": 3001,
    "message": "Share expired"
  },
  "id": 1
}
```

---

### share.verifyPassword

验证分享密码

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "share.verifyPassword",
  "params": {
    "share_code": "a1b2c3d4",
    "password": "123456"
  },
  "id": 1
}
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "success": true,
    "access_token": "share-token-xyz",  // 用于下载文件的临时 token
    "expires_in": 3600,
    "download_url": "https://api.example.com/api/v1/files/file-uuid-1234?share_token=share-token-xyz"
  },
  "id": 1
}
```

**错误示例**：

```jsonc
{
  "jsonrpc": "2.0",
  "error": {
    "code": 3003,
    "message": "Incorrect password"
  },
  "id": 1
}
```

---

### share.list

列出我的分享

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "share.list",
  "params": {
    "page": 1,
    "page_size": 20
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "items": [
      {
        "share_id": "share-uuid-1",
        "share_code": "a1b2c3d4",
        "share_url": "https://app.example.com/s/a1b2c3d4",
        "file": {
          "id": "file-uuid-1",
          "filename": "photo.jpg",
          "mime_type": "image/jpeg",
          "size_bytes": 1024000
        },
        "is_public": false,
        "has_password": true,
        "expire_at": "2025-12-31T23:59:59Z",
        "max_download_times": 10,
        "downloaded_times": 5,
        "is_available": true,
        "created_at": "2025-01-01T00:00:00Z"
      }
    ],
    "total": 15,
    "page": 1,
    "page_size": 20,
    "total_pages": 1
  },
  "id": 1
}
```

---

### share.delete

删除分享

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "share.delete",
  "params": {
    "share_id": "share-uuid-1234"
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "success": true
  },
  "id": 1
}
```

---

## Admin 接口

### admin.createUser

创建用户（仅 admin）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "admin.createUser",
  "params": {
    "username": "newuser",
    "password": "password123",
    "user_quota_bytes": 10737418240  // 10GB
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <admin_access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "id": "user-uuid-9999",
    "username": "newuser",
    "role": "user",
    "quota_bytes": 10737418240,
    "used_bytes": 0,
    "is_active": true,
    "created_at": "2025-01-01T00:00:00Z"
  },
  "id": 1
}
```

---

### admin.updateUser

更新用户信息（仅 admin）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "admin.updateUser",
  "params": {
    "user_id": "user-uuid-1234",
    "is_active": false,              // 可选，启用/禁用用户
    "user_quota_bytes": 21474836480  // 可选，更新配额为 20GB
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <admin_access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "id": "user-uuid-1234",
    "username": "user1",
    "role": "user",
    "quota_bytes": 21474836480,
    "used_bytes": 1024000,
    "is_active": false,
    "created_at": "2025-01-01T00:00:00Z",
    "updated_at": "2025-01-02T00:00:00Z"
  },
  "id": 1
}
```

---

### admin.deleteUser

删除用户（仅 admin）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "admin.deleteUser",
  "params": {
    "user_id": "user-uuid-1234"
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <admin_access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "success": true,
    "deleted_files_count": 25,
    "freed_bytes": 5242880
  },
  "id": 1
}
```

---

### admin.listUsers

列出所有用户（仅 admin）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "admin.listUsers",
  "params": {
    "page": 1,
    "page_size": 20,
    "is_active": null,  // 可选，筛选活跃状态，null 表示全部
    "sort_by": "created_at",
    "sort_order": "desc"
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <admin_access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "items": [
      {
        "id": "user-uuid-1",
        "username": "user1",
        "role": "user",
        "quota_bytes": 10737418240,
        "used_bytes": 1024000,
        "file_count": 25,
        "is_active": true,
        "created_at": "2025-01-01T00:00:00Z",
        "last_login_at": "2025-01-10T12:00:00Z"
      },
      {
        "id": "user-uuid-2",
        "username": "user2",
        "role": "user",
        "quota_bytes": 5368709120,
        "used_bytes": 512000,
        "file_count": 10,
        "is_active": true,
        "created_at": "2025-01-02T00:00:00Z",
        "last_login_at": "2025-01-09T08:00:00Z"
      }
    ],
    "total": 50,
    "page": 1,
    "page_size": 20,
    "total_pages": 3
  },
  "id": 1
}
```

---

### admin.updateUserQuota

更新用户配额（仅 admin）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "admin.updateUserQuota",
  "params": {
    "user_id": "user-uuid-1234",
    "user_quota_bytes": 21474836480  // 20GB
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <admin_access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "user_id": "user-uuid-1234",
    "quota_bytes": 21474836480,
    "used_bytes": 1024000,
    "available_bytes": 21473812480
  },
  "id": 1
}
```

---

### admin.updateAppInfo

更新应用信息（仅 admin）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "admin.updateAppInfo",
  "params": {
    "app_name": "PocketCloud",
    "app_logo_url": "https://cdn.example.com/new-logo.png",
    "app_description": "全新的文件分享体验",
    "max_file_size_bytes": 209715200,  // 200MB
    "allowed_mime_types": [
      "image/*",
      "video/*",
      "application/*"
    ]
  },
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <admin_access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "app_name": "PocketCloud",
    "app_logo_url": "https://cdn.example.com/new-logo.png",
    "app_description": "全新的文件分享体验",
    "max_file_size_bytes": 209715200,
    "allowed_mime_types": [
      "image/*",
      "video/*",
      "application/*"
    ],
    "updated_at": "2025-01-01T00:00:00Z"
  },
  "id": 1
}
```

---

### admin.getStats

获取系统统计信息（仅 admin）

**请求**：

```jsonc
{
  "jsonrpc": "2.0",
  "method": "admin.getStats",
  "params": {},
  "id": 1
}
```

**请求头**：

```http
Authorization: Bearer <admin_access_token>
```

**响应**：

```jsonc
{
  "jsonrpc": "2.0",
  "result": {
    "users": {
      "total": 100,
      "active": 95,
      "inactive": 5
    },
    "files": {
      "total": 2500,
      "total_bytes": 53687091200,
      "by_type": {
        "image": {
          "count": 1500,
          "bytes": 32212254720
        },
        "video": {
          "count": 500,
          "bytes": 16106127360
        },
        "document": {
          "count": 500,
          "bytes": 5368709120
        }
      }
    },
    "shares": {
      "total": 500,
      "active": 450,
      "expired": 50
    },
    "storage": {
      "total_quota_bytes": 107374182400,  // 100GB
      "total_used_bytes": 53687091200,
      "total_available_bytes": 53687091200
    }
  },
  "id": 1
}
```

---

## RESTful 接口

### POST /api/v1/rpc

JSON-RPC 统一入口

所有 JSON-RPC 请求都通过这个端点发送。

**请求方法**：`POST`

**Content-Type**：`application/json`

**请求体**：JSON-RPC 2.0 格式

**响应**：JSON-RPC 2.0 格式

---

### PUT /api/v1/upload/{upload_session_id}

上传文件

**请求方法**：`PUT`

**Content-Type**：文件的 MIME 类型（如 `image/jpeg`）

**请求头**：

```http
Authorization: Bearer <access_token>
Content-Type: image/jpeg
Content-Length: 1024000
```

**请求体**：文件二进制数据

**响应**：

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "uploaded_bytes": 1024000
}
```

**错误响应**：

```http
HTTP/1.1 413 Payload Too Large
Content-Type: application/json

{
  "error": "File too large",
  "max_size_bytes": 104857600
}
```

---

### GET /api/v1/files/{file_id}

下载文件

**请求方法**：`GET`

**请求头**：

```http
Authorization: Bearer <access_token>
```

**查询参数**：

- `share_token`（可选）：通过分享访问时使用的临时 token

**响应**：

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Disposition: attachment; filename="photo.jpg"
Content-Length: 1024000

[文件二进制数据]
```

**或者重定向到 S3 Pre-signed URL**：

```http
HTTP/1.1 302 Found
Location: https://s3.amazonaws.com/bucket/key?AWSAccessKeyId=...&Signature=...
```

---

### GET /api/v1/files/{file_id}/thumbnail

获取文件缩略图

**请求方法**：`GET`

**请求头**：

```http
Authorization: Bearer <access_token>
```

**查询参数**：

- `size`（必需）：缩略图尺寸，可选值：`small`, `medium`, `large`
- `share_token`（可选）：通过分享访问时使用的临时 token

**响应**：

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Length: 51200

[缩略图二进制数据]
```

---

### GET /s/{share_code}

访问分享（前端页面）

**请求方法**：`GET`

**描述**：这是一个前端页面路由，不是 API 接口。用户访问分享链接时会显示分享页面。

**流程**：

1. 用户访问 `https://app.example.com/s/a1b2c3d4`
2. 前端调用 `share.getInfo` 获取分享信息
3. 如果需要密码，显示密码输入框
4. 用户输入密码，调用 `share.verifyPassword`
5. 验证成功后，显示文件信息和下载按钮
6. 用户点击下载，使用返回的 `share_token` 调用下载接口

---

## 完整示例流程

### 1. 用户登录并上传文件

```javascript
// 1. 登录
const loginRes = await fetch('https://api.example.com/api/v1/rpc', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    jsonrpc: '2.0',
    method: 'auth.login',
    params: { username: 'user1', password: 'pass123' },
    id: 1
  })
});
const { result: { access_token } } = await loginRes.json();

// 2. 初始化上传
const initRes = await fetch('https://api.example.com/api/v1/rpc', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${access_token}`
  },
  body: JSON.stringify({
    jsonrpc: '2.0',
    method: 'file.initUpload',
    params: {
      filename: 'photo.jpg',
      mime_type: 'image/jpeg',
      size_bytes: file.size
    },
    id: 2
  })
});
const { result: { upload_session_id, upload_url } } = await initRes.json();

// 3. 上传文件
await fetch(upload_url, {
  method: 'PUT',
  headers: {
    'Authorization': `Bearer ${access_token}`,
    'Content-Type': 'image/jpeg'
  },
  body: file
});

// 4. 完成上传
const completeRes = await fetch('https://api.example.com/api/v1/rpc', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${access_token}`
  },
  body: JSON.stringify({
    jsonrpc: '2.0',
    method: 'file.completeUpload',
    params: { upload_session_id },
    id: 3
  })
});
const { result: { file_id } } = await completeRes.json();
console.log('文件上传成功:', file_id);
```

---

### 2. 创建分享并访问

```javascript
// 1. 创建分享
const shareRes = await fetch('https://api.example.com/api/v1/rpc', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${access_token}`
  },
  body: JSON.stringify({
    jsonrpc: '2.0',
    method: 'share.create',
    params: {
      file_id: 'file-uuid-1234',
      mode: 'protected',
      password: '123456',
      max_download_times: 10
    },
    id: 1
  })
});
const { result: { share_url, share_code } } = await shareRes.json();
console.log('分享链接:', share_url);

// 2. 访问分享（无需登录）
const infoRes = await fetch('https://api.example.com/api/v1/rpc', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    jsonrpc: '2.0',
    method: 'share.getInfo',
    params: { share_code },
    id: 2
  })
});
const { result: shareInfo } = await infoRes.json();

// 3. 验证密码
const verifyRes = await fetch('https://api.example.com/api/v1/rpc', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    jsonrpc: '2.0',
    method: 'share.verifyPassword',
    params: { share_code, password: '123456' },
    id: 3
  })
});
const { result: { download_url } } = await verifyRes.json();

// 4. 下载文件
window.location.href = download_url;
```

---

## 附录

### A. MIME 类型示例

| 类型 | MIME Type | 示例 |
|------|-----------|------|
| 图片 | image/jpeg | photo.jpg |
| 图片 | image/png | screenshot.png |
| 图片 | image/gif | animation.gif |
| 视频 | video/mp4 | movie.mp4 |
| 视频 | video/quicktime | video.mov |
| 文档 | application/pdf | document.pdf |
| 文档 | application/msword | file.doc |
| 文档 | application/vnd.openxmlformats-officedocument.wordprocessingml.document | file.docx |

### B. 缩略图尺寸规格

| 尺寸类型 | 最大宽度 | 最大高度 | 用途 |
|----------|----------|----------|------|
| small | 200px | 200px | 列表缩略图 |
| medium | 600px | 600px | 预览图 |
| large | 1200px | 1200px | 详情页展示 |

### C. 配额默认值建议

| 用户类型 | 默认配额 | 单文件大小限制 |
|----------|----------|----------------|
| 免费用户 | 5GB | 50MB |
| 标准用户 | 50GB | 200MB |
| 高级用户 | 500GB | 2GB |

---

## 更新日志

### v1.0.0 (2025-11-23)

- 初始版本
- 实现核心文件管理功能
- 实现分享功能
- 实现管理后台功能
- 实现应用信息管理
