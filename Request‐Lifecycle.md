# Request Lifecycle

This page explains how a request is processed in the system.

1. Client sends a request to the API.
2. Controller receives the request.
3. Controller calls the corresponding Service.
4. Service executes business logic.
5. Repository handles data access to the database.
6. Response is sent back to the client.
