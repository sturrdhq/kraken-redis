# redis

Pure-Kraken Redis and Valkey client supporting RESP2 and RESP3 (`HELLO 3`), TLS (`rediss://` with custom CA PEM), strings, hashes, lists (including `BLPOP`/`BRPOP`), sets (`SUNION`/`SINTER`/`SDIFF`), sorted sets (`ZSET`), `MULTI`/`EXEC`/`WATCH` transactions, Lua scripting (`EVAL`/`SCRIPT LOAD`/`EVALSHA`), Streams (`XADD`/`XLEN`/`XRANGE`/`XREAD`), cursor scanning (`SCAN`/`HSCAN`/`SSCAN`/`ZSCAN`), pipelining, pattern Pub/Sub (`PSUBSCRIBE`), and bounded connection pooling.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-redis
```

## Example

```kraken
import "redis"
import { Client, Pipeline } from "redis"

fn main() fails str {
    let mut r = try Client.connect_url("redis://127.0.0.1:6379/0?protocol=3")
    try r.set_ex("session:42", "ada", 3600)
    let _ = try r.zadd("leaderboard", 1500.0, "ada")
    let top = try r.zrevrange_with_scores("leaderboard", 0, 9)
    print(top.len())

    let _ = try r.xadd("events", "*", &[redis.kv("type", "signup"), redis.kv("user", "ada")])

    try r.watch(&["balance:1"])
    try r.multi()
    let _ = try r.cmd(&["INCRBY", "balance:1", "50"])
    let replies = try r.exec()
    print(replies.is_some())
    r.close()
}
```

## Features

- Full binary-safe RESP2 and RESP3 parser and encoder (`VerbatimString`, `BlobError`, `BigNumber`, `Push`, `Map`, `Double`, `Bool`, `Null`).
- `Config` + URL parser (`redis://`, `rediss://`, `?protocol=3`, `with_resp3`, `with_ca_pem`, `with_client_name`).
- Strings, counters (`INCRBYFLOAT`, `MSET`, `MGET`, `GETDEL`), TTL/key management (`PEXPIRE`, `PTTL`, `PERSIST`, `TYPE`, `RENAME`).
- Hashes (`HMGET`, `HKEYS`, `HVALS`, `HLEN`, `HEXISTS`, `HGETALL`), Lists (`BLPOP`, `BRPOP`, `LRANGE`), Sets (`SCARD`, `SUNION`, `SINTER`, `SDIFF`).
- Sorted Sets (`ZADD`, `ZREM`, `ZSCORE`, `ZRANK`, `ZREVRANK`, `ZCARD`, `ZINCRBY`, `ZRANGE`, `ZREVRANGE`, `ZCOUNT`, `ZRANGEBYSCORE`, `WITHSCORES` in both RESP2 and RESP3 shapes).
- Transactions (`MULTI`, `EXEC`, `DISCARD`, `WATCH`, `UNWATCH`), Lua scripts (`EVAL`, `SCRIPT LOAD`, `EVALSHA`), Streams (`XADD`, `XLEN`, `XRANGE`, `XREAD`), and `SCAN`/`HSCAN`/`SSCAN`/`ZSCAN`.
- Pipelining (`Pipeline`), channel and pattern Pub/Sub (`SUBSCRIBE`, `PSUBSCRIBE`), and task-safe bounded `Pool`.
