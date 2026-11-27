# Postman API Testing — Practical Guide

A compact guide for organizing API requests, writing automated assertions, testing CRUD flows, and reporting results.

## 1. Naming Convention

- **Collection:** `CareHub API`
- **Environment:** `CareHub — Local` (also `CareHub — Dev`, `CareHub — QA` if applicable)
- **Folders:** `01 — Auth`, `02 — Users`, `03 — Patients`, etc.
- **Request:** `TC-USER-001 — Create user with valid payload`

Use `TC-MODULE-NNN — Scenario` for test case names. Keep module names and numbering consistent.

## 2. Collection Structure

\`\`\`text
CareHub API
├── 00 — Health & Setup
├── 01 — Auth
├── 02 — Users
├── 03 — Patients
├── 04 — Coordinators
└── 90 — Authorization & Edge Cases
\`\`\`

Adjust folders to match the actual API. Keep requests with their module unless a cross-module security folder is genuinely useful.

## 3. Environment Variables

Create a Postman environment named **CareHub — Local**:

| Variable | Initial value |
|---|---|
| `baseUrl` | `http://localhost:PORT` |
| `accessToken` | (empty) |
| `userId` | (empty) |

Use `{{baseUrl}}` in URLs, e.g. `{{baseUrl}}/api/users`. Select the correct environment before sending requests. Prefer environment variables over Global variables for environment-specific configuration.

## 4. Request Documentation

For each request, add a concise Description:

\`\`\`markdown
### Purpose
Create a user with valid input.

### Preconditions
- Backend is running.
- Valid access token is available.
- Caller has permission to create users.
- Test email is unique.

### Expected result
- Expected status: 201 (confirm against API contract).
- Response contains the created record and identifier.
- Data is persisted.

### Test scenarios
- Valid input
- Missing/invalid fields
- Duplicate data
- Authentication/authorization (where relevant)

### Cleanup
Remove test data if safe and permitted.
\`\`\`

Document the API's actual contract; do not assume status codes or response structure.

## 5. Demo: Create a User

> Illustrative API only. Adapt endpoint, payload, response shape and expected status to your actual API.

**Request name:** `TC-USER-001 — Create user with valid payload`

**Method and URL:**

\`\`\`http
POST {{baseUrl}}/api/users
\`\`\`

**Authorization:** Bearer Token → `{{accessToken}}`

**Body → raw → JSON:**

\`\`\`json
{
  "name": "Postman Test User",
  "email": "postman-demo@example.com"
}
\`\`\`

### Post-response Script

In the request's **Scripts → Post-response** tab, paste:

\`\`\`javascript
// Verify the API returns the expected creation status
pm.test("Status code should be 201", () => {
    pm.response.to.have.status(201);
});

// Verify response format
pm.test("Response should be JSON", () => {
    pm.response.to.be.json;
});

// Verify response structure and identifier
pm.test("Created user should contain an ID", () => {
    const body = pm.response.json();

    pm.expect(body.data).to.be.an("object");
    pm.expect(body.data).to.have.property("_id");
});

// Save ID for the next request (adjust response path)
const body = pm.response.json();

if (pm.response.code === 201 && body.data?._id) {
    pm.environment.set("userId", body.data._id);
}
\`\`\`

Send the request. View **Test Results** in the response panel. Passing assertions are green; failing assertions are red. A test passes only when the actual result meets the assertion.

## 6. Common Assertions

### Status Code

\`\`\`javascript
pm.test("Status code should be 200", () => {
    pm.response.to.have.status(200);
});
\`\`\`

### JSON Response

\`\`\`javascript
pm.test("Response should be JSON", () => {
    pm.response.to.be.json;
});
\`\`\`

### Response Time

\`\`\`javascript
pm.test("Response time should be under 3 seconds", () => {
    pm.expect(pm.response.responseTime).to.be.below(3000);
});
\`\`\`

Use a threshold agreed by your team or appropriate to the API; 3 seconds is an example, not a universal standard.

### Property / Value

\`\`\`javascript
pm.test("Success should be true", () => {
    const body = pm.response.json();
    pm.expect(body.success).to.eql(true);
});
\`\`\`

### Required Properties

\`\`\`javascript
pm.test("Response should contain required fields", () => {
    const body = pm.response.json();
    pm.expect(body.data).to.have.property("_id");
    pm.expect(body.data).to.have.property("email");
});
\`\`\`

## 7. Demo: Retrieve the Created User

**Request name:** `TC-USER-004 — Retrieve user by ID`

**Method and URL:**

\`\`\`http
GET {{baseUrl}}/api/users/{{userId}}
\`\`\`

**Post-response Script:**

\`\`\`javascript
// Verify retrieval succeeds
pm.test("Status code should be 200", () => {
    pm.response.to.have.status(200);
});

// Verify the returned ID matches the created user
pm.test("Returned ID should match created ID", () => {
    const body = pm.response.json();
    pm.expect(body.data._id).to.eql(pm.environment.get("userId"));
});
\`\`\`

This demonstrates a repeatable create → save ID → retrieve flow. Adjust response paths to your API.

## 8. Test Case Checklist

For each endpoint, consider:

| Category | Example |
|---|---|
| Positive | Valid payload / valid ID |
| Validation | Missing required field / invalid format |
| Authentication | Missing or invalid token |
| Authorization | Insufficient role/permission |
| Edge cases | Nonexistent ID / duplicate / boundary values |
| Integration | Data persisted or dependency behaves correctly |

Test only scenarios relevant to the endpoint and API contract.

## 9. Request Naming Examples

\`\`\`text
TC-AUTH-001 — Access endpoint with valid token
TC-AUTH-002 — Access endpoint without token
TC-USER-001 — Create user with valid payload
TC-USER-002 — Create user with missing email
TC-USER-003 — Create user with duplicate email
TC-USER-004 — Retrieve user by ID
TC-USER-005 — Retrieve user with invalid ID
TC-USER-006 — Update user
TC-USER-007 — Delete user
\`\`\`

## 10. Run a Collection

1. Open the collection or folder and select **Run**.
2. Select the `CareHub — Local` environment.
3. Select requests and configure iterations if needed.
4. Run and review the test results.

Start with a module at a time. Some requests depend on earlier requests or create/update/delete records. Use approved local test data and avoid destructive requests against shared or production environments.

## 11. Report Results

Record results in a compact table:

| Test ID | Scenario | Expected | Actual | Status |
|---|---|---|---|---|
| TC-USER-001 | Create valid user | 201 | 201 | Pass |
| TC-USER-002 | Missing email | 400 | 400 | Pass |
| TC-USER-003 | Duplicate email | 409 | 500 | Fail |

These are example results only. Record actual results; confirm expected behavior against the API contract.

- **Pass:** Actual behavior matches expected.
- **Fail:** Actual behavior does not match expected.
- **Blocked:** Could not execute/evaluate because of a blocker.
- **Not tested:** Not yet executed.

### Bug Report Template

\`\`\`markdown
## BUG-001 — [Short title]

- Test case: TC-USER-003
- Module: Users
- Endpoint: POST /api/users
- Environment: Local
- Severity: [Impact-based]

### Preconditions
[Required setup]

### Steps to reproduce
1. ...
2. ...

### Expected result
...

### Actual result
...

### Evidence
[Response / screenshot / test result]
\`\`\`

### Daily Summary Template

\`\`\`markdown
**Environment:** CareHub Local

- Total: 30
- Passed: 25
- Failed: 3
- Blocked: 2

**Findings:**
- TC-USER-003 — [Issue]
- TC-AUTH-002 — [Issue]

Postman collection: [Link]
\`\`\`

Use real numbers and findings only. Share the collection and concise report with your senior.

## 12. Good Practices

- Assertions should test the API contract, not assumptions.
- Add short comments to explain intent.
- Keep test data separate from production/shared data.
- Avoid hard-coded IDs; use variables.
- Don't expose credentials, tokens or secrets in shared collections.
- Test positive, validation, auth, authorization and relevant edge cases.
- Keep requests safe and repeatable where possible.
- Report reproducible failures, not just screenshots.

---

**Goal:** Anyone on the team should be able to open a request, understand what it tests, execute it, and verify the result without guessing.