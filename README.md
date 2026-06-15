# API Testing — Postman Collections

REST API test collections built with **Postman** and runnable via **Newman** (CLI), covering functional, schema, and error-handling validation — based on real QA experience testing REST endpoints against user story acceptance criteria.

---

## 📁 Project Structure

```
api-testing-postman-collections/
├── collections/
│   ├── users-api-tests.json
│   └── posts-api-tests.json
├── environments/
│   └── test-environment.json
├── reports/
│   └── (Newman HTML reports generated here)
├── run-tests.sh
└── README.md
```

---

## 🛠️ Setup

### Prerequisites
- [Postman](https://www.postman.com/downloads/) (to view/edit collections)
- [Node.js](https://nodejs.org/) (to run Newman CLI)

```bash
# Install Newman globally
npm install -g newman

# Install HTML reporter
npm install -g newman-reporter-html
```

---

## ▶️ Run Tests

```bash
# Run Users API collection
newman run collections/users-api-tests.json \
  --environment environments/test-environment.json \
  --reporters cli,html \
  --reporter-html-export reports/users-report.html

# Run Posts API collection
newman run collections/posts-api-tests.json \
  --environment environments/test-environment.json \
  --reporters cli,html \
  --reporter-html-export reports/posts-report.html
```

---

## 📋 Test Coverage

### Users API (`/users`)

| Test Case | Method | Endpoint | Assertion |
|---|---|---|---|
| Get all users | GET | `/users` | Status 200, array not empty |
| Get single user | GET | `/users/1` | Status 200, id=1 |
| Get non-existent user | GET | `/users/999` | Status 404 |
| Create new user | POST | `/users` | Status 201, id returned |
| Update user | PUT | `/users/1` | Status 200, fields updated |
| Delete user | DELETE | `/users/1` | Status 200 |
| Schema validation | GET | `/users/1` | All required fields present |

### Posts API (`/posts`)

| Test Case | Method | Endpoint | Assertion |
|---|---|---|---|
| Get all posts | GET | `/posts` | Status 200, 100 records |
| Get post by ID | GET | `/posts/1` | Status 200, correct body |
| Filter by userId | GET | `/posts?userId=1` | All posts belong to userId=1 |
| Create post | POST | `/posts` | Status 201, title/body echoed |
| Invalid request body | POST | `/posts` | Handles missing fields gracefully |

---

## 📄 Sample Test Scripts (Postman JS)

### Status code check
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

### Response time check
```javascript
pm.test("Response time is under 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

### Schema validation
```javascript
pm.test("User schema is valid", function () {
    const user = pm.response.json();
    pm.expect(user).to.have.property("id");
    pm.expect(user).to.have.property("name");
    pm.expect(user).to.have.property("email");
    pm.expect(user).to.have.property("username");
    pm.expect(user.id).to.be.a("number");
    pm.expect(user.email).to.include("@");
});
```

### Response body assertion
```javascript
pm.test("User ID matches request", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData.id).to.eql(1);
});
```

### Error handling — 404 check
```javascript
pm.test("Non-existent user returns 404", function () {
    pm.response.to.have.status(404);
    const body = pm.response.json();
    pm.expect(body).to.be.empty;
});
```

### Environment variable usage
```javascript
// Set variable after login
pm.environment.set("user_id", pm.response.json().id);

// Use in next request URL: {{base_url}}/users/{{user_id}}
```

---

## 🌍 Environment Variables

| Variable | Description | Example |
|---|---|---|
| `base_url` | API base URL | `https://jsonplaceholder.typicode.com` |
| `user_id` | Dynamically set after create | `11` |
| `post_id` | Dynamically set after create | `101` |

---

## ✅ Testing Approach

This collection follows the same methodology used in professional QA:

1. **Functional testing** — verify endpoints return correct data
2. **Schema validation** — confirm all required fields and types are present
3. **Error handling** — test 4xx responses and edge cases
4. **Performance** — assert response times are within acceptable thresholds
5. **Data chaining** — pass values between requests using environment variables

---

## 👩‍💻 Author

**Ashwini Deshpande** — ISTQB Certified QA Engineer  
[LinkedIn](https://www.linkedin.com/in/dashwini) 
