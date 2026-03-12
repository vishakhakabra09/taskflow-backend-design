# TaskFlow Backend Design

This repository contains:
- REST API Design
- GraphQL Specification
- gRPC Definition
- PostgreSQL Schema
- JWT Strategy
- Docker PostgreSQL Setup
- Postman Collection
- OpenAPI Specification

To run DB:
docker build -t taskflow-db docker/
docker run -p 5432:5432 taskflow-db
