2026-12-25

Tags: [[3 - Tags/schema|schema]] [[3 - Tags/data streaming|data streaming]]

# Data Serialization Formats

## Core Idea

Serialization converts an in-memory object into bytes that can be stored or transmitted. Deserialization reconstructs the object from those bytes.

JSON, MessagePack and Avro solve the same problem using different trade-offs:

- **JSON:** Send the data and its structure as text.
- **MessagePack:** Send the data and its structure as compact binary instructions.
- **Avro:** Describe the structure using a schema, then encode the data according to that schema.

The important distinction is not just text versus binary, but **self-describing encoding versus schema-based encoding**.

## JSON and Integer Precision

JSON numbers are represented as decimal text on the wire. A decoder chooses a native numeric type, which can cause precision loss.

JavaScript's IEEE 754 double-precision `Number` has 53 bits of significand precision. Its largest safe integer is `2^53 - 1` (9,007,199,254,740,991). Above that range, some integers remain exactly representable, but not every consecutive integer.

```javascript
JSON.parse('{"id":9007199254740993}').id
// 9007199254740992

BigInt("9007199254740993")
// 9007199254740993n
```

- A Python producer can serialize a large integer exactly, but a JavaScript consumer can silently lose precision.
- Serialize 64-bit identifiers as decimal strings at JSON API boundaries where consumers use JavaScript Number.
- Converting an already rounded Number to BigInt cannot recover the lost bits.
- Binary encoding does not automatically solve this: the decoder must also preserve the integer type and precision.

## MessagePack: Self-Describing Binary Encoding

Given a compact JSON record:

```json
{"name":"Martin","age":25}
```

JSON needs quotes, punctuation, field names and decimal digits (26 UTF-8 bytes here).

MessagePack encodes the same record as:

```text
82 A4 6E 61 6D 65 A6 4D 61 72 74 69 6E A3 61 67 65 19
```

| Bytes (hex) | Meaning |
| --- | --- |
| 82 | Map with two key-value pairs |
| A4 | String of four bytes |
| 6E 61 6D 65 | name |
| A6 | String of six bytes |
| 4D 61 72 74 69 6E | Martin |
| A3 | String of three bytes |
| 61 67 65 | age |
| 19 | Positive integer 25 |

A prefix can encode both type and length, or an integer's value directly. Unlike JSON, the decoder does not need to search for closing quotation marks or separators. It can read the indicated byte count and recursively decode the indicated number of map or array elements.

MessagePack needs **18 bytes** in this example. It still repeats the keys and encodes the types for every record, so a decoder can interpret the record without a separate schema.

## Avro: Schema-Based Binary Encoding

Define the structure before encoding records:

```json
{
  "type": "record",
  "name": "User",
  "fields": [
    {"name": "name", "type": "string"},
    {"name": "age", "type": "int"}
  ]
}
```

The Avro binary record is:

```text
0C 4D 61 72 74 69 6E 32
```

- `0C`: encoded string length of 6.
- Next six bytes: UTF-8 representation of Martin.
- `32`: encoded integer 25.

Avro encodes signed integers using ZigZag encoding followed by a variable-length representation. Small positive and negative numbers therefore use few bytes. Here, 6 maps to 12 (0x0C), and 25 maps to 50 (0x32).

The record is only **8 bytes**, because the writer's schema specifies field names, types and their encoding order. Avro does not need to transmit those names or type tags in each record.

The decoder must have access to the **writer's schema** to interpret the bytes correctly. The schema might be included in a container-file header or identified via an external registry.

## Protocol Buffers: Schema-Based, Tagged Binary Encoding

Unlike Avro, Protobuf stores a field number plus wire type for each encoded field. Field names are not stored; the reader uses the message schema to interpret field numbers and declared types. This allows unknown fields to be skipped based on the wire type.

```protobuf
message User {
    string name = 1;
    int32 age = 2;
}
```

For the same Martin/25 example, the bare binary payload is:

```text
0A 06 4D 61 72 74 69 6E 10 19
```

- 0A: field 1, length-delimited; 06: six-byte string length.
- Next six bytes: Martin.
- 10: field 2, varint; 19: integer 25.
- Total: 10 bytes for this record, excluding framing or schema overhead.

A tag is encoded as `(field_number << 3) | wire_type`. Protobuf field numbers are stable identifiers; do not renumber or reuse retired ones. Reserve removed numbers and names as appropriate. Unlike Avro's writer/reader resolution, compatible Protobuf message evolution primarily depends on keeping field numbers and wire/semantic compatibility stable.

### ZigZag and Varint

ZigZag maps signed integers near zero to small unsigned values: 0 -> 0, -1 -> 1, 1 -> 2, -2 -> 3, 2 -> 4.

```python
def zigzag_encode(n):
    return 2 * n if n >= 0 else -2 * n - 1

def zigzag_decode(z):
    return z // 2 if z % 2 == 0 else -(z // 2) - 1
```

Varint writes seven payload bits per byte, using the high bit to indicate continuation. ZigZag is a reversible mapping, not compression by itself; it makes signed values efficient for Varint.

Avro int/long use ZigZag + variable-length encoding. Protobuf uses ZigZag specifically for sint32/sint64; ordinary int32/int64 use varint without ZigZag and negative values require ten payload bytes. Protobuf is independent of gRPC, though it is gRPC's typical serialization format and IDL. See [[REST, RPC and gRPC]].

## Comparison

| Property | JSON | MessagePack | Avro binary | Protobuf |
| --- | --- | --- | --- | --- |
| Encoding | Text | Binary | Binary | Binary |
| Schema required for decoding | No | No | Yes | Yes for typed/named fields |
| Field names in every record | Yes | Yes | No | No (field numbers instead) |
| Generic decoder can identify types without schema | Yes | Yes | No | Wire types only |
| Schema evolution | Application-managed | Application-managed | Writer/reader schema resolution | Stable field numbers/types |
| Example raw record size | 26 B | 18 B | 8 B | 10 B |
| Main use cases | HTTP APIs, interoperability | RPC, compact payloads, caching | Event streaming, data pipelines, durable data contracts | RPC, events, compact typed messages |

These are raw record sizes for this specific ASCII example, excluding schema distribution, framing and compression. Actual savings vary with the data; compression can also reduce repeated field names.

## Schema Evolution

In distributed systems, producers and consumers cannot always upgrade simultaneously.

- **Writer's schema:** the schema used when encoding the record.
- **Reader's schema:** the schema the consuming application expects.
- Avro resolves differences between these schemas, matching fields by name and applying supported type promotions.
- If a reader expects a field that does not exist in the writer's schema, the reader can supply its schema-defined default. Without an applicable default, resolution fails.
- Extra writer fields may be ignored by readers that do not need them.

Example: V1 contains name and age. V2 adds an email string with default `""`. A V2 reader can decode a V1 record and fill in the missing email; a V1 reader can ignore the extra email in a V2 record.

- Backward compatibility: a new reader can read old data.
- Forward compatibility: an old reader can read new data.
- Full compatibility: both directions.

Not every schema change is compatible. Test changes before deployment.

## Practical Use: Kafka Events

A common integration pattern is:

```text
Producer -> serialize with registered schema -> Kafka message
                                                     |
Consumer <- decode using writer schema <--------------+
```

Registry-aware serializers associate encoded messages with a schema identifier. Consumers retrieve the matching schema and decode the message. This helps independently deployed services evolve their contracts and replay old events.

See [[Kafka Confluent Schema Registry]] and [[Kafka Producers and Consumers]].

## Trade-offs and Decision Rule

- Choose JSON when interoperability, debugging and simplicity matter most.
- Choose MessagePack when payload size matters but the structure is dynamic or schema distribution is undesirable.
- Choose Avro when records share a stable data contract, schema evolution matters, and producers and consumers can coordinate schema availability.
- Do not assume binary serialization is always faster or smaller after compression; benchmark on representative workloads.

## Related Concepts

- [[Interface Definition Languages]]
- [[REST, RPC and gRPC]]
- [[Kafka Confluent Schema Registry]]
- [[Kafka Topics and Messages]]
- [[Kafka Producers and Consumers]]

# References

- Designing Data-Intensive Applications, Chapter 5, Example 5-2 (user-provided excerpt and discussion, 2026-12-25).
- MessagePack format specification: https://github.com/msgpack/msgpack/blob/master/spec.md
- Apache Avro specification: https://avro.apache.org/docs/current/specification/
- Protobuf wire encoding: https://protobuf.dev/programming-guides/encoding/
