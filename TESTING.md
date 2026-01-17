# Testing Guide for E-commerce Platform

This document provides instructions for testing the e-commerce platform.

## Prerequisites

Before running tests, ensure you have:

- Node.js (v14 or higher)
- npm (v6 or higher)
- MongoDB (local installation or cloud instance)

## Setup for Testing

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Set Up Environment Variables**
   Copy the example environment file and update values as needed:
   ```bash
   cp .env.example .env
   ```
   
   Update the `.env` file with your actual configuration values.

3. **Verify Project Structure**
   Run the structure verification script:
   ```bash
   node verify-project.js
   ```

## Running Tests

### 1. Unit Tests
Run unit tests using Jest:
```bash
npm test
```

To run tests in watch mode:
```bash
npm run test:watch
```

To generate coverage report:
```bash
npm run test:coverage
```

### 2. Linting
Check code quality with ESLint:
```bash
npm run lint
```

Fix auto-fixable issues:
```bash
npm run lint:fix
```

### 3. Formatting
Format code with Prettier:
```bash
npm run format
```

## Manual Testing

### 1. Starting the Development Server
```bash
npm run dev
```

### 2. API Endpoint Testing
Once the server is running, you can test these endpoints:

- GET `/health` - Health check endpoint
- POST `/api/auth/register` - User registration
- POST `/api/auth/login` - User login
- GET `/api/products` - Get all products
- GET `/api/products/:id` - Get product by ID
- POST `/api/products` - Create a new product (requires authentication)

### 3. Using cURL for Quick Tests
Health check:
```bash
curl http://localhost:3000/health
```

Products endpoint:
```bash
curl http://localhost:3000/api/products
```

## Test Structure

The test suite is organized as follows:

```
src/
├── __tests__/           # Test files
│   ├── app.test.js      # Application-level tests
│   ├── auth.test.js     # Authentication tests
│   ├── products.test.js # Product-related tests
│   └── integration/     # Integration tests
└── ...
```

## Writing Tests

### Adding New Tests

Create new test files in the `src/__tests__/` directory. Follow the naming convention `*.test.js`.

Example test file:
```javascript
const request = require('supertest');
const app = require('../server');

describe('Sample Test Suite', () => {
  test('should return 200 for health check', async () => {
    const response = await request(app)
      .get('/health')
      .expect(200);
      
    expect(response.body.status).toBe('OK');
  });
});
```

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Ensure MongoDB is running locally or your connection string is correct
   - Check the `MONGODB_URI` in your `.env` file

2. **Port Already in Use**
   - Change the `PORT` variable in your `.env` file
   - Kill existing processes on the port: `lsof -ti:3000 | xargs kill -9`

3. **Missing Dependencies**
   - Run `npm install` to install all dependencies
   - Clear npm cache if needed: `npm cache clean --force`

## Continuous Integration

The project is configured for CI/CD. The following checks are performed in the pipeline:

- Code formatting with Prettier
- Code quality with ESLint
- Unit tests with Jest
- Security audit of dependencies

## Test Coverage

Aim for at least 80% test coverage on critical business logic. Focus on:

- Authentication flows
- Payment processing
- Order management
- Data validation
- Error handling

---

Continue to the main [README](./README.md) for general project information.