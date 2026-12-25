# valk-nats

Full-featured, pure-Valk NATS client — pub/sub, request/reply, JetStream, Key-Value, TLS, and cluster failover with zero external dependencies.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-nats
```

## Quick start

```rust
use nats

fn main() {
    let client = nats.Client.connect("nats://127.0.0.1:4222") ! panic(E.message)
    defer client.close()

    // Subscribe and publish with NATS/1.0 headers
    let sub = client.subscribe("orders.*") ! panic(E.message)
    client.flush() ! panic(E.message)

    client.publish("orders.created", "{\"id\":42}", "", .{ "X-Trace" => "t-1" }) ! panic(E.message)
    let msg = sub.next(2000) ! panic(E.message)
    println(msg.subject + ": " + msg.payload + " trace=" + (msg.header("X-Trace") ?? ""))

    // Request / reply with a queue group responder
    let svc = client.subscribe("math.double", "workers") ! panic(E.message)
    client.flush() ! panic(E.message)
    let worker = co serve(svc)

    let reply = client.request("math.double", "21", 2000) ! panic(E.message)
    println("result: " + reply.payload) // 42

    svc.unsubscribe() ! panic(E.message)
    await worker
    client.drain() ! panic(E.message)
}

fn serve(sub: nats.Subscription) {
    let req = sub.next(2000) ! return
    let n = req.payload.to_int() !? 0
    req.respond("" + (n * 2)) _
}
```

JetStream streams, pull consumers, and Key-Value buckets work out of the box:

```rust
let js = client.jetstream()
let _ = js.create_stream(nats.StreamConfig { name: "ORDERS", subjects: .{ "orders.*" } }) ! panic(E.message)
let ack = js.publish("orders.new", "{\"id\":1}", nats.JsPublishOptions { msg_id: "order-1" }) ! panic(E.message)

let pull = js.create_pull_consumer("ORDERS", nats.ConsumerConfig { durable_name: "workers" }) ! panic(E.message)
defer pull.close()
each (pull.fetch(10, 2000) ! panic(E.message)) as m { m.ack() ! panic(E.message) }

let kv = js.create_kv(nats.KvConfig { bucket: "settings", history: 5 }) ! panic(E.message)
let rev = kv.put("theme", "dark") ! panic(E.message)
let _ = kv.update("theme", "light", rev) ! panic(E.message) // compare-and-swap
```

## Highlights

- **Core NATS & headers** — Wire protocol v1 (`PUB`/`SUB`/`HPUB`/`HMSG`), exact/`*`/`>` wildcard matching, queue groups, multi-value `Headers`, and `no_responders` (503) support.
- **Request/reply & scatter-gather** — Multiplexed wildcard inbox for `request`, `request_with_headers`, `request_msg`, `Message.respond`, and multi-reply `request_many`.
- **JetStream & Key-Value** — Stream/consumer CRUD, `PubAck` deduplication & optimistic concurrency (`Nats-Msg-Id`, `Nats-Expected-*`), pull/push consumers (`ack`, `ack_sync`, `nak`, `nak_with_delay`, `in_progress`, `term`), and `kv` buckets (`get`, `put`, `create`, `update`, `delete`, `purge`, `keys`, `history`, `watch`).
- **Cluster failover & reconnect** — Multi-server URLs, `INFO.connect_urls` discovery, exponential backoff with jitter, pending publish buffering (`reconnect_buf_size`), automatic re-subscription, Lame Duck Mode, and lifecycle hooks.
- **TLS & full authentication** — `tls://`, server `tls_required`, custom CA bundles, SNI, mTLS client certs, user/password, token, NKey seeds, decentralized JWT + `.creds` files, and custom `sign_nonce` callbacks.
- **Zero-copy & batched I/O** — `local &[u8]` publish/request/respond APIs, pipelined `Batch` + `send_batch`, and `Subscription.next_batch` to eliminate per-message allocations and amortize socket writes.
- **Production controls** — Pure Valk with zero `@unsafe`, bounded wire-reader DoS limits, slow-consumer protection (`set_pending_limits`), `PING`/`PONG` keepalive & `rtt`, `Client.stats()`, graceful `drain()`, and `valk.sync.CancelToken` cancellation.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

| Task | Ergonomic API | High-Performance API |
| :--- | :--- | :--- |
| Publish | `client.publish(subj, payload, reply, headers)` | `publish_bytes(subj, local &[u8])`, pipelined `Batch` + `client.send_batch(batch)` |
| Request / reply | `request`, `request_many`, `Message.respond` | `request_bytes`, `request_many_bytes`, `respond_bytes` |
| Consume messages | `sub.next(timeout_ms)` | `sub.next_batch(reusable_msgs, max, timeout_ms)` |
| KV writes | `kv.put(key, val)` | `kv.put_bytes(key, local &[u8])` |

```rust
let batch = nats.Batch.new(4096)
let payload = ByteBuffer.new(64)
let i: uint = 0
while i < 100 {
    payload.clear()
    payload.write("event-")
    payload.write_uint_ascii(i)
    batch.publish_bytes("telemetry.ingest", payload) !>
    i++
}
client.send_batch(batch) !> // one lock + one socket write for all 100 frames
batch.clear()

let msgs = Array[nats.Message]{}
let received: uint = 0
while received < 100 {
    msgs.clear()
    received += sub.next_batch(msgs, 32, 2000) !>
}
```

</details>

<details>
<summary><strong>Cluster failover, TLS &amp; NKey/JWT configuration</strong></summary>

Connect with a URL (or comma-separated cluster URLs), or pass a `nats.Config` for full control over auth, TLS, reconnects, keepalives, limits, and lifecycle callbacks (`on_disconnect`, `on_reconnect`, `on_discovered_servers`, `on_error`, `on_lame_duck`, `on_closed`):

```rust
let client = nats.Client.connect_with(nats.Config {
    servers: .{ "tls://nats-1.example.com:4222", "tls://nats-2.example.com:4222" }
    name: "order-service"
    creds_file: "/etc/nats/service.creds" // JWT + NKey seed
    reconnect: true
    max_reconnects: 60
    ping_interval_ms: 30000
    tls: nats.TlsOptions { ca_file: "/etc/ssl/nats-ca.pem" }
    on_disconnect: fn(_c: nats.Client, reason: String) { println("Disconnected: " + reason) }
    on_reconnect: fn(c: nats.Client) { println("Reconnected to " + c.connected_url) }
}) ! panic(E.message)
```

</details>

## Development

```sh
make test     # Run the test suite (uses an in-process NATS server)
make lint     # Lint ./src with --deny-warnings
make example  # Run example/main.valk against a local NATS server
make docs     # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
