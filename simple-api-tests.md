# Simple API Tests (Practice)

## 1. GET /users – Retrieve list of users

**Endpoint (example):**  
`GET https://api.example.com/users`

**Goal:**  
Verify that the API returns a list of users with HTTP status code 200.

**Basic Checks:**

- Response status code is `200 OK`.  
- Response body is a JSON array.  
- Each user object has basic fields like `id`, `name`, and `email`.

---

## 2. GET /users/{id} – Retrieve single user

**Endpoint (example):**  
`GET https://api.example.com/users/5`

**Expected:**

- Status code `200 OK` if user exists.  
- JSON object with fields: `id`, `name`, `email`.  
- `id` in the response should match the requested id.

**Negative case:**

- If user does not exist, status code `404 Not Found`.  
- Helpful error message in JSON.

---

## 3. POST /users – Create new user

**Endpoint (example):**  
`POST https://api.example.com/users`

**Request Body (JSON example):**

```json
{
  "name": "Test User",
  "email": "testuser@example.com"
}
```

**Expected:**

- Status code `201 Created`.  
- Response body contains the new user with an `id`.  
- `Content-Type` header is `application/json`.

**Negative test idea:**

- Send request without `email` and expect validation error with `400 Bad Request`.

---

These are very basic examples just to practice thinking about API testing.
