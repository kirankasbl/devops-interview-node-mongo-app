# DevOps Interview Assignment — Node.js + MongoDB App

This is a small Node.js + Express application that connects to MongoDB
and provides two routes for working with users.

Your tasks are:

1. Create a Dockerfile to containerize the Node.js app.
2. Create a docker-compose.yml to run:
   - this Node.js API
   - MongoDB
3. Make the application run in Docker and return responses.
4. Create a Bitbucket pipeline (bitbucket-pipelines.yml) that:
   - installs dependencies
   - builds a Docker image

---

## Testing the API

Once the application is running, use these curl commands to test:

```bash
# Test root endpoint
curl http://localhost:3000/

# Get all users
curl http://localhost:3000/users

# Create a new user
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'

# Verify user was created
curl http://localhost:3000/users
```

### Expected Responses

| Endpoint | Method | Expected Response |
|----------|--------|-------------------|
| `/` | GET | `API is running...` |
| `/users` | GET | `[]` (empty array initially) |
| `/users` | POST | `{"name":"John","email":"john@example.com","_id":"...","__v":0}` |
| `/users` | GET | `[{"_id":"...","name":"John","email":"john@example.com","__v":0}]` |
