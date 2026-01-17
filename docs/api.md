# API Documentation

This document provides detailed information about the available API endpoints for the e-commerce platform.

## Authentication

All private endpoints require a valid JWT token in the Authorization header:

```
Authorization: Bearer <token>
```

## Endpoints

### Authentication

#### Register User
- **POST** `/api/auth/register`
- **Description**: Register a new user account
- **Request Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "securepassword",
    "firstName": "John",
    "lastName": "Doe"
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "message": "User registered successfully",
    "token": "jwt_token",
    "user": {
      "id": "user_id",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe"
    }
  }
  ```

#### Login User
- **POST** `/api/auth/login`
- **Description**: Authenticate a user and return a JWT token
- **Request Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "securepassword"
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "message": "Login successful",
    "token": "jwt_token",
    "user": {
      "id": "user_id",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe"
    }
  }
  ```

### Products

#### Get All Products
- **GET** `/api/products`
- **Description**: Retrieve all active products with pagination
- **Query Parameters**:
  - `page` (optional): Page number (default: 1)
  - `limit` (optional): Items per page (default: 10)
- **Response**:
  ```json
  {
    "success": true,
    "data": [...],
    "pagination": {
      "currentPage": 1,
      "totalPages": 5,
      "totalProducts": 45,
      "hasNextPage": true,
      "hasPrevPage": false
    }
  }
  ```

#### Get Product by ID
- **GET** `/api/products/:id`
- **Description**: Retrieve a specific product by ID
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "product_id",
      "name": "Product Name",
      "description": "Product Description",
      "price": 29.99,
      ...
    }
  }
  ```

#### Create Product (Admin Only)
- **POST** `/api/products`
- **Description**: Create a new product (admin access required)
- **Headers**: Authorization: Bearer <token>
- **Request Body**:
  ```json
  {
    "name": "New Product",
    "description": "Product Description",
    "price": 29.99,
    "category": "Electronics",
    "stock": 100
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "message": "Product created successfully",
    "data": { ... }
  }
  ```

#### Update Product (Admin Only)
- **PUT** `/api/products/:id`
- **Description**: Update an existing product (admin access required)
- **Headers**: Authorization: Bearer <token>
- **Response**:
  ```json
  {
    "success": true,
    "message": "Product updated successfully",
    "data": { ... }
  }
  ```

#### Delete Product (Admin Only)
- **DELETE** `/api/products/:id`
- **Description**: Mark a product as inactive (soft delete, admin access required)
- **Headers**: Authorization: Bearer <token>
- **Response**:
  ```json
  {
    "success": true,
    "message": "Product deleted successfully"
  }
  ```

### Users

Additional endpoints for user management would be documented here.

### Orders

Additional endpoints for order management would be documented here.

## Error Responses

All error responses follow this format:
```json
{
  "success": false,
  "message": "Error message"
}
```

## Rate Limiting

The API implements rate limiting to prevent abuse. Each IP address is limited to 100 requests per 15-minute window.