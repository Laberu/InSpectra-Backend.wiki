## Base URL
```http://localhost:3001```


## Endpoints

### File Upload
**POST /upload**  
Uploads multiple photos to a user-specific directory.

**Headers:**
- `Content-Type`: `multipart/form-data`

**Cookies:**
- `userid`: User ID for folder organization.

**Form Data:**
- `photos`: Array of image files (up to 50 files, max 5MB each).

**Responses:**
- `200 OK`: Files uploaded successfully.
    ```json
    {
      "message": "Files uploaded successfully!",
      "files": [
        {
          "filename": "1719242134-image.jpg",
          "path": "/uploads/12345/1719242134-image.jpg"
        }
      ]
    }
    ```
- `400 Bad Request`: No files uploaded.
- `500 Internal Server Error`: Missing or invalid user ID.

### Serve Uploaded Files
**GET /uploads/:userId/:filename**  
Serves uploaded files from the `/uploads` directory.

**Example:**
```http://localhost:3001/uploads/12345/1719242134-image.jpg```


**Responses:**
- `200 OK`: Returns the requested image file.
- `404 Not Found`: File not found.

### Test Cookies
**GET /test-cookies**  
Prints all cookies to the server terminal for debugging.

**Responses:**
- `200 OK`: Message confirming cookies were logged.

## File Storage
- Files are stored in `/uploads/{userId}`.
- User folders are created dynamically.
- Files are named with a timestamp prefix to avoid conflicts.

## Error Handling
- Missing `userid` cookie returns a `500` error.
- File size exceeds 5MB returns a `413 Payload Too Large`.

## Server Details
- Runs on `http://localhost:3001`.
- Serves static files from the `/public` and `/uploads` directories.