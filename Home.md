# Blogging System with Sequelize

## Overview

The **Blogging System** is a simple and scalable blogging platform built using Node.js, Express, Sequelize, and MySQL. This project allows users to create, update, delete, and view blog posts while supporting user authentication and categorization of posts. The application is designed to be modular and easy to extend.

### Technologies Used

- **Node.js**: JavaScript runtime for building the server-side application.
- **Express**: A minimal and flexible Node.js web application framework.
- **Sequelize**: Promise-based ORM for Node.js for interacting with MySQL database.
- **MySQL**: Relational database for storing user and post data.
- **Jest**: Testing framework for running unit and integration tests.
- **Docker**: Containerization for easy development and deployment.

### Project Structure

The project is organized as follows:

```
/blogging-system-sequelize
│
├── dist/                       # Compiled output (if applicable)
├── node_modules/              # Dependencies
├── package.json                # NPM package configuration
├── package-lock.json           # Exact versions of dependencies
├── tsconfig.json               # TypeScript configuration
├── jest.config.js              # Jest configuration
├── readme.md                   # Project documentation
├── docker-compose.test.yml      # Docker Compose configuration for testing
├── ERD.jpg                     # Entity Relationship Diagram
└── src/                        # Source code
    ├── _tests_/                # Test files
    ├── app.ts                  # Main application file
    ├── config/                 # Configuration files
    ├── controllers/            # Business logic controllers
    ├── models/                 # Database models
    └── routes/                 # API routes
```

### Routes Overview

The application provides four main routes for managing:

1. **Posts**
2. **Users**
3. **Categories**
4. **Comments**

## Example Routes

Below are some example routes that demonstrate how to interact with the blogging system.

### 1. Create a Post
- **Endpoint**: `POST /posts/createPost`

### 2. Get All Posts
- **Endpoint**: `GET /posts/getAllPosts`

### 3. Get a Post by ID
- **Endpoint**: `GET /posts/getPostById/:id`

### 4. Update a Post
- **Endpoint**: `PUT /posts/:id`

### 5. Delete a Post
- **Endpoint**: `DELETE /posts/:id`

## Getting Started

To run this project locally, you need to have Docker and Node.js installed. Here are the steps to get started:

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/blogging-system-sequelize.git
   cd blogging-system-sequelize
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up the database**
   If you're using Docker, you can use `docker-compose` to set up the MySQL container. Make sure you have a `docker-compose.yml` file that defines the MySQL service, or use the following example:

   ```yaml
   version: '3'
   services:
     db:
       image: mysql:latest
       environment:
         MYSQL_ROOT_PASSWORD: rootpassword
         MYSQL_USER: user
         MYSQL_PASSWORD: password
         MYSQL_DATABASE: blogging_db
       ports:
         - '3306:3306'
   ```

   Run the database container:
   ```bash
   docker-compose up -d
   ```

4. **Run the application**
   To start the application:
   ```bash
   npm start
   ```

Your app will be running on [http://localhost:3000](http://localhost:3000).

## Database ERD

![Database ERD](https://i.ibb.co/HPCFhmC/ERD.jpg)