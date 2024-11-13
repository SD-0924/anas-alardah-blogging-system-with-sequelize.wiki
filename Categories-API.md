# Blogging System - Categories API

This document outlines the API endpoints for managing categories in the Blogging System. Each endpoint includes example requests and responses.

## Base URL
All endpoints for this API are prefixed with `/categories/`.

## API Endpoints

### 1. Create Categories Table
- **Endpoint**: `GET /categories/createCategoriesTable`
- **Description**: Creates the categories table in the database.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/categories/createCategoriesTable"
}
```

**Example Response**:
```json
{
    "message": "Categories table created"
}
```

---

### 2. Create a New Category
- **Endpoint**: `POST /categories/createCategory`
- **Description**: Creates a new category for a specific post.

**Example Request**:
```json
{
    "method": "POST",
    "url": "/categories/createCategory",
    "body": {
        "description": "New Category",
        "postId": 1
    }
}
```

**Example Response**:
```json
{
    "category": {
        "id": 1,
        "description": "New Category",
        "postId": 1,
        "createdAt": "2024-11-08T10:00:00.000Z",
        "updatedAt": "2024-11-08T10:00:00.000Z"
    },
    "postCategories": {
        "postId": 1,
        "categoryId": 1,
        "createdAt": "2024-11-08T10:00:00.000Z",
        "updatedAt": "2024-11-08T10:00:00.000Z"
    }
}
```

---

### 3. Get Categories by Post ID
- **Endpoint**: `GET /categories/getCategoriesByPostId/:postId`
- **Description**: Retrieves all categories associated with a specific post by its ID.

**Example Request**:
```json
{
    "method": "GET",
    "url": "/categories/getCategoriesByPostId/1"
}
```

**Example Response**:
```json
[
    {
        "postId": 1,
        "categoryId": 1,
    },
    {
        // Additional category objects...
    }
]
```