# Threadbase Vote Endpoint

## API Endpoint

POST /posts/:id/vote

## Testing

The endpoint was tested using Thunder Client.

- POST /posts/1/vote → 201 Created
- POST /posts/1/vote again → 409 Conflict
- POST /posts/999999/vote → 404 Not Found
- POST /posts/abc/vote → 400 Bad Request

## Features

- Prisma transaction
- Atomic score increment
- Duplicate vote prevention
- Error handling