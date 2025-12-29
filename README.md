# Task Management Application

A full-stack task management application built with Laravel 11 (Backend) and React (Frontend).

## 👤 Author

**Mahmoud Elsayed**

- **GitHub**: [https://github.com/Mahmoud-Eid-Elsayed](https://github.com/Mahmoud-Eid-Elsayed)
- **LinkedIn**: [https://www.linkedin.com/in/mahmoud-elsayed/](https://www.linkedin.com/in/mahmoud-elsayed/)

## 🔗 Resources

- **Postman Documentation**: [https://www.postman.com/learnify-171660/workspace/task-management-application](https://www.postman.com/learnify-171660/workspace/task-management-application)
- **GitHub Repository**: [https://github.com/Mahmoud-Eid-Elsayed/task-management-system.git](https://github.com/Mahmoud-Eid-Elsayed/task-management-system.git)

---

## 📋 Table of Contents

1. [Features](#features)
2. [Screenshots](#-screenshots)
3. [Tech Stack](#tech-stack)
4. [Prerequisites](#prerequisites)
5. [Installation & Setup](#installation--setup)
   - [Backend Setup](#backend-setup)
   - [Frontend Setup](#frontend-setup)
6. [API Endpoints](#api-endpoints)
   - [Authentication Endpoints](#authentication-endpoints)
   - [Task Endpoints](#task-endpoints)
7. [Testing with Postman](#testing-with-postman)
8. [Project Structure](#project-structure)
9. [Database Schema](#database-schema)
10. [Features Implemented](#features-implemented)
11. [Assumptions Made](#assumptions-made)
12. [Common Issues and Solutions](#common-issues-and-solutions)
13. [Future Enhancements](#future-enhancements)

---

## Features

- ✅ User Registration and Authentication (JWT)
- ✅ Create, Read, Update, Delete (CRUD) Tasks
- ✅ Task Status Management (Pending, In Progress, Done)
- ✅ Protected Routes
- ✅ Responsive Design
- ✅ Real-time API Integration

## 📸 Screenshots

### 1. Registration Page

![Registration](frontend/public/assets/project_screenshoots/01-register.jpg)

### 2. Full Page View

![Full Page](frontend/public/assets/project_screenshoots/02-FullPage.jpg)

### 3. Create Task Modal

![Create Task Modal](frontend/public/assets/project_screenshoots/03-creatTask.jpg)

### 4. Create Task View

![Create Task View](frontend/public/assets/project_screenshoots/04-CreatTask%20View.jpg)

### 5. Task Status Management

![All Status](frontend/public/assets/project_screenshoots/05-all%20Status.jpg)

### 6. Delete Task

![Delete Task](frontend/public/assets/project_screenshoots/06-delete%20Task.jpg)

## Tech Stack

### Backend

- Laravel 11
- PHP 8.2+
- MySQL
- JWT Authentication (php-open-source-saver/jwt-auth)

### Frontend

- React 18
- React Router DOM
- Axios
- CSS3

## Prerequisites

Before you begin, ensure you have the following installed:

- PHP 8.2 or higher
- Composer
- Node.js 16+ and npm
- MySQL
- Git (optional)

## Installation & Setup

### Backend Setup

#### 1. Clone or Download the Project

```bash
cd E:/01-Programs-Freelancer-S
git clone https://github.com/Mahmoud-Eid-Elsayed/task-management-system.git task-manager-app
# OR just create the folder manually
mkdir task-manager-app
cd task-manager-app
```

#### 2. Create Laravel Project

```bash
composer create-project laravel/laravel backend
cd backend
```

#### 3. Install JWT Package

```bash
composer require php-open-source-saver/jwt-auth
```

#### 4. Publish JWT Configuration

```bash
php artisan vendor:publish --provider="PHPOpenSourceSaver\JWTAuth\Providers\LaravelServiceProvider"
```

#### 5. Generate JWT Secret

```bash
php artisan jwt:secret
```

#### 6. Configure Database

Create a MySQL database named `task_management`:

```sql
CREATE DATABASE task_management;
```

Update `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=task_management
DB_USERNAME=root
DB_PASSWORD=
```

#### 7. Run Migrations

```bash
php artisan migrate
```

#### 8. Update Auth Configuration

In `config/auth.php`, ensure the API guard is configured:

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
    'api' => [
        'driver' => 'jwt',
        'provider' => 'users',
    ],
],
```

#### 9. Start Backend Server

```bash
php artisan serve
```

Backend will run at: `http://127.0.0.1:8000`

### Frontend Setup

Open a new terminal window.

#### 1. Navigate to Project Root

```bash
cd E:/01-Programs-Freelancer-S/task-manager-app
```

#### 2. Create React App

```bash
npx create-react-app frontend
cd frontend
```

#### 3. Install Dependencies

```bash
npm install axios react-router-dom
```

#### 4. Start Frontend Server

```bash
npm start
```

Frontend will run at: `http://localhost:3000`

## API Endpoints

### Authentication Endpoints

#### Register User

- **URL**: `POST /api/register`
- **Body**:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

- **Response**:

```json
{
    "message": "User registered successfully",
    "user": { ... },
    "token": "eyJ0eXAiOiJKV1QiLCJhbG..."
}
```

#### Login

- **URL**: `POST /api/login`
- **Body**:

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

- **Response**:

```json
{
    "message": "Login successful",
    "token": "eyJ0eXAiOiJKV1QiLCJhbG...",
    "user": { ... }
}
```

#### Logout (Protected)

- **URL**: `POST /api/logout`
- **Headers**: `Authorization: Bearer {token}`
- **Response**:

```json
{
  "message": "Successfully logged out"
}
```

#### Get Current User (Protected)

- **URL**: `GET /api/me`
- **Headers**: `Authorization: Bearer {token}`

### Task Endpoints

All task endpoints require authentication header:

```
Authorization: Bearer {your-token-here}
```

#### Get All Tasks

- **URL**: `GET /api/tasks`
- **Response**:

```json
{
  "tasks": [
    {
      "id": 1,
      "user_id": 1,
      "title": "Complete Laravel Backend",
      "description": "Build the task management API",
      "status": "in_progress",
      "created_at": "2024-12-29T00:25:50.000000Z",
      "updated_at": "2024-12-29T00:25:50.000000Z"
    }
  ]
}
```

#### Create Task

- **URL**: `POST /api/tasks`
- **Body**:

```json
{
  "title": "Task Title",
  "description": "Task description (optional)",
  "status": "pending"
}
```

- **Response**:

```json
{
    "message": "Task created successfully",
    "task": { ... }
}
```

#### Get Single Task

- **URL**: `GET /api/tasks/{id}`
- **Response**:

```json
{
    "task": { ... }
}
```

#### Update Task

- **URL**: `PUT /api/tasks/{id}`
- **Body**:

```json
{
  "title": "Updated Title",
  "description": "Updated description",
  "status": "done"
}
```

- **Response**:

```json
{
    "message": "Task updated successfully",
    "task": { ... }
}
```

#### Delete Task

- **URL**: `DELETE /api/tasks/{id}`
- **Response**:

```json
{
  "message": "Task deleted successfully"
}
```

## Testing with Postman

For detailed API testing, refer to the [Postman Documentation](https://www.postman.com/learnify-171660/workspace/task-management-application).

### Quick Start:

1. **Register a new user** using `POST /api/register`
2. **Copy the token** from the response
3. **Use the token** in Authorization header for protected routes:
   - Header: `Authorization`
   - Value: `Bearer your-token-here`

## Project Structure

```
task-manager-app/
├── backend/
│   ├── app/
│   │   ├── Http/
│   │   │   └── Controllers/
│   │   │       ├── AuthController.php
│   │   │       └── TaskController.php
│   │   └── Models/
│   │       ├── User.php
│   │       └── Task.php
│   ├── config/
│   │   ├── auth.php
│   │   ├── cors.php
│   │   └── jwt.php
│   ├── database/
│   │   └── migrations/
│   ├── routes/
│   │   └── api.php
│   └── .env
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   │   └── ProtectedRoute.js
    │   ├── context/
    │   │   └── AuthContext.js
    │   ├── pages/
    │   │   ├── Login.js
    │   │   ├── Register.js
    │   │   ├── Tasks.js
    │   │   ├── Auth.css
    │   │   └── Tasks.css
    │   ├── services/
    │   │   └── api.js
    │   ├── App.js
    │   └── index.js
    └── package.json
```

## Database Schema

### users

- id (Primary Key)
- name (String)
- email (String, Unique)
- password (Hashed String)
- created_at
- updated_at

### tasks

- id (Primary Key)
- user_id (Foreign Key → users.id)
- title (String, Required)
- description (Text, Nullable)
- status (Enum: pending, in_progress, done)
- created_at
- updated_at

## Features Implemented

✅ User Registration with validation  
✅ User Login with JWT tokens  
✅ Secure password hashing  
✅ Protected API routes  
✅ Task CRUD operations  
✅ User-specific task isolation  
✅ Task status management  
✅ Frontend authentication context  
✅ Protected frontend routes  
✅ Responsive UI design  
✅ Loading and error states  
✅ CORS configuration

## Assumptions Made

1. Single user system (no sharing tasks between users)
2. Tasks belong to individual users only
3. Status can only be: pending, in_progress, or done
4. Email must be unique for registration
5. Password minimum length is 6 characters
6. Token is stored in localStorage (for simplicity)
7. No email verification required
8. No password reset functionality
9. Basic responsive design (mobile-friendly)

## Common Issues and Solutions

### Issue 1: CORS Error

**Solution**: Make sure CORS is properly configured in `config/cors.php` and `bootstrap/app.php`

### Issue 2: 401 Unauthorized

**Solution**: Ensure you're sending the correct Bearer token in the Authorization header

### Issue 3: Token Invalid/Expired

**Solution**: Login again to get a new token

### Issue 4: Database Connection Error

**Solution**: Check `.env` file has correct database credentials and database exists

### Issue 5: JWT Secret Not Set

**Solution**: Run `php artisan jwt:secret`

### Issue 6: Auth guard [api] is not defined

**Solution**: Ensure the 'api' guard is properly configured in `config/auth.php` inside the 'guards' array

## Future Enhancements (Not Implemented)

- Task priorities
- Task due dates
- Task categories/tags
- Task search and filtering
- Pagination for large task lists
- Email notifications
- Password reset functionality
- User profile management
- Task sharing between users
- Dark mode
- Drag and drop task reordering

## Contributing

This is a technical assessment project. Not open for contributions.

## License

This project is created for assessment purposes.

## Contact

For any questions regarding this project, please contact the developer.

---

**Author**: Mahmoud Elsayed  
**GitHub**: [https://github.com/Mahmoud-Eid-Elsayed](https://github.com/Mahmoud-Eid-Elsayed)  
**LinkedIn**: [https://www.linkedin.com/in/mahmoud-elsayed/](https://www.linkedin.com/in/mahmoud-elsayed/)
