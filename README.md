# redis-from-scratch

A Redis-compatible in-memory key-value server written from scratch in C++20, built to understand how Redis works under the hood.

## Goals

- Speak RESP so the real `redis-cli` and `redis-benchmark` work against it
- Single-threaded event loop on `epoll`, non-blocking sockets
- Core data types: strings, lists, hashes, sets, sorted sets
- Key expiry (lazy + active)
- Persistence: RDB snapshots, then AOF
- Measure it: compare throughput and latency against real Redis

## Roadmap

1. TCP server answering `PING`
2. RESP parser and serializer
3. `epoll` event loop with many concurrent clients
4. Strings: `GET`, `SET`, `DEL`, `EXISTS`
5. Expiry: `EXPIRE`, `TTL`, `SET ... EX/PX`
6. Lists, hashes, sets
7. Sorted sets (skip list)
8. RDB persistence
9. AOF persistence
10. Pub/Sub
11. Replication (stretch)

## Layout

```
src/     server sources
tests/   tests
docs/    design notes
```

## Build

```sh
cmake -S . -B build
cmake --build build
./build/redis-server
```

With AddressSanitizer + UBSan:

```sh
cmake -S . -B build-asan -DENABLE_SANITIZERS=ON
cmake --build build-asan
```

Release build for benchmarking:

```sh
cmake -S . -B build-release -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
```

## Testing against real clients

```sh
redis-cli -p 6379 PING
redis-benchmark -p 6379 -t set,get -n 100000
```
