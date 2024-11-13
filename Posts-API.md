# Blogging System - Posts API

This document outlines the API endpoints for managing blog posts in the Blogging System. Each endpoint includes example requests and responses.

## Base URL
All endpoints for this API are prefixed with `/posts/`.

## API Endpoints

### 1. Create Posts Table
- **Endpoint**: `GET /posts/createPostsTable`
- **Description**: Creates the posts table in the database.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/posts/createPostsTable"
}
```

**Example Response**:
```json
{
    "message": "Posts table created successfully"
}
```

---

### 2. Create a New Post
- **Endpoint**: `POST /posts/createPost`
- **Description**: Creates a new blog post.

**Example Request**:
```json
{
    "method": "POST",
    "url": "/posts/createPost",
    "body": {
        "title": "My First Post",
        "content": "This is the content of my first post.",
        "userId": 1
    }
}
```

**Example Response**:
```json
{
    "id": 1,
    "title": "My First Post",
    "content": "This is the content of my first post.",
    "userId": 1,
    "createdAt": "2024-11-08T10:00:00.000Z",
    "updatedAt": "2024-11-08T10:00:00.000Z"
}
```

---

### 3. Get All Posts
- **Endpoint**: `GET /posts/getAllPosts`
- **Description**: Retrieves all blog posts with associated users, categories, and comments.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/posts/getAllPosts"
}
```

**Example Response**:
```json
[
    {
        "id": 1,
        "title": "My First Post",
        "content": "This is the content of my first post.",
        "userId": 1,
        "createdAt": "2024-11-08T10:00:00.000Z",
        "updatedAt": "2024-11-08T10:00:00.000Z",
        "user": {
            "id": 1,
            "username": "JohnDoe",
            "email": "johndoe@example.com"
        },
        "categories": [],
        "comments": []
    }
]
```

---

### 4. Get a Post by ID
- **Endpoint**: `GET /posts/getPostById/:id`
- **Description**: Retrieves a specific post by its ID.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/posts/getPostById/1"
}
```

**Example Response**:
```json
{
    "id": 1,
    "title": "My First Post",
    "content": "This is the content of my first post.",
    "userId": 1,
    "createdAt": "2024-11-08T10:00:00.000Z",
    "updatedAt": "2024-11-08T10:00:00.000Z",
    "user": {
        "id": 1,
        "username": "JohnDoe",
        "email": "johndoe@example.com"
    },
    "categories": [],
    "comments": []
}
```

---

### 5. Update a Post by ID
- **Endpoint**: `PUT /posts/updatePost/:id`
- **Description**: Updates an existing post by its ID.

**Example Request**:
```json
{
    "method": "PUT",
    "url": "/posts/updatePost/1",
    "body": {
        "title": "Updated Post Title",
        "content": "This is the updated content of the post."
    }
}
```

**Example Response**:
```json
{
    "id": 1,
    "title": "Updated Post Title",
    "content": "This is the updated content of the post.",
    "userId": 1,
    "createdAt": "2024-11-08T10:00:00.000Z",
    "updatedAt": "2024-11-08T12:21:30.844Z"
}
```

---

### 6. Delete a Post by ID
- **Endpoint**: `DELETE /posts/deletePost/:id`
- **Description**: Deletes a specific post by its ID.

**Example Request**:
```json
{
    "method": "DELETE",
    "url": "/posts/deletePost/1"
}
```

**Example Response**:
```json
{
    "message": "Post deleted successfully"
}
```