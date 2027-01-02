# redis

Pure-Kraken Redis and Valkey client with a simple everyday API (`redis.connect`, `set_json_ttl`, `get_json`, `get_int`, `mset_map`, `pool.with_conn`) and full advanced features (RESP2/RESP3, TLS, sorted sets, `MULTI`/`EXEC`/`WATCH`, Lua scripting, Streams, `SCAN`, pipelining, pattern Pub/Sub, and bounded connection pools).

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-redis
```

## Everyday example

```kraken
import "redis"

struct Session { user_id: int, role: str }

fn main() fails str {
    let mut r = try redis.connect("redis://127.0.0.1:6379")
    try r.set_ttl("token:abc", "valid", 3600)
    try r.set_json_ttl("sess:42", &Session(user_id: 42, role: "admin"), 3600)

    let sess: Session? = try r.get_json("sess:42")
    let visits = try r.incr("visits")
    print(sess.is_some(), visits)
}
```

## Features

- **Simple front door:** `redis.connect(url_or_host_port)`, `redis.pool(url)`, `set_ttl`, `set_int`/`get_int`, `set_json`/`set_json_ttl`/`get_json` for plain structs, `mset_map`, `xadd_map`, and `pool.with_conn(|r| ...)`.
- **Full Redis / Valkey coverage:** RESP2 and RESP3 (`HELLO 3`, `VerbatimString`, `BlobError`, `BigNumber`, `Push`, `Map`), TLS (`rediss://` + custom CA PEM), strings, hashes, lists (`BLPOP`/`BRPOP`), sets (`SUNION`/`SINTER`/`SDIFF`), sorted sets (`ZSET`), transactions (`MULTI`/`EXEC`/`WATCH`/`DISCARD`), Lua (`EVAL`/`SCRIPT LOAD`/`EVALSHA`), Streams (`XADD`/`XLEN`/`XRANGE`/`XREAD`), `SCAN`/`HSCAN`/`SSCAN`/`ZSCAN`, `Pipeline`, and `SUBSCRIBE`/`PSUBSCRIBE`.

## When something goes wrong

- A command that fails halfway, for example after a timeout, ends its connection. The answer could still come later, and the next command would take it for its own. `is_closed()` tells you, and the pool throws such a connection away by itself.
- The pool also doesn't keep a connection that is still inside a transaction, has a subscription, or has another database. A place in the pool comes back by itself after a panic, or when a connection goes away without `release`.
- Messages that arrive while you wait for something else are kept, and `next_message` gives them later.
- A value that isn't UTF-8 text is an error for the functions that give text. Read it with `get_bytes`, or with `cmd` and `as_bytes`.

## License

[MIT](LICENSE)
