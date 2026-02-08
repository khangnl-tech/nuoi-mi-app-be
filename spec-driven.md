# Nuôi Mi - Backend API Specification

## 1. Tổng Quan

**Tên ứng dụng:** Nuôi Mi  
**Mô tả:** Ứng dụng đếm ngày yêu với tính năng check-in địa điểm và chia sẻ khoảnh khắc  
**Backend Stack đề xuất:** Node.js/Express, PostgreSQL, Redis, AWS S3 (cho lưu trữ ảnh)

---

## 2. Architecture Overview

### 2.1 Core Components
- **Authentication Service**: Xử lý đăng ký, đăng nhập
- **User Service**: Quản lý thông tin người dùng
- **Relationship Service**: Quản lý mối quan hệ partner
- **Check-in Service**: Xử lý check-in địa điểm
- **Media Service**: Xử lý upload/download ảnh
- **Notification Service**: Gửi thông báo (email, push notification)

### 2.2 Database Schema

```sql
-- Users Table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    phone_number VARCHAR(20),
    date_of_birth DATE,
    avatar_url TEXT,
    full_name VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT true
);

-- Relationships Table
CREATE TABLE relationships (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    partner_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status VARCHAR(20) NOT NULL, -- 'pending', 'active', 'rejected', 'ended'
    relationship_start_date DATE,
    invited_by UUID REFERENCES users(id),
    invited_at TIMESTAMP,
    approved_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, partner_id)
);

-- Check-ins Table
CREATE TABLE checkins (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    relationship_id UUID NOT NULL REFERENCES relationships(id) ON DELETE CASCADE,
    location_name VARCHAR(255),
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    address TEXT,
    notes TEXT,
    checkin_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Check-in Photos Table
CREATE TABLE checkin_photos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    checkin_id UUID NOT NULL REFERENCES checkins(id) ON DELETE CASCADE,
    photo_url TEXT NOT NULL,
    thumbnail_url TEXT,
    caption TEXT,
    upload_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Invitations Table (tracking history)
CREATE TABLE relationship_invitations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    inviter_id UUID NOT NULL REFERENCES users(id),
    invitee_email VARCHAR(255) NOT NULL,
    invitee_id UUID REFERENCES users(id),
    status VARCHAR(20) NOT NULL, -- 'pending', 'accepted', 'rejected', 'expired'
    invitation_token VARCHAR(255) UNIQUE,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_relationships_user_partner ON relationships(user_id, partner_id);
CREATE INDEX idx_relationships_status ON relationships(status);
CREATE INDEX idx_checkins_relationship ON checkins(relationship_id);
CREATE INDEX idx_checkins_time ON checkins(checkin_time DESC);
CREATE INDEX idx_checkin_photos_checkin ON checkin_photos(checkin_id);
```

---

## 3. API Endpoints

### 3.1 Authentication

#### POST /api/v1/auth/register
Đăng ký tài khoản mới

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "full_name": "Nguyễn Văn A",
  "phone_number": "+84901234567",
  "date_of_birth": "1995-05-20"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "full_name": "Nguyễn Văn A",
      "phone_number": "+84901234567",
      "date_of_birth": "1995-05-20",
      "avatar_url": null,
      "created_at": "2024-01-01T00:00:00Z"
    },
    "token": "jwt_token_here"
  }
}
```

**Validation Rules:**
- Email: Valid format, unique
- Password: Minimum 8 ký tự
- Phone: Optional, nhưng nếu có phải đúng format
- Date of birth: Optional, format YYYY-MM-DD

---

#### POST /api/v1/auth/login
Đăng nhập

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "full_name": "Nguyễn Văn A",
      "avatar_url": "https://...",
      "has_active_relationship": true,
      "relationship": {
        "id": "uuid",
        "partner": {
          "id": "uuid",
          "full_name": "Trần Thị B",
          "avatar_url": "https://..."
        },
        "start_date": "2024-01-01",
        "days_together": 45
      }
    },
    "token": "jwt_token_here"
  }
}
```

---

### 3.2 User Management

#### GET /api/v1/users/me
Lấy thông tin user hiện tại

**Headers:**
```
Authorization: Bearer {jwt_token}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "full_name": "Nguyễn Văn A",
    "phone_number": "+84901234567",
    "date_of_birth": "1995-05-20",
    "avatar_url": "https://...",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

---

#### PUT /api/v1/users/me
Cập nhật thông tin user

**Request Body:**
```json
{
  "full_name": "Nguyễn Văn A Updated",
  "phone_number": "+84901234567",
  "date_of_birth": "1995-05-20"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "full_name": "Nguyễn Văn A Updated",
    "phone_number": "+84901234567",
    "date_of_birth": "1995-05-20",
    "avatar_url": "https://...",
    "updated_at": "2024-01-02T00:00:00Z"
  }
}
```

---

#### POST /api/v1/users/me/avatar
Upload avatar

**Request:**
- Content-Type: multipart/form-data
- Field: `avatar` (file, max 5MB, jpg/png)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "avatar_url": "https://cdn.nuoimi.com/avatars/uuid.jpg"
  }
}
```

---

### 3.3 Relationship Management

#### POST /api/v1/relationships/invite
Gửi lời mời làm partner

**Request Body:**
```json
{
  "partner_email": "partner@example.com",
  "message": "Em muốn mình cùng ghi lại những kỷ niệm đẹp nhé!"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "invitation_id": "uuid",
    "invitee_email": "partner@example.com",
    "status": "pending",
    "created_at": "2024-01-01T00:00:00Z"
  },
  "message": "Lời mời đã được gửi đến partner@example.com"
}
```

**Business Logic:**
- Kiểm tra user đã có relationship active chưa (có thì vẫn cho gửi invite mới)
- Kiểm tra email partner có tồn tại trong hệ thống không
- Nếu có: tạo invitation và gửi push notification
- Nếu chưa: tạo invitation và gửi email mời đăng ký

---

#### GET /api/v1/relationships/invitations
Lấy danh sách lời mời (pending)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "received": [
      {
        "id": "uuid",
        "inviter": {
          "id": "uuid",
          "full_name": "Trần Văn C",
          "email": "tran@example.com",
          "avatar_url": "https://..."
        },
        "message": "Em muốn mình cùng ghi lại những kỷ niệm đẹp nhé!",
        "created_at": "2024-01-01T00:00:00Z"
      }
    ],
    "sent": [
      {
        "id": "uuid",
        "invitee_email": "someone@example.com",
        "status": "pending",
        "created_at": "2024-01-01T00:00:00Z"
      }
    ]
  }
}
```

---

#### POST /api/v1/relationships/invitations/{invitation_id}/accept
Chấp nhận lời mời

**Request Body:**
```json
{
  "relationship_start_date": "2024-01-01"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "relationship_id": "uuid",
    "partner": {
      "id": "uuid",
      "full_name": "Trần Văn C",
      "email": "tran@example.com",
      "avatar_url": "https://..."
    },
    "start_date": "2024-01-01",
    "days_together": 1
  },
  "message": "Đã kết nối thành công với Trần Văn C"
}
```

**Business Logic:**
1. Kiểm tra invitation có tồn tại và pending không
2. Nếu user đang có relationship active → Xóa/end relationship cũ
3. Nếu partner đang có relationship active → Xóa/end relationship cũ của họ
4. Tạo relationship mới với status 'active'
5. Update cả hai bên (user và partner) trong bảng relationships
6. Gửi notification cho cả hai

---

#### POST /api/v1/relationships/invitations/{invitation_id}/reject
Từ chối lời mời

**Response (200):**
```json
{
  "success": true,
  "message": "Đã từ chối lời mời"
}
```

---

#### GET /api/v1/relationships/current
Lấy thông tin relationship hiện tại

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "partner": {
      "id": "uuid",
      "full_name": "Trần Thị B",
      "email": "partner@example.com",
      "avatar_url": "https://...",
      "phone_number": "+84901234568",
      "date_of_birth": "1996-03-15"
    },
    "start_date": "2024-01-01",
    "days_together": 45,
    "total_checkins": 23,
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

**Response (404) - Nếu chưa có relationship:**
```json
{
  "success": false,
  "error": {
    "code": "NO_RELATIONSHIP",
    "message": "Bạn chưa có partner"
  }
}
```

---

#### DELETE /api/v1/relationships/current
Kết thúc relationship hiện tại

**Response (200):**
```json
{
  "success": true,
  "message": "Đã kết thúc mối quan hệ"
}
```

**Business Logic:**
- Update status từ 'active' → 'ended'
- Không xóa data check-in (để user có thể xem lại lịch sử)
- Gửi notification cho partner

---

### 3.4 Check-in Management

#### POST /api/v1/checkins
Tạo check-in mới

**Request:**
- Content-Type: multipart/form-data

**Fields:**
```
latitude: 10.7769 (required)
longitude: 106.7009 (required)
location_name: "Nhà thờ Đức Bà" (optional)
address: "01 Công xã Paris, Bến Nghé, Quận 1, TP.HCM" (optional)
notes: "Hẹn hò ngày đầu tiên ❤️" (optional)
checkin_time: "2024-01-01T14:30:00Z" (optional, default: now)
photos[]: file1.jpg (optional, multiple files)
photos[]: file2.jpg
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "location_name": "Nhà thờ Đức Bà",
    "latitude": 10.7769,
    "longitude": 106.7009,
    "address": "01 Công xã Paris, Bến Nghé, Quận 1, TP.HCM",
    "notes": "Hẹn hò ngày đầu tiên ❤️",
    "checkin_time": "2024-01-01T14:30:00Z",
    "photos": [
      {
        "id": "uuid",
        "url": "https://cdn.nuoimi.com/checkins/photo1.jpg",
        "thumbnail_url": "https://cdn.nuoimi.com/checkins/photo1_thumb.jpg"
      },
      {
        "id": "uuid",
        "url": "https://cdn.nuoimi.com/checkins/photo2.jpg",
        "thumbnail_url": "https://cdn.nuoimi.com/checkins/photo2_thumb.jpg"
      }
    ],
    "created_by": {
      "id": "uuid",
      "full_name": "Nguyễn Văn A",
      "avatar_url": "https://..."
    },
    "created_at": "2024-01-01T14:30:00Z"
  }
}
```

**Validation:**
- User phải có active relationship
- Photos: Max 10 photos, 5MB per photo
- Latitude: -90 to 90
- Longitude: -180 to 180

---

#### GET /api/v1/checkins
Lấy danh sách check-in (của relationship hiện tại)

**Query Parameters:**
- `page`: số trang (default: 1)
- `limit`: số item per page (default: 20, max: 100)
- `sort`: 'newest' | 'oldest' (default: 'newest')
- `start_date`: filter từ ngày (optional)
- `end_date`: filter đến ngày (optional)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "checkins": [
      {
        "id": "uuid",
        "location_name": "Nhà thờ Đức Bà",
        "latitude": 10.7769,
        "longitude": 106.7009,
        "address": "01 Công xã Paris...",
        "notes": "Hẹn hò ngày đầu tiên ❤️",
        "checkin_time": "2024-01-01T14:30:00Z",
        "photo_count": 2,
        "thumbnail_url": "https://cdn.nuoimi.com/checkins/photo1_thumb.jpg",
        "created_by": {
          "id": "uuid",
          "full_name": "Nguyễn Văn A",
          "avatar_url": "https://..."
        }
      }
    ],
    "pagination": {
      "current_page": 1,
      "total_pages": 5,
      "total_items": 93,
      "items_per_page": 20
    }
  }
}
```

---

#### GET /api/v1/checkins/{checkin_id}
Lấy chi tiết check-in

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "location_name": "Nhà thờ Đức Bà",
    "latitude": 10.7769,
    "longitude": 106.7009,
    "address": "01 Công xã Paris, Bến Nghé, Quận 1, TP.HCM",
    "notes": "Hẹn hò ngày đầu tiên ❤️",
    "checkin_time": "2024-01-01T14:30:00Z",
    "photos": [
      {
        "id": "uuid",
        "url": "https://cdn.nuoimi.com/checkins/photo1.jpg",
        "thumbnail_url": "https://cdn.nuoimi.com/checkins/photo1_thumb.jpg",
        "caption": null
      }
    ],
    "created_by": {
      "id": "uuid",
      "full_name": "Nguyễn Văn A",
      "avatar_url": "https://..."
    },
    "created_at": "2024-01-01T14:30:00Z",
    "updated_at": "2024-01-01T14:30:00Z"
  }
}
```

---

#### PUT /api/v1/checkins/{checkin_id}
Cập nhật check-in (chỉ người tạo mới update được)

**Request Body:**
```json
{
  "location_name": "Nhà thờ Đức Bà Sài Gòn",
  "notes": "Hẹn hò ngày đầu tiên, thật đáng nhớ ❤️"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "location_name": "Nhà thờ Đức Bà Sài Gòn",
    "notes": "Hẹn hò ngày đầu tiên, thật đáng nhớ ❤️",
    "updated_at": "2024-01-02T10:00:00Z"
  }
}
```

---

#### DELETE /api/v1/checkins/{checkin_id}
Xóa check-in (chỉ người tạo mới xóa được)

**Response (200):**
```json
{
  "success": true,
  "message": "Đã xóa check-in thành công"
}
```

---

#### GET /api/v1/checkins/map
Lấy tất cả check-in để hiển thị trên map (optimized)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "markers": [
      {
        "id": "uuid",
        "latitude": 10.7769,
        "longitude": 106.7009,
        "location_name": "Nhà thờ Đức Bà",
        "thumbnail_url": "https://cdn.nuoimi.com/checkins/photo1_thumb.jpg",
        "photo_count": 2,
        "checkin_time": "2024-01-01T14:30:00Z"
      }
    ],
    "total": 93
  }
}
```

---

#### GET /api/v1/checkins/timeline
Lấy timeline check-in theo thứ tự thời gian

**Query Parameters:**
- `year`: năm (optional)
- `month`: tháng (optional, 1-12)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "timeline": [
      {
        "date": "2024-01-15",
        "checkins": [
          {
            "id": "uuid",
            "location_name": "Café Apartment",
            "latitude": 10.7769,
            "longitude": 106.7009,
            "thumbnail_url": "https://...",
            "checkin_time": "2024-01-15T14:30:00Z"
          }
        ]
      },
      {
        "date": "2024-01-01",
        "checkins": [
          {
            "id": "uuid",
            "location_name": "Nhà thờ Đức Bà",
            "latitude": 10.7769,
            "longitude": 106.7009,
            "thumbnail_url": "https://...",
            "checkin_time": "2024-01-01T14:30:00Z"
          }
        ]
      }
    ],
    "stats": {
      "total_checkins": 93,
      "total_days_with_checkins": 45
    }
  }
}
```

---

### 3.5 Media Management

#### POST /api/v1/media/upload
Upload ảnh (standalone, không gắn với check-in ngay)

**Request:**
- Content-Type: multipart/form-data
- Field: `file` (max 5MB, jpg/png)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "url": "https://cdn.nuoimi.com/uploads/uuid.jpg",
    "thumbnail_url": "https://cdn.nuoimi.com/uploads/uuid_thumb.jpg"
  }
}
```

---

### 3.6 Statistics

#### GET /api/v1/statistics
Lấy thống kê của relationship

**Response (200):**
```json
{
  "success": true,
  "data": {
    "relationship": {
      "days_together": 45,
      "start_date": "2024-01-01"
    },
    "checkins": {
      "total": 93,
      "this_month": 12,
      "this_year": 93
    },
    "photos": {
      "total": 245
    },
    "most_visited_locations": [
      {
        "location_name": "Café Apartment",
        "count": 8
      }
    ]
  }
}
```

---

## 4. Error Handling

### 4.1 Standard Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {} // optional
  }
}
```

### 4.2 HTTP Status Codes

- `200 OK`: Successful request
- `201 Created`: Resource created successfully
- `400 Bad Request`: Invalid request data
- `401 Unauthorized`: Missing or invalid token
- `403 Forbidden`: User không có quyền thực hiện action
- `404 Not Found`: Resource not found
- `409 Conflict`: Conflict (e.g., email đã tồn tại)
- `422 Unprocessable Entity`: Validation errors
- `500 Internal Server Error`: Server error

### 4.3 Common Error Codes

```
AUTH_INVALID_CREDENTIALS
AUTH_TOKEN_EXPIRED
AUTH_TOKEN_INVALID
USER_NOT_FOUND
USER_EMAIL_EXISTS
RELATIONSHIP_ALREADY_EXISTS
RELATIONSHIP_NOT_FOUND
NO_ACTIVE_RELATIONSHIP
INVITATION_NOT_FOUND
INVITATION_EXPIRED
CHECKIN_NOT_FOUND
CHECKIN_PERMISSION_DENIED
VALIDATION_ERROR
FILE_TOO_LARGE
FILE_INVALID_TYPE
INTERNAL_ERROR
```

---

## 5. Authentication & Authorization

### 5.1 JWT Token Structure

**Token Payload:**
```json
{
  "user_id": "uuid",
  "email": "user@example.com",
  "iat": 1609459200,
  "exp": 1612137600
}
```

**Token Expiry:**
- Access Token: 7 days
- Refresh Token: 30 days (future implementation)

### 5.2 Authorization Rules

| Resource | Action | Rule |
|----------|--------|------|
| User Profile | Read/Update | Owner only |
| Relationship | Create Invitation | Any authenticated user |
| Relationship | Accept/Reject | Invitee only |
| Relationship | View Current | User or Partner |
| Check-in | Create | User with active relationship |
| Check-in | View | User or Partner in relationship |
| Check-in | Update/Delete | Creator only |

---

## 6. Rate Limiting

### 6.1 Rate Limit Rules

- Authentication endpoints: 5 requests / minute / IP
- Check-in creation: 10 requests / minute / user
- Photo upload: 20 requests / minute / user
- General API: 100 requests / minute / user

### 6.2 Rate Limit Headers

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1609459200
```

---

## 7. Pagination

### 7.1 Request Parameters

```
page: số trang (default: 1)
limit: số items per page (default: 20, max: 100)
```

### 7.2 Response Format

```json
{
  "success": true,
  "data": {
    "items": [...],
    "pagination": {
      "current_page": 1,
      "total_pages": 10,
      "total_items": 200,
      "items_per_page": 20,
      "has_next": true,
      "has_prev": false
    }
  }
}
```

---

## 8. Webhooks & Notifications (Future)

### 8.1 Notification Types

- `RELATIONSHIP_INVITATION_RECEIVED`: Nhận được lời mời
- `RELATIONSHIP_INVITATION_ACCEPTED`: Lời mời được chấp nhận
- `RELATIONSHIP_ENDED`: Relationship bị kết thúc
- `PARTNER_CHECKIN_CREATED`: Partner tạo check-in mới

### 8.2 Push Notification Payload

```json
{
  "type": "PARTNER_CHECKIN_CREATED",
  "title": "Trần Thị B vừa check-in",
  "body": "Café Apartment - Thật đẹp!",
  "data": {
    "checkin_id": "uuid",
    "deep_link": "nuoimi://checkins/uuid"
  }
}
```

---

## 9. File Storage

### 9.1 Image Processing Pipeline

1. **Upload**: Client upload ảnh gốc
2. **Processing**: 
   - Resize: Max 2048x2048 (giữ tỷ lệ)
   - Thumbnail: 300x300 (crop center)
   - Optimize: Compress to WebP
3. **Storage**: Save to S3/Cloud Storage
4. **CDN**: Serve qua CDN

### 9.2 Naming Convention

```
avatars/{user_id}/{timestamp}.jpg
avatars/{user_id}/{timestamp}_thumb.jpg

checkins/{relationship_id}/{checkin_id}/{photo_id}.jpg
checkins/{relationship_id}/{checkin_id}/{photo_id}_thumb.jpg
```

---

## 10. Environment Variables

```env
# Server
PORT=3000
NODE_ENV=production

# Database
DATABASE_URL=postgresql://user:pass@host:5432/nuoimi
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=7d

# AWS S3
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=xxx
AWS_REGION=ap-southeast-1
AWS_S3_BUCKET=nuoimi-media

# Email (SendGrid/SES)
EMAIL_FROM=noreply@nuoimi.com
EMAIL_API_KEY=xxx

# Google Maps
GOOGLE_MAPS_API_KEY=xxx

# Push Notifications (Firebase)
FIREBASE_PROJECT_ID=xxx
FIREBASE_PRIVATE_KEY=xxx
```

---

## 11. Testing Strategy

### 11.1 Unit Tests
- Service layer logic
- Validation functions
- Utilities

### 11.2 Integration Tests
- API endpoints
- Database operations
- Authentication flow

### 11.3 E2E Tests
- Complete user flows:
  - Registration → Invite → Accept → Check-in
  - Relationship replacement scenario
  - Photo upload and retrieval

---

## 12. Security Considerations

### 12.1 Input Validation
- Sanitize all user inputs
- Validate email format
- Validate lat/long ranges
- Check file types and sizes

### 12.2 Data Protection
- Hash passwords with bcrypt (cost factor 12)
- HTTPS only
- Secure cookie flags
- CORS configuration

### 12.3 Privacy
- User chỉ thấy data của relationship hiện tại
- Xóa relationship không xóa data (soft delete)
- Avatar và photos có access control

---

## 13. Performance Optimization

### 13.1 Database
- Proper indexing
- Connection pooling
- Query optimization

### 13.2 Caching Strategy
- Redis cache for:
  - User sessions
  - Active relationships
  - Frequent queries

### 13.3 CDN
- Serve static assets qua CDN
- Cache images với appropriate headers

---

## 14. Monitoring & Logging

### 14.1 Metrics to Track
- API response times
- Error rates
- Active users
- Check-in frequency
- Storage usage

### 14.2 Logging
- Request/Response logs
- Error logs with stack traces
- Audit logs for sensitive operations

---

## 15. Deployment Checklist

- [ ] Environment variables configured
- [ ] Database migrations run
- [ ] S3 buckets created
- [ ] CDN configured
- [ ] SSL certificates installed
- [ ] Rate limiting enabled
- [ ] Monitoring setup
- [ ] Backup strategy in place
- [ ] Error tracking (Sentry)
- [ ] Documentation published

---

## 16. API Versioning

Current version: `v1`

Breaking changes sẽ được release với version mới (v2, v3...)

Endpoint format: `/api/v1/...`

---

## Appendix A: Sample Use Cases

### Use Case 1: User đăng ký và gửi invite
1. User A đăng ký tài khoản
2. User A upload avatar
3. User A gửi invite đến email của User B
4. User B nhận email/notification
5. User B đăng ký (hoặc login nếu đã có tài khoản)
6. User B chấp nhận invite
7. Relationship được tạo, cả hai bắt đầu đếm ngày yêu

### Use Case 2: User approve invite mới → xóa relationship cũ
1. User A đang có relationship với User B
2. User C gửi invite đến User A
3. User A chấp nhận invite từ User C
4. Relationship giữa A-B được ended
5. Relationship giữa A-C được tạo mới
6. User B nhận notification về việc relationship ended

### Use Case 3: Check-in với photos
1. User A và Partner đang ở một địa điểm
2. User A mở app, tap "Check-in"
3. App lấy location hiện tại (lat/long)
4. User A chọn/chụp 3 photos
5. User A nhập notes: "Date đầu tiên 💕"
6. User A submit check-in
7. Photos được upload lên server
8. Check-in được tạo và lưu vào DB
9. Partner nhận push notification
10. Cả hai đều thấy check-in mới trên map và timeline

---

**Document Version:** 1.0  
**Last Updated:** 2024-01-01  
**Author:** Claude (Anthropic)
