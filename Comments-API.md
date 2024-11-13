# Blogging System - Comments API

This document outlines the API endpoints for managing comments in the Blogging System. Each endpoint includes example requests and responses.

## Base URL
All endpoints for this API are prefixed with `/comments`.

## API Endpoints

### 1. Create Comments Table
- **Endpoint**: `GET /comments/createCommentsTable`
- **Description**: Creates the comments table in the database.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/comments/createCommentsTable"
}
```

**Example Response**:
```json
{
    "message": "Comments table created successfully"
}
```

---

### 2. Create a New Comment
- **Endpoint**: `POST /comments/createComment`
- **Description**: Creates a new comment for a specific post.

**Example Request**:
```json
{
    "method": "POST",
    "url": "/comments/createComment",
    "body": {
        "content": "This is a comment on the post.",
        "postId": 1,
        "userId": 2
    }
}
```

**Example Response**:
```json
{
    "id": 1,
    "content": "This is a comment on the post.",
    "postId": 1,
    "userId": 2,
    "createdAt": "2024-11-08T10:00:00.000Z",
    "updatedAt": "2024-11-08T10:00:00.000Z"
}
```

---

### 3. Get Comments by Post ID
- **Endpoint**: `GET /comments/getAllComments/:postId`
- **Description**: Retrieves all comments for a specific post by its ID.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/comments/getAllComments/1"
}
```

**Example Response**:
```json
[
    {
        "id": 1,
        "content": "This is a comment on the post.",
        "postId": 1,
        "userId": 2,
        "createdAt": "2024-11-08T10:00:00.000Z",
        "updatedAt": "2024-11-08T10:00:00.000Z"
    },
    {
        // Additional comment objects...
    }
]
```