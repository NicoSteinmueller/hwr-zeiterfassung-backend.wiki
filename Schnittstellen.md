# Login
## Basic Login
Method: Post

URL: /login/basicLogin

Attributes:
- String email
- String password

Response:
- 202 Accepted (Login Akzeptiert)
- 406 Not Acceptable (Login Verweigert)

# Role
## all Roles
Methode: Get

URL: /role/getAllRoles

Attributes: none

Response:
- Iterable<Role>