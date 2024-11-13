# Blogging System - Users API

This document outlines the API endpoints for managing users in the Blogging System. Each endpoint includes example requests and responses.

## Base URL
All endpoints for this API are prefixed with `/users/`.

## API Endpoints

### 1. Create Users Table
- **Endpoint**: `GET /users/createUsersTable`
- **Description**: Creates the users table in the database.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/users/createUsersTable"
}
```

**Example Response**:
```json
{
    "message": "Users table created successfully"
}
```

---

### 2. Create a New User
- **Endpoint**: `POST /users/createUser`
- **Description**: Creates a new user.

**Example Request**:
```json
{
    "method": "POST",
    "url": "/users/createUser",
    "body": {
        "username": "JaneDoe",
        "email": "janedoe@example.com",
        "password": "securepassword123"
    }
}
```

**Example Response**:
```json
{
    "id": 1,
    "username": "JaneDoe",
    "email": "janedoe@example.com",
    "password": "securepassword123",
    "createdAt": "2024-11-08T10:00:00.000Z",
    "updatedAt": "2024-11-08T10:00:00.000Z"
}
```

---

### 3. Get All Users
- **Endpoint**: `GET /users/getAllUsers`
- **Description**: Retrieves all users.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/users/getAllUsers"
}
```

**Example Response**:
```json
[
    {
        "id": 1,
        "username": "JaneDoe",
        "email": "janedoe@example.com",
        "createdAt": "2024-11-08T10:00:00.000Z",
        "updatedAt": "2024-11-08T10:00:00.000Z"
    },
    {
        // Additional user objects...
    }
]
```

---

### 4. Get User by ID
- **Endpoint**: `GET /users/getUserById/:id`
- **Description**: Retrieves a specific user by their ID.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/users/getUserById/1"
}
```

**Example Response**:
```json
{
    "id": 1,
    "username": "JaneDoe",
    "email": "janedoe@example.com",
    "createdAt": "2024-11-08T10:00:00.000Z",
    "updatedAt": "2024-11-08T10:00:00.000Z"
}
```

---

### 5. Update User by ID
- **Endpoint**: `PUT /users/updateUser/:id`
- **Description**: Updates an existing user by their ID.

**Example Request**:
```json
{
    "method": "PUT",
    "url": "/users/updateUser/1",
    "body": {
        "username": "JaneSmith",
        "email": "janesmith@example.com"
    }
}
```

**Example Response**:
```json
{
    "id": 1,
    "username": "JaneSmith",
    "email": "janesmith@example.com",
    "createdAt": "2024-11-08T10:00:00.000Z",
    "updatedAt": "2024-11-08T12:21:30.844Z"
}
```

---

### 6. Delete User by ID
- **Endpoint**: `DELETE /users/deleteUser/:id`
- **Description**: Deletes a specific user by their ID.

**Example Request**:
```json
{
    "method": "DELETE",
    "url": "/users/deleteUser/1"
}
```

**Example Response**:
```json
{
    "message": "User deleted successfully"
}
```