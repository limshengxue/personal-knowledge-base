2026-12-25

Tags: [[3 - Tags/software architecture|software architecture]] [[3 - Tags/networking|networking]] [[3 - Tags/schema|schema]]

# REST, RPC and gRPC

## Core Idea

REST and RPC are alternative ways to model interactions with a remote service. REST is a resource-oriented architectural style; RPC models interaction as invoking a remote operation. gRPC is a particular RPC framework, not the exact opposite of REST.

| Intent | Typical REST API | RPC |
| --- | --- | --- |
| Read user | GET /users/123 | GetUser(123) |
| Create user | POST /users | CreateUser(data) |
| Delete user | DELETE /users/123 | DeleteUser(123) |
| Cancel order | POST /orders/123/cancel (one possible design) | CancelOrder(123) |

REST is more than mapping CRUD to HTTP verbs: its constraints include a uniform interface, stateless requests, cacheability, client/server separation and a layered system. Real-world APIs often follow only some of these constraints. RPC does not imply a particular wire protocol.

## Separate the Layers

| Layer | What question does it answer? | Common REST stack | Common gRPC stack |
| --- | --- | --- | --- |
| Communication style | How do applications interact? | REST | RPC |
| Interface description | What contract do they share? | OpenAPI | .proto |
| Framework | What implements the communication? | FastAPI, Spring MVC, etc. | gRPC |
| Serialization | How do objects become bytes? | JSON | Protobuf |
| Application/network protocol | How are messages framed and conveyed? | HTTP/1.1, HTTP/2, HTTP/3 | Normally HTTP/2 |
| Underlying transport | How do network streams/packets move? | TCP for HTTP/1.1 and HTTP/2; QUIC over UDP for HTTP/3 | Normally TCP |

These are typical combinations, not mandatory dependencies. HTTP is an application-layer protocol; calling it the transport for RPC refers to its role in that higher-level stack, not its OSI layer. REST can use binary bodies, and ordinary HTTP APIs do not require OpenAPI. Protobuf can be used without gRPC; gRPC can support alternative serialization codecs.

## How gRPC Works

Define message fields and service methods in a .proto file. The Protobuf compiler and gRPC plugins generate message classes and client/server bindings.

```protobuf
syntax = "proto3";

service UserService {
    rpc GetUser (UserRequest) returns (UserResponse);
}

message UserRequest {
    int64 id = 1;
}

message UserResponse {
    string name = 1;
    int32 age = 2;
}
```

Conceptually:

```text
Python client stub -> Protobuf message -> gRPC framing over HTTP/2
                   -> server handler (possibly another language)
                   -> serialized response -> client
```

For id=1337, the bare Protobuf UserRequest body is `08 B9 0A` (3 bytes). gRPC adds its own message framing and HTTP/2 headers/frames; the whole request is not only three bytes.

The RPC syntax resembles a local function call, but network failure, latency, deadlines, cancellation and retries still exist. A timeout can leave the outcome ambiguous; use [[Idempotency]] for retried effects.

## Streaming and Trade-offs

- gRPC supports unary, server-streaming, client-streaming and bidirectional-streaming calls.
- Generated contracts are useful in polyglot internal microservices and highly structured service APIs.
- Typical REST/JSON APIs are easy to inspect, integrate with browsers, and consume using generic HTTP clients.
- REST can also stream responses or use other complementary protocols; gRPC's streaming support is part of its ordinary RPC model.
- Browsers commonly need gRPC-Web or a gateway rather than using native gRPC directly.
- Binary payloads and HTTP/2 can be efficient but do not guarantee better end-to-end latency. Benchmark real workloads, including serialization, compression, network hops and server processing.
- A gateway can expose REST/JSON externally while using gRPC internally.

## Practical Mental Model

A FastAPI application often defines Python data types with Pydantic, exposes HTTP routes and generates an OpenAPI contract. A gRPC service often starts from a .proto contract, generates types/stubs and serializes with Protobuf.

See [[Interface Definition Languages]] for the difference between OpenAPI, Protobuf, Thrift, Avro IDL, GraphQL SDL and AsyncAPI, and [[Data Serialization Formats]] for wire encoding.

## Related Concepts

- [[Interface Definition Languages]]
- [[Data Serialization Formats]]
- [[GraphQL]]
- [[Idempotency]]
- [[FastAPI Typing]]
- [[Reliability and Fault Tolerance]]

# References

- https://grpc.io/docs/what-is-grpc/introduction/
- https://grpc.io/docs/what-is-grpc/core-concepts/
- https://grpc.io/
- https://spec.openapis.org/oas/latest.html
- ChatGPT technical discussion, 2026-12-25.
