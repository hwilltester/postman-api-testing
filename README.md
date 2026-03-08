# Simple API Testing with Postman

A beginner-friendly API testing project using Postman and the free [JSONPlaceholder](https://jsonplaceholder.typicode.com) API. Built to demonstrate practical API testing skills including positive and negative test cases, environment variables, and automated test scripts.

---

## What This Project Covers

| HTTP Method | Endpoint | Purpose |
|-------------|----------|---------|
| GET | /users | Fetch all users |
| GET | /users/:id | Fetch a single user |
| POST | /users | Create a new user |
| PUT | /users/:id | Replace a user completely |
| PATCH | /users/:id | Update part of a user |
| DELETE | /users/:id | Delete a user |
| GET | /posts | Fetch all posts |
| GET | /posts?userId= | Filter posts by user |
| POST | /posts | Create a new post |

Negative test cases are included for invalid IDs and empty request bodies.

---

## Files

```
├── Simple_API_Testing.postman_collection.json   # All requests and test scripts
├── Simple_API_Testing.postman_environment.json  # Environment variables
└── Postman_Test_Guide.docx                      # Step-by-step guide to run the tests
```

---

## How to Run

1. Open Postman
2. Click **Import** and select `Simple_API_Testing.postman_collection.json`
3. Click **Import** again and select `Simple_API_Testing.postman_environment.json`
4. In the top-right dropdown, select **Simple API Testing Environment**
5. Open the **Users** folder and send requests in order
6. Check the **Test Results** tab after each request

To run everything at once, right-click the collection and choose **Run Collection**.

---

## Environment Variables

| Variable | Default Value | Description |
|----------|--------------|-------------|
| `base_url` | `https://jsonplaceholder.typicode.com` | API base URL |
| `user_id` | `1` | Set automatically after Get All Users runs |
| `invalid_id` | `99999` | Used in negative tests |
| `new_user_name` | `Test User` | Name used when creating a user |
| `created_user_id` | _(auto-filled)_ | Set automatically after POST create user |

---

## Test Scripts

Every request has automated test assertions written in JavaScript. Each line is commented in plain English explaining what it checks and why.

Example from **Get All Users**:
```javascript
// Check that the server responded successfully
pm.test('Status code is 200', function () {
    pm.response.to.have.status(200);
});

// Check that the response body is a JSON array
pm.test('Response is an array', function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});
```

---

## No Setup Required

This project uses JSONPlaceholder, a free public REST API. No account, API key, or local server needed. Just install Postman and import the files.

---

## Tools Used

- [Postman](https://www.postman.com/)
- [JSONPlaceholder](https://jsonplaceholder.typicode.com) - Free fake REST API for testing
