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
```json
{
"roles": [role objects...],
}
```

### POST `/api/role/`

**Description:**  
Create a new role.

**Request:**
- **Method:** POST
- **URL:** `/api/role/`
- **Auth:** Admin required
- **Body (JSON):**
- `role` (required): Role name

### Example Request Body

```json
{
"name": "Example",
"weight": 500,
"is_default": false,
"is_staff": false,
"icon": "Example",
}
```

**Response:**
- **201 OK:**  
```json
{
"role": {role object...},
}
```
- **400:** Missing role field or Role already exists

### PUT `/api/role/`

**Description:**  
Update an existing role.

**Request:**
- **Method:** PUT
- **URL:** `/api/role/`
- **Auth:** Admin required
- **Body (JSON):**
- `id` (required): Role ID

### Request Body Example

```json
{
"id": 1,
[field: value]
}
```

**Response:**
- **200 OK:**  
```json
{ updated role object... }
```
- **400:** Missing fields or Role not found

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
- **204 OK:**  
```json
{ role deleted object... }
```
- **400:** Role not found or Missing ID