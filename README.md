# valk-yaml

Fast, pure-Valk YAML 1.2 parser and serializer — decode straight into typed classes or dynamic documents with zero OS dependencies.

**[API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-yaml
```

## Quick start

### Typed classes

```v
use yaml
use valk.fs

class Server {
    host: String ("127.0.0.1") `yaml: "bind-host"`
    port: uint (8080)
    tls_cert: ?String (null) `yaml: "tls-cert", omitempty`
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

### Dynamic documents

When the schema isn't fixed ahead of time, `yaml.decode()` returns a standard `json.Value` that you can index, query by path, modify, and write back with `yaml.encode()`:

```v
use yaml
use valk.json

fn main() {
    let doc = yaml.decode("
name: my-service
debug: true
server:
  host: 127.0.0.1
  backends:
    - port: 8001
    - port: 8002
") ! panic(E.message)

    // Direct indexing or dot/bracket path queries
    println(doc["name"].string)
    println(yaml.get_path(doc, "server.backends[0].port").int)

    // Update a nested value and serialize back to YAML
    yaml.set_path(doc, "server.host", json.new_string("0.0.0.0"))
    print(yaml.encode(doc))
}
```

## Highlights

- **Typed class & struct mapping** — Supports `Array`, `HashMap`/`FlatMap` (`String` and integer keys), `HashSet`, `Deque`, integer/`String` `enum`s, nullables, `time.DateTime`, and `json.Value`, with field-path error messages.
- **Field tags & custom hooks** — Rename keys (`` `yaml: "name"` ``), skip fields (`` `yaml: "-"` ``), omit empty/zero values (`omitempty`), or implement `to_yaml()` / `from_yaml(value)` (and automatic `to_json_string` / `from_json_value`).
- **Multi-document streams & paths** — `decode_all` / `decode_all_to[T]`, `from_value[T]` / `to_value`, direct file helpers (`decode_file*`, `encode*_file`), and path queries (`get_path`, `has_path`, `get_path_to[T]`, `set_path`).
- **Full YAML 1.2 Core schema** — Block/flow collections, literal (`|`) and folded (`>`) scalars, anchors/aliases, merge keys (`<<`), directives, standard `!!` tags, plus `Schema.json`, `Schema.failsafe`, and custom `tag_resolver`.
- **Safe by default** — Enforces limits on depth (`256`), nodes (`10M`), alias expansions (`100k`), and input bytes (`64 MiB`), rejects duplicate keys by default, supports `deny_unknown_fields`, and guards against cycles on encode.
- **Clear error diagnostics** — `yaml.Error` (`.syntax`, `.duplicate`, `.type`, `.limit`) provides `message`, `line`, `column`, and `E.format_with_source(source)` caret formatting.
- **30x+ faster than PyYAML/libyaml** — Reads 22 MB (100k records) in `0.28 s` and writes in `0.07 s` (vs `9.6 s` / `6.5 s` with `CSafeLoader`/`CSafeDumper`).

<details>
<summary><strong>Ergonomic vs. high-performance & streaming APIs</strong></summary>

`valk-yaml` provides both simple `String` helpers and zero-copy, buffer-reusing, streaming APIs:

| Task | Ergonomic API | High-Performance / Streaming API |
| :--- | :--- | :--- |
| Decoding | `decode(s)`, `decode_to[T](s)`, `decode_all*(s)` | Zero-copy `local &[u8]` inputs, reusable `yaml.Decoder`, streaming `yaml.Reader` (`next()`, `next_to[T]()`) |
| Encoding | `encode(v)`, `encode_of(x)`, `encode_all*` | `encode_*_into(buf)`, `encode_*_in(slice)`, `encode_*_to_writer(w)`, streaming `yaml.Writer` |
| Typed dispatch | Re-encode & re-parse | `from_value[T](val)` / `from_value_with[T](val, opts)` / `to_value(item)` (no re-parsing) |
| File I/O | `fs.read` + `decode` | `decode_file*`, `encode*_file`, `Reader.from_file` (returns `FileError`) |

```v
// Pull one document at a time from a stream or byte slice, reusing internal buffers
let reader = yaml.Reader.new(stream) // or yaml.Reader.from_bytes(buf.view())
while true {
    let doc = reader.next() ! panic(E.message)
    if !isset(doc) : break
    println("#%{doc.index}: %{doc.value["kind"].string}")
}

// Stream typed documents straight to any io.Writer or ByteBuffer
let writer = yaml.Writer.new(out_buffer)
writer.write_of(first) ! panic("write failed")
writer.write_of(second) ! panic("write failed")
```

</details>

<details>
<summary><strong>Options, YAML 1.2 details, custom hooks & benchmarks</strong></summary>

- **`DecodeOptions`**: `schema` (`.core` default, `.json`, `.failsafe`), `tag_resolver`, `max_depth` (`256`, max `512`), `max_nodes` (`10_000_000`), `max_alias_expansions` (`100_000`), `max_input_bytes` (`64 MiB`), `allow_duplicate_keys` (`false`), `deny_unknown_fields` (`false`), `resolve_merge_keys` (`true`).
- **`EncodeOptions`**: `indent` (`2`, `1..9`), `sort_keys`, `explicit_start`, `explicit_end`, `flow_style`, `flow_level`, `quote_style` (`.auto`, `.single`, `.double`), `line_width`, `indent_sequences` (`true`), `max_depth` (`256`, max `512`). Note: `encode` / `encode_of` emit `(recursion)` or `(too deep)` on cycles/depth; `*_with`, `*_into`, and `*_in` throw `.limit`.
- **Custom hooks**: implement `+ fn to_yaml() json.Value` and `+ static fn from_yaml(value: json.Value) SELF !yaml.Error` on any class/struct.
- **YAML 1.2 & quoting**: YAML 1.2 Core treats `yes`/`on` as strings and `0755` as decimal; `encode` still quotes YAML 1.1 ambiguous scalars (`"yes"`, `"0755"`, `"2001-12-14"`) and control characters so PyYAML reads them back safely. Complex collection keys (`[a, b]: c`) and self-referential aliases are not supported.
- **Benchmarks** (22 MB / 100,000 records, `--release`, AMD Ryzen 5 7600X):

| Implementation | Read | Write |
| :--- | ---: | ---: |
| `valk-yaml` | 0.28 s | 0.07 s |
| PyYAML 6.0.3 (`CSafeLoader` / `CSafeDumper`, libyaml) | 9.6 s | 6.5 s |

</details>

## Development

```sh
make test     # Run the test suite
make example  # Build and run the example
make lint     # Lint with --deny-warnings
make docs     # Regenerate docs/api.md and docs/api-full.md
```

`python3 tests/crosscheck.py` (with `pyyaml` and `ruamel.yaml`) regenerates `tests/python-samples.valk`.

## License

[MIT](LICENSE).
