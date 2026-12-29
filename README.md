# io

Common `Reader` and `Writer` traits, `BufReader`, `BufWriter`, and streaming copy utilities for Kraken files, TCP/TLS sockets, and in-memory byte buffers.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-io
```

## Example

```kraken
import "io"

fn main() fails str {
    let mut writer = try io.create_buffered("notes.log")
    for i in 0..10000 {
        try writer.write_line(&f"line {i}")
    }
    try writer.flush()

    let mut reader = try io.open_buffered("notes.log")
    while true {
        let line = try reader.read_line() else { break }
        print(line)
    }
}
```

## Features

- `Reader` and `Writer` traits with built-in adapters for `fs.File`, `net.TcpStream`, `tls.TlsStream`, `BytesReader`, and `BytesWriter`.
- `BufReader[R]`: `read`, `read_exact`, `read_until`, `read_line` (handles `\r\n`, `\n`, and multi-byte UTF-8 across chunk boundaries), `for_each_line`, `read_all`, `read_to_string`.
- `BufWriter[W]`: 64 KiB coalesced writes (`write_all`, `write_str`, `write_line`, `write_byte`, `flush`, `into_inner`).
- `io.copy`, `io.copy_limit`, and `io.count_lines`.
