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

# Human
## Projects
Methode: Get

URL: /human/getAllProjects

Attributes:
- String email
- String password

Response:
- Iterable<Project>

## Name
Methode: Get

URL: /human/name

Attributes:
- String email
- String password

Response:
- Map<String, String>

# Book
## book Time
Methode: Get

URL: /book/time

Attributes:
- String email
- String password
- boolean isStart
- boolean pause
- String note
- int projectId

Response:
- Http Status


## get if Time Status to book is Start
Methode: Get

URL: /book/isTimeStatusToBookStart

Attributes:
- String email
- String password
- boolean pause

Response:
- true = Start ist zu buchen
- false = Ende ist zu buchen