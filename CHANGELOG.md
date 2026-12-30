# Changelog

## 0.1.1 (2026-12-30)

- Fix: replaying the append-only file could bring back keys that had expired, without their TTL (for example a
  counter or a string modified with `INCR` or `APPEND` before expiring). Expirations are now logged as `DEL`.
  Files written by 0.1.0 have no such entries: if a key expired there and was then updated in place (`INCR`,
  `RPUSH`...), replaying that file with this version drops the update.
- Fix: clients that left with `QUIT` stayed in `CLIENT LIST` and `connected_clients`, and kept their subscriptions.
- The Docker image now reports the release version.

## 0.1.0 (2026-11-07)

First version.

- RESP2 server with one virtual thread per client, pipelining and inline commands.
- Strings (SET with NX/XX/GET/EX/PX/EXAT/PXAT/KEEPTTL, counters, MGET/MSET...), keys and expiry, lists, hashes,
  sets, pub/sub, INFO, CLIENT, CONFIG GET.
- Lazy and active expiry (bounded per tick).
- Append-only file with absolute times, fsync policies, and recovery from a torn last write.
- Error messages matching Redis; tested with Jedis, redis-cli and redis-benchmark.
