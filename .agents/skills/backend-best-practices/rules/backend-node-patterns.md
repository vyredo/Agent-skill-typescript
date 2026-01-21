# Rule: Backend Node.js Patterns

Service layering, boundaries, background jobs, graceful shutdown, and config/validation patterns for Node.js backend
applications.

## When to Apply

- When architecting new Node.js services
- When refactoring existing codebase
- When implementing background jobs
- When configuring application settings
- When handling shutdown processes

## Service Layering

### Architecture Pattern

```
├── controllers/    # API endpoints and request handling
├── services/       # Business logic and service orchestration
├── repositories/   # Data access layer (DB queries)
├── models/         # Data models and validation
├── middlewares/    # Request/response processing
└── utils/          # Helper functions and utilities
```

### Boundaries

- Controllers: Handle HTTP requests/responses
- Services: Implement business logic
- Repositories: Abstract data sources
- Models: Validate and serialize data

## Background Jobs

### Job Queues

- Use Bull or Bee-Queue for job processing
- Separate worker processes from API server
- Implement retry logic for failed jobs
- Monitor job queue metrics

### Job Example

```javascript
// jobs/sendEmailJob.js
const Queue = require('bull');
const emailQueue = new Queue('email');

emailQueue.process(async job => {
  const { to, subject, body } = job.data;
  await sendEmail(to, subject, body);
  return { success: true };
});

// Usage
await emailQueue.add({
  to: 'user@example.com',
  subject: 'Welcome',
  body: 'Hello and welcome!',
});
```

## Graceful Shutdown

### Process Signals

Handle shutdown signals to clean up resources:

```javascript
process.on('SIGTERM', async () => {
  console.log('SIGTERM received, shutting down...');

  // Close DB connections
  await db.close();

  // Stop job queue
  await emailQueue.close();

  // Close HTTP server
  server.close(() => {
    console.log('HTTP server closed');
    process.exit(0);
  });
});
```

## Config/Validation Patterns

### Configuration

```javascript
// config/index.js
const Joi = require('joi');

const envVarsSchema = Joi.object({
  NODE_ENV: Joi.string().valid('development', 'test', 'production').required(),
  PORT: Joi.number().default(3000),
  DB_URL: Joi.string().required(),
  JWT_SECRET: Joi.string().required(),
  REDIS_URL: Joi.string().required(),
})
  .unknown()
  .required();

const { error, value: envVars } = envVarsSchema.validate(process.env);
if (error) {
  throw new Error(`Config validation error: ${error.message}`);
}

const config = {
  env: envVars.NODE_ENV,
  port: envVars.PORT,
  dbUrl: envVars.DB_URL,
  jwtSecret: envVars.JWT_SECRET,
  redisUrl: envVars.REDIS_URL,
};

module.exports = config;
```

### Validation

```javascript
// models/User.js
const Joi = require('joi');

const userSchema = Joi.object({
  id: Joi.string().uuid().required(),
  email: Joi.string().email().required(),
  password: Joi.string().min(8).required(),
  name: Joi.string().min(2).required(),
});

class User {
  constructor(data) {
    const { error, value } = userSchema.validate(data);
    if (error) {
      throw new Error(`User validation error: ${error.message}`);
    }
    Object.assign(this, value);
  }
}
```

## Output Format

When reviewing Node.js backend code, check for proper service layering, background job implementation, graceful
shutdown, and config/validation patterns. Identify improvements for maintainability and scalability.
