# GraphQL Design - TaskFlow

In addition to REST, I designed GraphQL APIs for the same system.

Endpoint: POST /graphql

GraphQL allows client to request only required data instead of full object.

Reason I used GraphQL:

GraphQL is useful when frontend needs nested data like:

Project → Tasks → Comments in single request.