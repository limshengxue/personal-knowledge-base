2026-12-25

Tags: [[3 - Tags/schema|schema]] [[3 - Tags/software architecture|software architecture]]

# Interface Definition Languages

## Core Idea

An Interface Definition Language (IDL) describes a contract independently of the programming language implementing it. It can describe data types, method signatures, request/response structures, and sometimes errors or other interface details.

Two services in Python and Java can share a contract without separately inventing incompatible representations. Compilers or generators can create language-specific data classes, serializers, client stubs, server interfaces, documentation, or tests where the ecosystem supports them.

```text
Shared contract -> compiler / generator
                 -> Python types and client
                 -> Java types and server
                 -> TypeScript client
```

An IDL is a blueprint, not the actual bytes on the wire or the network transport. Some ecosystems use the same schema language for both data encoding and service interfaces.

## Common IDLs and Interface Description Specifications

| Definition | Ecosystem | Describes |
| --- | --- | --- |
| OpenAPI (YAML/JSON) | HTTP APIs, commonly REST | Paths, HTTP methods, parameters, request/response schemas and errors |
| Protobuf (.proto) | gRPC, standalone messages | Numbered data fields and RPC methods |
| Thrift IDL (.thrift) | Apache Thrift | Data types, service methods, exceptions |
| Avro IDL (.avdl) / JSON schema (.avsc) | Apache Avro | Records and types; Avro IDL also supports protocols |
| GraphQL SDL | GraphQL | Types, queries, mutations, subscriptions |
| AsyncAPI | Event-driven APIs | Channels, messages, operations and protocol bindings |
| WSDL | SOAP and web services | Operations, messages and bindings |
| OMG IDL | CORBA / DDS | Distributed interfaces or data types |

OpenAPI and AsyncAPI are more precisely interface-description specifications rather than traditional RPC IDLs, but they serve the same broad contract-definition purpose. OpenAPI describes HTTP APIs whether or not they strictly follow REST constraints; REST itself does not require OpenAPI. JSON Schema describes data, not a complete service interface by itself.

## Examples

OpenAPI operation fragment:

```yaml
paths:
  /users/{id}:
    get:
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        "200":
          description: User found
```

Protobuf service and message definition:

```protobuf
syntax = "proto3";

message UserRequest {
    int64 id = 1;
}
message User {
    string name = 1;
    int32 age = 2;
}
service UserService {
    rpc GetUser (UserRequest) returns (User);
}
```

Thrift:

```thrift
struct User {
    1: string name
    2: i32 age
}
service UserService {
    User getUser(1: i64 id)
}
```

GraphQL SDL:

```graphql
type User {
    id: ID!
    name: String!
}
type Query {
    user(id: ID!): User
}
```

Avro IDL record fragment:

```text
record User {
    string name;
    int age;
}
```

## Practical Use

- Contract-first development: define the interface first, then generate client/server artifacts and implement behavior.
- Code-first development: framework code (e.g. FastAPI routes and Pydantic models) generates an OpenAPI description.
- Generated types do not automatically guarantee behavioral compatibility, authorization, or correctness.
- Manage interface evolution explicitly, including wire compatibility, business semantics and versioning; see [[Data Serialization Formats]].

## Related Concepts

- [[REST, RPC and gRPC]]
- [[Data Serialization Formats]]
- [[GraphQL]]
- [[Kafka Confluent Schema Registry]]

# References

- OpenAPI specification: https://spec.openapis.org/oas/latest.html
- gRPC introduction: https://grpc.io/docs/what-is-grpc/introduction/
- ChatGPT technical discussion, 2026-12-25.
