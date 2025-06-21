## Account API

> Endpoints for account management.

### POST `/api/account/register`

**Description:**  
Register a new account.

**Request:**
- **Method:** POST
- **URL:** `/api/account/register`
- **Body (JSON):**
  - `email` (required): Account email
  - `password` (required): Account password
  - `role` (optional): Role assignment

**Response:**
- **200 OK:**  
{ ...created account object... }


- **400:**  
- Missing fields  
- Email already exists


### POST `/api/account/login`

**Description:**  
Authenticate and log in an account.

**Request:**
- **Method:** POST
- **URL:** `/api/account/login`
- **Body (JSON):**
- `email` (required): Account email
- `password` (required): Account password

**Response:**
- **200 OK:**  
{ "token": "..." }


- **400:**  
- Invalid credentials


### GET `/api/account/verify`

**Description:**  
Verify account authentication status.

**Request:**
- **Method:** GET
- **URL:** `/api/account/verify`
- **Auth:** Required

**Response:**
- **200 OK:**  
{ ...account object... }


- **400:**  
- Auth required


# Auth API

> All routes require authentication.

---

## GET `/api/auth/`

**Description:**  
Check authentication; returns “Access Granted” if authenticated.

**Request:**
- **Method:** GET
- **URL:** `/api/auth/`
- **Auth:** Required

**Response:**
- **200 OK:**  
- **400:** Authentication or server error

---

## PUT `/api/auth/account`

**Description:**  
Update account fields by account ID.

**Request:**
- **Method:** PUT
- **URL:** `/api/auth/account`
- **Body (JSON):**
- `id` (required): Account’s ID
- Other fields to update (as key-value pairs)

**Response:**
- **200 OK:**  
- **400:**  
- Body is missing  
- `id` is missing  
- No fields to update  
- Update fails

---

### Example Request Body

```json
{
"id": 42,
"email": "new@email.com",
"role": "admin"
}
```

## Role API

> Endpoints for role management (admin access required).

### GET `/api/role/`

**Description:**  
Get all roles.

**Request:**
- **Method:** GET
- **URL:** `/api/role/`
- **Auth:** Admin required

**Response:**
- **200 OK:**  
[ { ...role objects... } ]




### POST `/api/role/`

**Description:**  
Create a new role.

**Request:**
- **Method:** POST
- **URL:** `/api/role/`
- **Auth:** Admin required
- **Body (JSON):**
- `role` (required): Role name

**Response:**
- **200 OK:**  
{ ...new role object... }


- **400:**  
- Missing role field  
- Role already exists


### PUT `/api/role/`

**Description:**  
Update an existing role.

**Request:**
- **Method:** PUT
- **URL:** `/api/role/`
- **Auth:** Admin required
- **Body (JSON):**
- `id` (required): Role ID
- `role` (required): New role name

**Response:**
- **200 OK:**  
{ ...updated role object... }


- **400:**  
- Missing fields  
- Role not found


### DELETE `/api/role/`

**Description:**  
Delete a role.

**Request:**
- **Method:** DELETE
- **URL:** `/api/role/`
- **Auth:** Admin required
- **Body (JSON):**
- `id` (required): Role ID

**Response:**
- **200 OK:**  
{ "message": "Role deleted." }
- **400:**  
- Role not found  
- Missing ID
