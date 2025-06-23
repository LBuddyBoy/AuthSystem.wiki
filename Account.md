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

**Response:**
- **200 OK:**  
```json
"account": {account object...}
```
- **400:** Invalid body provided or Email already exists

### POST `/api/account/login`

**Description:**  
Authenticate and log in an account.

**Request:**
- **Method:** POST
- **URL:** `/api/account/login`
- **Body (JSON):**
- `email` (required): Account email
- `password` (required): Account password

### Example Request Body

```json
{
"email": "example@gmail.com",
"password": "password123"
}
```

**Response:**
- **200 OK:**  
```json
{
"token": "jwt",
"account": {account object...},
}
```
- **400:** Invalid credentials

### GET `/api/account/verify`

**Description:**  
Verify account authentication status.

**Request:**
- **Method:** POST
- **URL:** `/api/account/verify`
- **Auth:** Required

### Example Request Body

```json
{
"jwt": "token",
}
```

**Response:**
- **200 OK:**
```json
{
"account": {account object...},
}
```
- **400:** Auth required
