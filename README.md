# io

Simple everyday file/stream helpers (`io.open`, `io.create`, `io.lines`, `io.write_lines`, `io.from_text`, `io.buffer`, `io.copy`) backed by `Reader`/`Writer`/`Seek` traits, `BufReader`, `BufWriter`, random-access `Cursor`, composable combinators (`take`, `chain`, `tee`, `MultiWriter`, `CountingReader`, `CountingWriter`, `discard`, `empty`, `repeat`), and big/little-endian binary integer I/O.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-io
```

## Everyday example

```kraken
import "io"

fn main() fails str {
    try io.write_lines("app.log", &[str("INFO started"), str("ERROR timeout")])

    let mut errors = 0
    try io.lines("app.log", |line| {
        if line.contains("ERROR") { errors += 1 }
        return true
    })
    print("errors:", errors)

    let mut buf = io.buffer()
    try io.write_u32_be(&mut buf, 42u32)
    let _ = try buf.seek(io.SeekFrom.Start(0))
    print(try io.read_u32_be(&mut buf))
}
```

## Features

- **Simple front door:** `io.open(path)` / `io.create(path)` / `io.append(path)` (all 64 KiB buffered), `io.lines(path, |line| ...)`, `io.read_lines(path)`, `io.write_lines(path, &lines)`, `io.from_text(s)`, `io.from_bytes(b)`, `io.buffer()`, `io.read_all(&mut r)`, `io.read_text(&mut r)`, and `io.copy(&mut a, &mut b)`.
- **Full streaming toolkit:** `Reader`, `Writer`, `Seek` / `SeekFrom`, `Cursor`, `BufReader` (`peek`, `consume`, `skip_until`, `read_line_into`, zero-alloc `read_line_bytes_into`), `BufWriter`, `LimitReader` (`take`), `ChainReader` (`chain`), `TeeReader` (`tee`), `MultiWriter`, `CountingReader`, `CountingWriter`, `DiscardWriter` (`discard`), `EmptyReader` (`empty`), `RepeatReader` (`repeat`), and streaming big/little-endian integer I/O.

**Call `flush` at the end of writing.** A `BufWriter` keeps the last bytes in its buffer, and they are lost without it. `io.write_lines` does it by itself.

## License

[MIT](LICENSE)
