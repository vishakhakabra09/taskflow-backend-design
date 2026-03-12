# REST API (Representational State Transfer) is an architectural style used for communication between a client and a server using HTTP requests.

## -------

GET → data fetch

POST → data create

PUT → data update

DELETE → data delete 


Base URL: /api/v1
Data format : JSON
Authentication : JWT Bearer Token
Header example : Authorization: Bearer <JWT_TOKEN>

## Resources
User -> Task -> Comment

## -- Relationships
User → many Tasks
Task → many Comments
 
### Task APIs

1. Create Task Endpoint
 POST /api/v1/tasks
# 204 No Content

2. Get All Tasks
 GET /api/v1/tasks

3. Get Single Task
GET /api/v1/tasks/ {task_id}

4. Update Task (Full Update)
PUT /api/v1/tasks/1

5. Partial Update
PATCH /api/v1/tasks/1

6. Delete Task
DELETE /api/v1/tasks/1
Response
# 204 No Content

