# JWT Design - TaskFlow

User login 
↓
Server token generate 
↓
Client request with token

## ----------------------------------

Access Token: 1 hour 
Token Expiry: After one hour, the user must log in again to obtain a new token.

Refresh Token: 7 days

Algorithm: HS256
The token is signed using a secret key stored on the server.

Using JWT in API Requests
After login, the token must be included in the Authorization header when calling protected APIs.

Example:
Authorization: Bearer <token>
Example: API request:
GET /api/v1/tasks
Authorization: Bearer <token>

