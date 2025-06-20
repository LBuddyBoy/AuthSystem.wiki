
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
