# redis

Redis and Valkey client for Kraken supporting RESP2/RESP3, TLS (`rediss://`), strings, counters, hashes, lists, sets, pipelining, and Pub/Sub.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-redis
```

## Example

```kraken
import { Client, Pipeline } from "redis"

fn main() fails str {
    let mut r = try Client.connect_url("redis://127.0.0.1:6379/0")
    try r.set_ex("session:42", "ada", 3600)
    print(try r.get("session:42") else "missing")

    let mut pipe = Pipeline.new()
    pipe.cmd(&["INCR", "visits"])
    pipe.cmd(&["GET", "visits"])
    let replies = try r.exec_pipeline(&pipe)
    print(replies[1].as_int() else 0)
}
```

## Features

- Connection via `Client.connect(host, port)`, `Client.connect_url("redis://..." | "rediss://...")`, or `Config` (with `AUTH` and `SELECT`).
- Full binary-safe RESP2 and RESP3 parser and encoder.
- Built-in helpers for strings, counters, TTLs, hashes, lists, sets, raw `cmd(...)`, `Pipeline`, and `subscribe` / `next_message` Pub/Sub.
