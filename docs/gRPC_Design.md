# gRPC Design -

gRPC is faster than REST and useful for microservices.

gRPC uses Protocol Buffers.

syntax = "proto3";

Client
   │
   ▼
Request Object
   │
   ▼
Protobuf Serialization
   │
   ▼
Binary Data over Network
   │
   ▼
Server Deserialize
   │
   ▼
Response

## --- Protobuf advantages: 

fast communication

small message size

strongly typed schema

## ---- What are Protocol Buffers?

Protocol Buffers are a language-neutral, platform-neutral serialization mechanism developed by Google used to efficiently encode structured data for communication between services, commonly used with gRPC.

