# valk-yaml

YAML for [Valk](https://valk-lang.dev): reading and writing YAML 1.2, straight into and out of
your own classes. Purely written in Valk, with no os-package dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-yaml
```

## Example

```rust
use yaml
use valk.fs

class Server {
    host: String ("127.0.0.1")
    port: uint (8080)
}

class Settings {
    name: String
    debug: bool (false)
    tags: Array[String] (.{})
    server: Server
}

fn main() {
    let text = fs.read("config.yaml") ! panic("Cannot read config.yaml")
    let settings = yaml.decode_to[Settings](text) ! panic(E.message)
    println(settings.server.port)

    fs.write("config.yaml", yaml.encode_of(settings)) ! panic("Cannot write config.yaml")
}
```

Every field of the class must be in the document, unless it is nullable or has a default. The
error names the key: `'server.host' is missing`, `'server.port' should be an integer that fits
the field`, or `Document should be a mapping`. A `time.DateTime` field takes a YAML timestamp
(`2001-12-14t21:59:43.10-05:00`, `2002-12-14`, `2024-03-10T10:30:00+0530`), converted to UTC.
Typed decoding and encoding support `Array`, `HashMap` (`String` and integer keys), `FlatMap`
(`String` and integer keys), `HashSet`, `Deque`, integer and `String`-backed `enum`s, nullables,
and `json.Value`.

### Field tags

Field metadata tags customize how fields are encoded and decoded:

```rust
class Server {
    host: String ("127.0.0.1") `yaml: "bind-host"`
    port: uint (8080)
    tls_cert: ?String (null) `yaml: "tls-cert", omitempty`
    cached_addr: String ("") `yaml: "-"`
}
```

- `` `yaml: "name"` `` or `$tag(yaml: "name")`: maps the field to a different YAML key.
- `` `yaml: "-"` `` or `$tag(yaml: "-")`: skips the field on encode and fills its default value on decode.
- `$tag(omitempty)` (or `` `yaml: "name", omitempty` ``): omits zero, empty, or null values on encode, and allows missing or `null` values on decode when the field has a default value.

### Custom type hooks

Define `+ fn to_yaml() json.Value` and `+ static fn from_yaml(value: json.Value) SELF !yaml.Error`
on your own class or struct to customize YAML serialization and deserialization (types with
`to_json_string` / `from_json_value` are also supported automatically):

```rust
class KeyPair {
    key: String
    value: int

    + fn to_yaml() json.Value {
        return json.new_string(this.key + "=" + this.value)
    }

    + static fn from_yaml(value: json.Value) KeyPair !yaml.Error {
        if !value.is_string : throw .type("Expected key=value", 0, 0)
        // ...
    }
}
```

## Dynamic documents and multi-document streams

`decode` returns a `json.Value`, the document type of the standard library's `json` package, so
everything that works with JSON works here:

```rust
let document = yaml.decode(text) ! panic("%{E.message}")
println(document["server"]["port"].int)
println(document["tags"][0].string)
each document["servers"].array as server : println(server["name"].string)
```

- `yaml.encode(document)` writes a `json.Value` back out.
- `decode_all` / `encode_all` read and write multi-document streams separated by `---`.
- `decode_all_to[T]` / `encode_all_of[T]` read and write multi-document typed streams (such as Kubernetes manifests).
- `from_value[T](value)` / `from_value_with[T](value, options)` and `to_value(item)` convert between `json.Value` and typed classes/structs without re-encoding or re-parsing — handy for dispatching on a dynamic discriminator field like `kind`.
- `decode_file`, `decode_file_to[T]`, `decode_all_file`, `decode_all_file_to[T]`, `encode_file`, `encode_of_file`, `encode_all_file`, `encode_all_of_file`, and `Reader.from_file` read and write YAML files directly (returning `FileError`, which wraps `io.IoError` and `yaml.Error`).
- `get_path`, `has_path`, `get_path_to[T]`, and `set_path` navigate and update nested documents with dotted/bracket paths (`"server.backends[0].port"`, escaped dots `"labels.app\\.io"`).

## Options and safety limits

Use `DecodeOptions` with `decode_with`, `decode_all_with`, `decode_to_with`, `decode_all_to_with`,
`from_value_with`, `decode_bytes*`, `decode*_file*`, `Decoder`, and `Reader`:

- `schema` (`Schema.core` default, `Schema.json` for strict JSON scalars, `Schema.failsafe` for all-string scalars)
- `tag_resolver` (`?TagResolver`, default `null`): optional callback `fn(tag, value)(json.Value !Error)` for custom/unknown tags
- `max_depth` (default `256`, clamped to `512`)
- `max_nodes` (default `10_000_000`; `0` = unlimited)
- `max_alias_expansions` (default `100_000`; `0` = unlimited)
- `max_input_bytes` (default `64 MiB`; `0` = unlimited)
- `allow_duplicate_keys` (default `false`): when `true`, later keys overwrite earlier ones instead of throwing `.duplicate`
- `deny_unknown_fields` (default `false`): when `true`, typed decoding throws `.type` on undeclared keys
- `resolve_merge_keys` (default `true`): when `false`, `<<` is treated as a regular key

Use `EncodeOptions` with `encode_with`, `encode_all_with`, `encode_of_with`, `encode_all_of_with`,
`encode_*_into`, `encode_*_in`, `encode_*_to_writer`, `encode*_file`, and `Writer`:

- `indent` (default `2`, clamped to `1..9`)
- `sort_keys` (default `false`): emit mapping keys and class/struct fields in sorted order
- `explicit_start` (default `false`): emit a leading `---` before every document
- `explicit_end` (default `false`): emit a trailing `...` after every document
- `flow_style` (default `false`): emit collections in compact flow style (`{a: 1, b: [2, 3]}`)
- `flow_level` (default `0` = disabled): switch collections at nesting depth `>= flow_level` to flow style
- `quote_style` (`QuoteStyle.auto` default, `.single`, or `.double`; `.double` + `flow_style: true` emits JSON-compatible YAML)
- `line_width` (default `0` = no wrapping): fold long single-line strings as `>-` blocks at word boundaries
- `indent_sequences` (default `true`): when `false`, emit sequence dashes at the mapping key's indent (`key:\n- a`)
- `max_depth` (default `256`, clamped to `512`)

`encode` / `encode_of` safely detect cycles and excessive nesting, writing `(recursion)` or
`(too deep)` instead of overflowing the stack. The `*_with`, `*_into`, and `*_in` variants throw
`.limit` on cycles or depth exceeded.

## High-performance, zero-copy, and streaming APIs

Alongside the simple `String`-based API, `valk-yaml` provides a safe zero-copy and streaming tier
for hot paths and large multi-document files:

- **Zero-copy byte-slice decoding**: `decode`, `decode_all`, `decode_to[T]`, `decode_all_to[T]`,
  and their `*_with` / `*_bytes*` variants accept `String | local &[u8]` directly (from `String`,
  `ByteBuffer`, slices, network or mmap buffers) with explicit bounds checks and no input copy.
- **Reusable `Decoder`**: `yaml.Decoder.new(options)` keeps internal scratch buffers and maps
  allocated across calls (`decode`, `decode_all`, `decode_to`, `decode_all_to`, `reset`) for hot loops.
- **Direct typed encoding**: `encode_of` and all `encode_of_*` variants serialize classes, structs,
  and containers straight to the output buffer without building an intermediate `json.Value` tree.
- **Buffer-reusing & fixed-slice encoding**:
  - `encode_into`, `encode_all_into`, `encode_of_into`, `encode_all_of_into` write directly into a
    caller-owned `ByteBuffer` and return bytes written.
  - `encode_in` and `encode_of_in` write into a fixed `local mut &[u8]` slice (throwing `.limit`
    if the slice is too small).
  - `encode_to_writer`, `encode_all_to_writer`, `encode_of_to_writer`, `encode_all_of_to_writer`
    stream directly to any `io.Writer`.
- **Streaming `Reader` and `Writer`**:
  ```rust
  // Pull one document at a time, reusing internal buffers across documents
  let reader = yaml.Reader.new(stream) // or yaml.Reader.from_bytes(buf.view())
  while true {
      let doc = reader.next() ! panic(E.message)
      if !isset(doc) : break
      println("#%{doc.index}: %{doc.value["kind"].string}")
  }

  // Or pull typed documents directly with reader.next_to[MyType]()
  // Stream documents out to any io.Writer or ByteBuffer
  let writer = yaml.Writer.new(out_buffer)
  writer.write_of(first) ! panic("write failed")
  writer.write_of(second) ! panic("write failed")
  ```

## What it reads

- Block mappings and sequences, including the compact forms (`- a: 1`, `- - x`) and a
  sequence at the indent of its key.
- Flow collections (`[a, b]`, `{a: 1}`) over as many lines as they like, and JSON.
- Plain, single-quoted and double-quoted scalars with every escape, over several lines.
- Literal (`|`) and folded (`>`) block scalars with chomping (`-`, `+`) and indentation
  indicators.
- Comments, anchors (`&a`) and aliases (`*a`), merge keys (`<<: *base`, `<<: [*a, *b]`),
  explicit keys (`? key`), several documents (`---`, `...`), `%YAML` and `%TAG` directives.

Scalars follow YAML 1.2's core schema by default (`Schema.json` and `Schema.failsafe` are also
available via `DecodeOptions.schema`): `null`, `~` and an empty value are null; `true` and
`false` (and `True`, `TRUE`, ...) are bools; `12`, `0o17` and `0x1F` are integers; `1.5`, `1e3`,
`.inf` and `.nan` are floats; everything else, and everything quoted, is a string. So `yes`, `on`
and `0755` are the text and the integer they look like in YAML 1.2, not YAML 1.1's bool and octal
number. Standard tags `!!str`, `!!int`, `!!float`, `!!bool`, `!!null`, `!!binary` (base64),
`!!seq`, `!!map`, `!!set`, `!!omap`, and `!!pairs` are validated and enforced; unknown/custom tags
keep their value by default or can be handled via `DecodeOptions.tag_resolver`.

Mapping keys are strings, as written: `1: one` has the key `"1"`. By default, a mapping that gives
a key twice is an error (`allow_duplicate_keys: true` overrides this), and merged keys come before
a mapping's own, which win.

Not supported: mappings and sequences as keys (`[a, b]: c`, `? [a]`), as a `json.Value` only has
text keys, and an alias to a node from inside that node.

## Writing

`encode` and `encode_of` write block style, two spaces deep by default, with sequences indented
under their key. A string is quoted only when it has to be: when it would read back as something
else (`"true"`, `"12"`, `"null"`), holds characters that mean something in YAML (including C0/C1
control characters), or would read as a bool, number or date to a YAML 1.1 reader such as PyYAML
(`"yes"`, `"0755"`, `"2001-12-14"`). A string of several lines is written as a literal block.
Floats always keep a `.` or an exponent, so they read back as floats.

## Errors

`yaml.Error` is a tagged union with variants `.syntax(message, line, column)`,
`.duplicate(message, line, column)` (a key given twice), `.type(message, line, column)` (a tag or
a class field that does not fit), and `.limit(message, line, column)` (alias expansion, node count,
input size, cycle, output buffer size, or nesting depth exceeded), with `E.message`, `E.line`,
`E.column`, `E.to_string()`, and `E.format_with_source(source)` (renders the offending line with a
caret pointer):

```rust
yaml.decode(text) ! {
    println(E.message + " at line " + E.line + ", column " + E.column)
    return
}
// A flow sequence was not closed at line 1, column 7
```

## Benchmarks

Reading and writing a 22 MB file of 100,000 records (nested mappings, sequences, strings,
numbers), built with `--release`, on an AMD Ryzen 5 7600X; best of several runs:

| | Read | Write |
|---|---|---|
| valk-yaml | 0.28 s | 0.07 s |
| PyYAML 6.0.3 with libyaml (`CSafeLoader`, `CSafeDumper`) | 9.6 s | 6.5 s |

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources and
`make docs` regenerates the API documentation. `python3 tests/crosscheck.py` (with `pyyaml` and
`ruamel.yaml` installed) regenerates `tests/python-samples.valk`, documents read by PyYAML and
ruamel.yaml that the suite reads and writes back.

## License

[MIT](LICENSE).
