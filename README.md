# Backend - Laravel API

## Setup Instructions

### 1. Install Dependencies
```bash
composer install
```

### 2. Configure Environment
```bash
cp .env.example .env
php artisan key:generate
```

Update `.env` with your database credentials:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=bus_management
DB_USERNAME=root
DB_PASSWORD=your_password
```

### 3. Create Database
Create a MySQL database named `bus_management`:
```sql
CREATE DATABASE bus_management;
```

### 4. Run Migrations
```bash
php artisan migrate
```

### 5. Seed Admin User (Optional)
```bash
php artisan db:seed --class=AdminSeeder
```

Default admin credentials:
- Email: admin@university.edu
- Password: admin123

### 6. Start Development Server
```bash
php artisan serve
```

The API will be available at `http://localhost:8000`

## API Documentation

### Base URL
```
http://localhost:8000/api
```

### Authentication Endpoints

#### Register
```
POST /api/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@university.edu",
  "password": "password123",
  "password_confirmation": "password123",
  "phone": "1234567890",
  "roll_number": "2024001",
  "department": "Computer Science"
}
```

#### Login
```
POST /api/login
Content-Type: application/json

{
  "email": "john@university.edu",
  "password": "password123"
}

Response:
{
  "user": {...},
  "token": "your-auth-token"
}
```

#### Logout
```
POST /api/logout
Authorization: Bearer {token}
```

#### Get Current User
```
GET /api/user
Authorization: Bearer {token}
```

### Student Endpoints (Requires student role)

#### Get Profile
```
GET /api/student/profile
Authorization: Bearer {token}
```

#### Get Assigned Bus
```
GET /api/student/bus
Authorization: Bearer {token}
```

#### Get Bus Route
```
GET /api/student/route
Authorization: Bearer {token}
```

#### Get Bus Timings
```
GET /api/student/timings
Authorization: Bearer {token}
```

#### Submit Feedback
```
POST /api/student/feedback
Authorization: Bearer {token}
Content-Type: application/json

{
  "rating": 5,
  "message": "Great service!"
}
```

#### Submit Complaint
```
POST /api/student/complaint
Authorization: Bearer {token}
Content-Type: application/json

{
  "subject": "Bus Late",
  "description": "Bus was 30 minutes late today"
}
```

#### Get My Complaints
```
GET /api/student/complaints
Authorization: Bearer {token}
```

### Admin Endpoints (Requires admin role)

#### Get All Students
```
GET /api/admin/students
Authorization: Bearer {token}
```

#### Approve Student
```
PUT /api/admin/students/{id}/approve
Authorization: Bearer {token}
```

#### Reject Student
```
PUT /api/admin/students/{id}/reject
Authorization: Bearer {token}
```

#### Get All Buses
```
GET /api/admin/buses
Authorization: Bearer {token}
```

#### Create Bus
```
POST /api/admin/buses
Authorization: Bearer {token}
Content-Type: application/json

{
  "bus_number": "BUS-001",
  "capacity": 50,
  "driver_id": 1,
  "status": "active"
}
```

#### Update Bus
```
PUT /api/admin/buses/{id}
Authorization: Bearer {token}
Content-Type: application/json

{
  "status": "maintenance"
}
```

#### Delete Bus
```
DELETE /api/admin/buses/{id}
Authorization: Bearer {token}
```

#### Get All Feedback
```
GET /api/admin/feedback
Authorization: Bearer {token}
```

#### Get All Complaints
```
GET /api/admin/complaints
Authorization: Bearer {token}
```

#### Respond to Complaint
```
PUT /api/admin/complaints/{id}
Authorization: Bearer {token}
Content-Type: application/json

{
  "admin_response": "We will look into this issue",
  "status": "resolved"
}
```

### Driver Endpoints (Requires driver role)

#### Get Profile
```
GET /api/driver/profile
Authorization: Bearer {token}
```

#### Get Route
```
GET /api/driver/route
Authorization: Bearer {token}
```

#### Update Bus Status
```
PUT /api/driver/status
Authorization: Bearer {token}
Content-Type: application/json

{
  "status": "active"
}
```

### Chat Endpoints (All authenticated users)

#### Get Messages
```
GET /api/chat/{busPointId}
Authorization: Bearer {token}
```

#### Send Message
```
POST /api/chat/{busPointId}
Authorization: Bearer {token}
Content-Type: application/json

{
  "message": "Hello everyone!"
}
```

## Database Schema

### Tables Created:
- users (with role: student/admin/driver)
- students
- buses
- drivers
- bus_routes
- bus_points
- bus_timings
- feedback
- complaints
- chat_messages

## Testing

Run tests:
```bash
php artisan test
```

## Production Deployment

1. Set `APP_ENV=production` and `APP_DEBUG=false` in `.env`
2. Run `php artisan config:cache`
3. Run `php artisan route:cache`
4. Run `php artisan view:cache`
5. Set up proper web server (Apache/Nginx)

## Security Features

- Laravel Sanctum for API authentication
- CORS configured for frontend (localhost:5173)
- Role-based access control
- Input validation on all endpoints
- Password hashing
- CSRF protection

## Notes

- All API routes are prefixed with `/api`
- Authentication uses Bearer tokens
- Student registration requires admin approval before login
- Chat is organized by bus points
- Real-time features can be added using Laravel Echo + Pusher