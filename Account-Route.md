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
- **400:** Missing fields / Email already exists

---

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
- **200 OK:** { "token": "account object" }
- **400:** Invalid credentials

---

### GET `/api/account/verify`

**Description:**  
Verify account authentication status.

**Request:**
- **Method:** GET
- **URL:** `/api/account/verify`
- **Auth:** Required

**Response:**
- **200 OK:** { account object }
- **400:** Invalid body provided / Invalid token provided
