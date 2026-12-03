
# Documentation

Namespaces: [main](#main)

---

# main

## Functions for 'main'

```js
// Reads one YAML document and returns it as a `json.Value`, so everything that works with JSON works with it.
+ fn decode(text: String) Value !Error
// Reads every document in a YAML text, the ones that `---` starts.
+ fn decode_all(text: String) Array[Value] !Error
// Reads every document directly from a borrowed byte slice without copying the input.
+ fn decode_all_bytes(data: local &[u8], options: DecodeOptions (DecodeOptions{})) Array[Value] !Error
// Reads every document from a borrowed byte slice into an `Array[T]`.
+ fn decode_all_bytes_to[T](data: local &[u8], options: DecodeOptions (DecodeOptions{})) Array[T] !Error
// Reads every document in a multi-document YAML text into an `Array[T]`.
+ fn decode_all_to[T](text: String) Array[T] !Error
// Reads every document in a multi-document YAML text into an `Array[T]` using custom `DecodeOptions`.
+ fn decode_all_to_with[T](text: String, options: DecodeOptions) Array[T] !Error
// Reads every document in a YAML text using custom `DecodeOptions`.
+ fn decode_all_with(text: String, options: DecodeOptions) Array[Value] !Error
// Reads one YAML document directly from a borrowed byte slice without copying the input.
+ fn decode_bytes(data: local &[u8], options: DecodeOptions (DecodeOptions{})) Value !Error
// Reads one YAML document directly from a borrowed byte slice into `T`.
+ fn decode_bytes_to[T](data: local &[u8], options: DecodeOptions (DecodeOptions{})) T !Error
// Reads one YAML document into a class or struct of your own.
+ fn decode_to[T](text: String) T !Error
// Reads one YAML document into `T` using custom `DecodeOptions` (such as `deny_unknown_fields`).
+ fn decode_to_with[T](text: String, options: DecodeOptions) T !Error
// Reads one YAML document using custom `DecodeOptions`.
+ fn decode_with(text: String, options: DecodeOptions) Value !Error
// Writes a `json.Value` as a YAML document in block style.
+ fn encode(value: Value) String
// Writes several YAML documents, with `---` between them.
+ fn encode_all(documents: Array[Value]) String
// Writes several YAML documents directly into `out`, returning the number of bytes written.
+ fn encode_all_into(documents: Array[Value], out: ByteBuffer, options: EncodeOptions (EncodeOptions{})) uint !Error
// Writes an array of typed values as a multi-document YAML stream separated by `---`.
+ fn encode_all_of[T](items: Array[T]) String
// Writes an array of typed values as a multi-document YAML stream directly into `out`, returning the number of bytes written.
+ fn encode_all_of_into[T](items: Array[T], out: ByteBuffer, options: EncodeOptions (EncodeOptions{})) uint !Error
// Writes an array of typed values as a multi-document YAML stream to an `io.Writer`, returning total bytes written.
+ fn encode_all_of_to_writer[T](items: Array[T], out: Writer, options: EncodeOptions (EncodeOptions{})) uint !io:IoError
// Writes an array of typed values as a multi-document YAML stream using custom `EncodeOptions`.
+ fn encode_all_of_with[T](items: Array[T], options: EncodeOptions) String !Error
// Writes several YAML documents to an `io.Writer`, returning total bytes written.
+ fn encode_all_to_writer(documents: Array[Value], out: Writer, options: EncodeOptions (EncodeOptions{})) uint !io:IoError
// Writes several YAML documents using custom `EncodeOptions`.
+ fn encode_all_with(documents: Array[Value], options: EncodeOptions) String !Error
// Writes a `json.Value` into a fixed caller-provided byte slice `out`, returning the bytes written.
+ fn encode_in(value: Value, out: local mut &[u8], options: EncodeOptions (EncodeOptions{})) uint !Error
// Writes a `json.Value` directly into `out`, returning the number of bytes written.
+ fn encode_into(value: Value, out: ByteBuffer, options: EncodeOptions (EncodeOptions{})) uint !Error
// Writes a class or struct of your own directly as YAML, without allocating an intermediate `json.Value` tree. A `time.DateTime` field is written as an ISO 8601 date and time in UTC.
+ fn encode_of(value: $T) String
// Writes a typed value into a fixed caller-provided byte slice `out`, returning the bytes written.
+ fn encode_of_in(value: $T, out: local mut &[u8], options: EncodeOptions (EncodeOptions{})) uint !Error
// Writes a typed value directly into `out` without allocating an intermediate `json.Value` tree, returning the number of bytes written.
+ fn encode_of_into(value: $T, out: ByteBuffer, options: EncodeOptions (EncodeOptions{})) uint !Error
// Writes a typed value directly to an `io.Writer`, returning the number of bytes written.
+ fn encode_of_to_writer(value: $T, out: Writer, options: EncodeOptions (EncodeOptions{})) uint !io:IoError
// Writes a typed value directly as YAML using custom `EncodeOptions`.
+ fn encode_of_with(value: $T, options: EncodeOptions) String !Error
// Writes a `json.Value` to any `io.Writer` and returns the number of bytes written.
+ fn encode_to_writer(value: Value, out: Writer, options: EncodeOptions (EncodeOptions{})) uint !io:IoError
// Writes a `json.Value` as YAML using custom `EncodeOptions`.
+ fn encode_with(value: Value, options: EncodeOptions) String !Error
// Converts an already-decoded `json.Value` into a typed class, struct, container, or primitive `T`.
+ fn from_value[T](value: Value) T !Error
// Converts a `json.Value` into `T` using `DecodeOptions` (such as `deny_unknown_fields`).
+ fn from_value_with[T](value: Value, options: DecodeOptions) T !Error
// Converts a typed value (class, struct, container, primitive, or `time.DateTime`) into a `json.Value`, honoring `yaml` field tags (`yaml: "name"`, `yaml: "-"`, `omitempty`).
+ fn to_value(value: $T) Value
```

## Classes for 'main'

```js
// Limits and behavior flags for YAML decoding.
+ struct DecodeOptions {
    // When `true`, duplicate keys in a mapping overwrite earlier entries instead of throwing `.duplicate` (default `false`).
    + allow_duplicate_keys: bool
    // When `true`, typed decoding (`decode_to_with`, `decode_bytes_to`, `from_value_with`, `Reader.next_to`) throws `.type` on keys not declared on the target class or struct (default `false`).
    + deny_unknown_fields: bool
    // Maximum nodes introduced by alias expansion per document (default `100_000`; `0` = unlimited).
    + max_alias_expansions: uint
    // Maximum nesting depth of mappings and sequences (default `256`, clamped to `512`).
    + max_depth: uint
    // Maximum input length in bytes (default `64 * 1024 * 1024` = 64 MiB; `0` = unlimited).
    + max_input_bytes: uint
    // Maximum total YAML nodes produced per document, including expanded aliases (default `10_000_000`; `0` = unlimited).
    + max_nodes: uint
    // When `true`, `<<` merge keys merge referenced mappings into the enclosing mapping (default `true`). When `false`, `<<` is read as a regular key.
    + resolve_merge_keys: bool
}
```

```js
// One YAML document yielded by `Reader.next`.
+ struct Document {
    // Zero-based index of this document in the stream.
    + index: uint
    // The decoded document value.
    + value: Value
}
```

```js
// Formatting and safety options for YAML encoding.
+ struct EncodeOptions {
    // When `true`, every document (including the first) starts with `---\n` (default `false`).
    + explicit_start: bool
    // Spaces per indentation level (default `2`, clamped to `1..9`; `0` uses `2`).
    + indent: uint
    // Maximum container nesting depth (default `256`, clamped to `512`).
    + max_depth: uint
    // When `true`, mapping keys and class/struct fields are emitted in ascending byte order (default `false`).
    + sort_keys: bool
}
```

```js
// Thrown when text is not YAML, or does not fit what it is read into.
+ union Error {
    syntax(String, uint, uint)
    duplicate(String, uint, uint)
    type(String, uint, uint)
    limit(String, uint, uint)

    + get column: uint
    + get line: uint
    + get message: String
    + fn to_string() String
}
```

```js
// Pull-based streaming reader over a multi-document YAML stream.
+ class Reader {
    // Whether the stream has reached the end of input.
    + get done: bool
    // Creates a streaming reader over an owned byte slice (`ByteBuffer`, `String`, or `[u8]`) without copying it.
    + static fn from_bytes(data: &[u8], options: DecodeOptions (DecodeOptions{})) Reader
    // Creates a streaming reader over `text` without copying it.
    + static fn new(text: String, options: DecodeOptions (DecodeOptions{})) Reader
    // Reads and returns the next document, or `null` at the end of the stream.
    + fn next() ?Document !Error
    // Reads the next document and decodes it directly into `T`, or returns `null` at the end of the stream.
    + fn next_to[T]() ?T !Error
    // Rewinds the reader to the start of the stream, reusing its internal buffers.
    + fn reset() void
}
```

```js
// Streaming writer for emitting one or more YAML documents to an `io.Writer` (including a `ByteBuffer`, file, or buffered writer).
+ class Writer {
    // Number of documents written since creation or the last `reset()`.
    + get documents: uint
    // Creates a streaming YAML writer targeting `out`.
    + static fn new(out: Writer, options: EncodeOptions (EncodeOptions{})) Writer
    // Resets the document counter so the next write starts a new stream.
    + fn reset() void
    // Writes one `json.Value` document, emitting `---` between documents (or before the first when `options.explicit_start` is true), and returns the bytes written.
    + fn write(value: Value) uint !io:IoError
    // Writes one typed value `T` directly as a YAML document without building an intermediate `json.Value` tree, and returns the bytes written.
    + fn write_of(value: $T) uint !io:IoError
}
```
