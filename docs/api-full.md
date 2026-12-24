
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Operation type recorded for a `KvEntry`.
+ enum KvOperation { put, delete, purge }
```

### KvOperation

Operation type recorded for a `KvEntry`.

## Functions for 'main'

```js
// Parses a `nats://` or `tls://` URL (or comma-separated list of URLs) into a `Config`.
+ fn config_from_url(text: String, timeout_ms: uint (5000)) Config !Error
// Connects to a NATS server (or comma-separated cluster URLs) described by `url` (default `nats://127.0.0.1:4222`).
+ fn connect(url: String ("nats://127.0.0.1:4222"), timeout_ms: uint (5000)) Client !Error
// Connects to a NATS server using `config`.
+ fn connect_with(config: Config) Client !Error
// Returns whether `bucket` is a valid JetStream KV bucket name (`[a-zA-Z0-9_-]+`).
+ fn is_valid_kv_bucket(bucket: local &[u8]) bool
// Returns whether `key` is a valid JetStream KV key (optionally allowing `*`/`>` wildcards).
+ fn is_valid_kv_key(key: local &[u8], allow_wildcards: bool (false)) bool
// Returns whether `queue` is a valid NATS queue group name (non-empty and free of whitespace/control bytes).
+ fn is_valid_queue(queue: local &[u8]) bool
// Returns whether `subject` is a valid NATS subscription subject (allows `*` and trailing `>` wildcards).
+ fn is_valid_sub_subject(subject: local &[u8]) bool
// Returns whether `subject` is a valid NATS publish subject (no spaces, control bytes, empty tokens, or wildcards).
+ fn is_valid_subject(subject: local &[u8]) bool
// Returns whether a NATS subscription `pattern` (supporting `*` and `>`) matches `subject`.
+ fn match_subject(pattern: local &[u8], subject: local &[u8]) bool
// Returns a unique reply subject such as `_INBOX.<random>`.
+ fn new_inbox(prefix: String ("_INBOX")) String
// Generates a new random User NKey seed string (`SU...`) using OS cryptographic randomness.
+ fn nkey_generate_user_seed() String !Error
// Derives the public NKey string (e.g. `U...`, `A...`, `O...`) corresponding to an NKey `seed`.
+ fn nkey_public_from_seed(seed: String) String !Error
// Signs `data` with the Ed25519 private key decoded from an NKey `seed`, returning the raw 64-byte signature.
+ fn nkey_sign(seed: String, data: local &[u8]) String !Error
// Verifies a raw 64-byte Ed25519 `signature` over `data` against an NKey `public_key` string (e.g. `U...`).
+ fn nkey_verify(public_key: String, data: local &[u8], signature: local &[u8]) bool
// Decodes a NATS `.creds` file content into `(jwt, nkey_seed)`.
+ fn parse_creds(content: String) (String, String) !Error
// Parses JetStream ACK reply metadata (`$JS.ACK.*`) in a single pass.
+ fn parse_js_metadata(reply: local &[u8]) JsMetadata !Error
// Reads a NATS `.creds` file from disk and returns `(jwt, nkey_seed)`.
+ fn read_creds_file(path: String) (String, String) !Error
```

### config_from_url

Parses a `nats://` or `tls://` URL (or comma-separated list of URLs) into a `Config`.

Supports credentials in the URL: `nats://user:pass@host:4222` sets `user` and `pass`,
while `nats://token@host:4222` sets `auth_token`. `tls://` enables TLS with default options.
Comma-separated URLs populate `Config.servers` for cluster failover.

### connect

Connects to a NATS server (or comma-separated cluster URLs) described by `url` (default `nats://127.0.0.1:4222`).

### connect_with

Connects to a NATS server using `config`.

### is_valid_kv_bucket

Returns whether `bucket` is a valid JetStream KV bucket name (`[a-zA-Z0-9_-]+`).

### is_valid_kv_key

Returns whether `key` is a valid JetStream KV key (optionally allowing `*`/`>` wildcards).

### is_valid_queue

Returns whether `queue` is a valid NATS queue group name (non-empty and free of whitespace/control bytes).

### is_valid_sub_subject

Returns whether `subject` is a valid NATS subscription subject (allows `*` and trailing `>` wildcards).

### is_valid_subject

Returns whether `subject` is a valid NATS publish subject (no spaces, control bytes, empty tokens, or wildcards).

### match_subject

Returns whether a NATS subscription `pattern` (supporting `*` and `>`) matches `subject`.

Performs a single-pass zero-allocation byte comparison.

### new_inbox

Returns a unique reply subject such as `_INBOX.<random>`.

If `prefix` is not a valid publish subject, falls back to `"_INBOX"`.

### nkey_generate_user_seed

Generates a new random User NKey seed string (`SU...`) using OS cryptographic randomness.

### nkey_public_from_seed

Derives the public NKey string (e.g. `U...`, `A...`, `O...`) corresponding to an NKey `seed`.

### nkey_sign

Signs `data` with the Ed25519 private key decoded from an NKey `seed`, returning the raw 64-byte signature.

### nkey_verify

Verifies a raw 64-byte Ed25519 `signature` over `data` against an NKey `public_key` string (e.g. `U...`).

### parse_creds

Decodes a NATS `.creds` file content into `(jwt, nkey_seed)`.

Expects standard `BEGIN NATS USER JWT` and `BEGIN USER NKEY SEED` sections.

### parse_js_metadata

Parses JetStream ACK reply metadata (`$JS.ACK.*`) in a single pass.

Supports both v1 (9-token) and v2 (11/12-token with domain and account hash) reply formats.

### read_creds_file

Reads a NATS `.creds` file from disk and returns `(jwt, nkey_seed)`.

## Classes for 'main'

```js
// A reusable, pipelined publish batch that encodes multiple `PUB`/`HPUB` frames into a single buffer so `Client.send_batch` can transmit them in one lock and socket write.
+ class Batch {
    // Total encoded wire bytes currently in this batch.
    + get bytes: uint
    // Resets the batch to empty while keeping its allocated buffer capacity for reuse.
    + fn clear() void
    // Returns true when no messages are queued in this batch.
    + fn is_empty() bool
    // Number of queued messages in this batch.
    + get length: uint
    // Creates an empty publish batch with initial buffer `capacity` in bytes.
    + static fn new(capacity: uint (4096)) Batch
    // Appends a `PUB` (or `HPUB` when `headers` is non-empty) frame with a `String` payload.
    + fn publish(subject: String, payload: String, reply: String (""), headers: ?Map[String] (null)) void !Error
    // Zero-copy variant of `publish` accepting a raw byte slice `payload`.
    + fn publish_bytes(subject: String, payload: local &[u8], reply: String (""), headers: ?Map[String] (null)) void !Error
    // Appends `msg` (preserving subject, reply, payload, and single- or multi-value headers).
    + fn publish_msg(msg: Message) void !Error
    // Appends an `HPUB` frame carrying multi-value `headers` (or `PUB` if `headers` is empty).
    + fn publish_with_headers(subject: String, payload: local &[u8], headers: Headers, reply: String ("")) void !Error
}
```

### Batch

A reusable, pipelined publish batch that encodes multiple `PUB`/`HPUB` frames into a
single buffer so `Client.send_batch` can transmit them in one lock and socket write.

#### bytes

Total encoded wire bytes currently in this batch.

#### clear

Resets the batch to empty while keeping its allocated buffer capacity for reuse.

#### is_empty

Returns true when no messages are queued in this batch.

#### length

Number of queued messages in this batch.

#### new

Creates an empty publish batch with initial buffer `capacity` in bytes.

#### publish

Appends a `PUB` (or `HPUB` when `headers` is non-empty) frame with a `String` payload.

#### publish_bytes

Zero-copy variant of `publish` accepting a raw byte slice `payload`.

#### publish_msg

Appends `msg` (preserving subject, reply, payload, and single- or multi-value headers).

#### publish_with_headers

Appends an `HPUB` frame carrying multi-value `headers` (or `PUB` if `headers` is empty).

```js
// A NATS client connection with background message dispatching.
+ class Client {
    // Whether the client has been permanently closed.
    ~ closed: bool
    // Settings this client was opened with.
    + config: Config
    // URL of the currently connected NATS server.
    ~ connected_url: String
    // Whether `drain` is currently in progress.
    ~ draining: bool
    // Latest server metadata received from `INFO`.
    ~ info: ServerInfo
    // Most recent `-ERR` or disconnect error message, or `""`.
    ~ last_error: String
    // Whether the client is currently attempting to reconnect.
    ~ reconnecting: bool
    // Whether this connection is running over TLS.
    ~ tls_active: bool

    // Returns the number of outgoing publish bytes currently buffered while reconnecting.
    + fn buffered() uint
    // Immediately closes the connection and every active subscription.
    + fn close() void
    // Connects to a NATS server (or comma-separated cluster URLs) described by `url` (such as `nats://127.0.0.1:4222` or `tls://user:pass@host:4222`).
    + static fn connect(url: String ("nats://127.0.0.1:4222"), timeout_ms: uint (5000)) Client !Error
    // Connects to a NATS server using `config`, performs the `INFO` / TLS / `CONNECT` handshake, and starts the background reader (and optional keepalive) coroutines.
    + static fn connect_with(config: Config) Client !Error
    // Returns server URLs dynamically discovered via `INFO.connect_urls`.
    + fn discovered_servers() Array[String]
    // Gracefully drains all active subscriptions, flushes in-flight messages into their queues, and closes the connection.
    + fn drain(timeout_ms: uint (5000)) void !Error
    // Sends a `PING` to the server and waits for the matching `PONG` round-trip.
    + fn flush(timeout_ms: uint (5000), cancel: ?CancelToken (null)) void !Error
    // Returns true when the client has an active connection (not closed, draining, or reconnecting).
    + fn is_connected() bool
    // Returns a JetStream context bound to this client.
    + fn jetstream(options: ?JsOptions (null)) JetStream
    // Publishes `payload` to `subject`, with optional `reply` subject and NATS/1.0 `headers`.
    + fn publish(subject: String, payload: String, reply: String (""), headers: ?Map[String] (null)) void !Error
    // Zero-copy variant of `publish` accepting a raw byte slice `payload` and reusing internal write buffers.
    + fn publish_bytes(subject: String, payload: local &[u8], reply: String (""), headers: ?Map[String] (null)) void !Error
    // Publishes a `Message` (preserving subject, reply, payload, and single- or multi-value headers).
    + fn publish_msg(msg: Message) void !Error
    // Publishes `payload` to `subject` with multi-value NATS/1.0 `headers` and optional `reply`.
    + fn publish_with_headers(subject: String, payload: local &[u8], headers: Headers, reply: String ("")) void !Error
    // Sends a request to `subject` and waits up to `timeout_ms` for a single reply message.
    + fn request(subject: String, payload: String, timeout_ms: uint (5000), headers: ?Map[String] (null), cancel: ?CancelToken (null)) Message !Error
    // Zero-copy variant of `request` accepting a raw byte slice `payload`.
    + fn request_bytes(subject: String, payload: local &[u8], timeout_ms: uint (5000), headers: ?Map[String] (null), cancel: ?CancelToken (null)) Message !Error
    // Scatter-gather request: publishes `payload` to `subject` and collects up to `max_replies` replies until either `max_replies` arrive or `timeout_ms` expires.
    + fn request_many(subject: String, payload: String, max_replies: uint, timeout_ms: uint (5000), headers: ?Map[String] (null), cancel: ?CancelToken (null)) Array[Message] !Error
    // Zero-copy variant of `request_many` accepting a raw byte slice `payload`.
    + fn request_many_bytes(subject: String, payload: local &[u8], max_replies: uint, timeout_ms: uint (5000), headers: ?Map[String] (null), cancel: ?CancelToken (null)) Array[Message] !Error
    // Scatter-gather request with multi-value NATS/1.0 `headers`.
    + fn request_many_with_headers(subject: String, payload: local &[u8], headers: Headers, max_replies: uint, timeout_ms: uint (5000), cancel: ?CancelToken (null)) Array[Message] !Error
    // Sends `msg` as a request (ignoring `msg.reply` and assigning an internal inbox reply) and waits up to `timeout_ms` for a single reply message.
    + fn request_msg(msg: Message, timeout_ms: uint (5000), cancel: ?CancelToken (null)) Message !Error
    // Sends a request with multi-value NATS/1.0 `headers` and waits up to `timeout_ms` for a single reply.
    + fn request_with_headers(subject: String, payload: local &[u8], headers: Headers, timeout_ms: uint (5000), cancel: ?CancelToken (null)) Message !Error
    // Measures round-trip latency to the NATS server in milliseconds via `PING`/`PONG`.
    + fn rtt(timeout_ms: uint (5000), cancel: ?CancelToken (null)) uint !Error
    // Measures round-trip latency to the NATS server in microseconds via `PING`/`PONG`.
    + fn rtt_us(timeout_ms: uint (5000), cancel: ?CancelToken (null)) uint !Error
    // Sends all frames queued in `batch` in a single lock acquisition and socket write.
    + fn send_batch(batch: Batch) void !Error
    // Returns all known NATS server URLs in the client's connection pool (seed + discovered).
    + fn servers() Array[String]
    // Returns a snapshot of runtime traffic and lifecycle counters for this client.
    + fn stats() Stats
    // Subscribes to `subject` (supporting `*` and `>` wildcards), optionally in `queue` group.
    + fn subscribe(subject: String, queue: String ("")) Subscription !Error
}
```

### Client

A NATS client connection with background message dispatching.

Supports pub/sub, queue groups, NATS/1.0 single- and multi-value headers (`HPUB`/`HMSG`),
request/reply and scatter-gather over an internal wildcard inbox, zero-copy `&[u8]` publish
and pipelined `Batch` writes, client-side periodic `PING`/`PONG` keepalive, automatic
reconnection & cluster failover, NKey/JWT/`.creds` authentication, slow-consumer protection,
graceful `drain`, and TLS upgrades.

#### closed

Whether the client has been permanently closed.

#### config

Settings this client was opened with.

#### connected_url

URL of the currently connected NATS server.

#### draining

Whether `drain` is currently in progress.

#### info

Latest server metadata received from `INFO`.

#### last_error

Most recent `-ERR` or disconnect error message, or `""`.

#### reconnecting

Whether the client is currently attempting to reconnect.

#### tls_active

Whether this connection is running over TLS.

#### buffered

Returns the number of outgoing publish bytes currently buffered while reconnecting.

#### close

Immediately closes the connection and every active subscription.

#### connect

Connects to a NATS server (or comma-separated cluster URLs) described by `url`
(such as `nats://127.0.0.1:4222` or `tls://user:pass@host:4222`).

#### connect_with

Connects to a NATS server using `config`, performs the `INFO` / TLS / `CONNECT`
handshake, and starts the background reader (and optional keepalive) coroutines.

#### discovered_servers

Returns server URLs dynamically discovered via `INFO.connect_urls`.

#### drain

Gracefully drains all active subscriptions, flushes in-flight messages into their queues,
and closes the connection.

If another coroutine is already draining this client, waits for that drain to complete.

#### flush

Sends a `PING` to the server and waits for the matching `PONG` round-trip.

Guarantees that all prior `PUB`, `HPUB`, `SUB`, and `UNSUB` commands have been processed
by the server. Throws `timeout` if no `PONG` arrives within `timeout_ms`, or `closed`
if the connection closes or `cancel` fires.

#### is_connected

Returns true when the client has an active connection (not closed, draining, or reconnecting).

#### jetstream

Returns a JetStream context bound to this client.

#### publish

Publishes `payload` to `subject`, with optional `reply` subject and NATS/1.0 `headers`.

#### publish_bytes

Zero-copy variant of `publish` accepting a raw byte slice `payload` and reusing internal write buffers.

#### publish_msg

Publishes a `Message` (preserving subject, reply, payload, and single- or multi-value headers).

#### publish_with_headers

Publishes `payload` to `subject` with multi-value NATS/1.0 `headers` and optional `reply`.

#### request

Sends a request to `subject` and waits up to `timeout_ms` for a single reply message.

Uses an internal wildcard `<inbox_prefix>.<random>.*` subscription multiplexed across
requests. Optionally accepts a `cancel` token to abort the wait.

#### request_bytes

Zero-copy variant of `request` accepting a raw byte slice `payload`.

#### request_many

Scatter-gather request: publishes `payload` to `subject` and collects up to `max_replies`
replies until either `max_replies` arrive or `timeout_ms` expires.

When `max_replies` is 0, collects all replies arriving before `timeout_ms` expires.
Returns the collected replies (possibly empty on timeout). Throws `server` if the server
reports 503 No Responders before any reply arrives, or `closed` if closed/cancelled.

#### request_many_bytes

Zero-copy variant of `request_many` accepting a raw byte slice `payload`.

#### request_many_with_headers

Scatter-gather request with multi-value NATS/1.0 `headers`.

#### request_msg

Sends `msg` as a request (ignoring `msg.reply` and assigning an internal inbox reply)
and waits up to `timeout_ms` for a single reply message.

#### request_with_headers

Sends a request with multi-value NATS/1.0 `headers` and waits up to `timeout_ms` for a single reply.

#### rtt

Measures round-trip latency to the NATS server in milliseconds via `PING`/`PONG`.

#### rtt_us

Measures round-trip latency to the NATS server in microseconds via `PING`/`PONG`.

#### send_batch

Sends all frames queued in `batch` in a single lock acquisition and socket write.

Does not clear `batch`; call `batch.clear()` afterward to reuse its buffer.

#### servers

Returns all known NATS server URLs in the client's connection pool (seed + discovered).

#### stats

Returns a snapshot of runtime traffic and lifecycle counters for this client.

#### subscribe

Subscribes to `subject` (supporting `*` and `>` wildcards), optionally in `queue` group.

```js
// Settings for opening a NATS client connection.
+ class Config {
    // Token for token authentication.
    + auth_token: String
    // Path to a NATS `.creds` file containing both user JWT and NKey seed.
    + creds_file: String
    // Whether messages published by this client are echoed back to its own subscriptions.
    + echo: bool
    // Advertise NATS 2.2+ header (`HPUB`/`HMSG`) support in `CONNECT`.
    + headers: bool
    // Host name or IP address of the NATS server (used when `servers` is empty).
    + host: String
    // Prefix used for request/reply inbox subjects (must be a valid NATS publish subject).
    + inbox_prefix: String
    // NATS user JWT string (paired with `nkey_seed` or `sign_nonce`).
    + jwt: String
    // Maximum allowed byte length of a single incoming server control line (0 disables the limit).
    + max_control_line: uint
    // Maximum allowed incoming `MSG`/`HMSG` payload+header size in bytes (0 disables the limit).
    + max_incoming_payload: uint
    // Maximum unanswered keepalive `PING`s before treating the connection as stale.
    + max_pings_out: uint
    // Maximum reconnect attempts after a disconnect (`-1` retries indefinitely until closed).
    + max_reconnects: int
    // Optional client name sent in `CONNECT`.
    + name: String
    // Public NKey string (e.g. `"UA..."`), optional when using a custom `sign_nonce` callback.
    + nkey: String
    // NKey seed string (e.g. `"SUA..."`) for NKey or JWT authentication.
    + nkey_seed: String
    // Advertise `no_responders: true` in `CONNECT` (when `headers` is enabled) so NATS 2.2+ servers return 503 No Responders immediately.
    + no_responders: bool
    // Called once when the client is permanently closed.
    + on_closed: ?fn(Client)()
    // Called when an active connection drops (receives the client and disconnect reason).
    + on_disconnect: ?fn(Client, String)()
    // Called when new cluster servers are discovered from `INFO.connect_urls`.
    + on_discovered_servers: ?fn(Client)()
    // Called on asynchronous server `-ERR` messages or slow-consumer message drops.
    + on_error: ?fn(Client, Error)()
    // Called when the server signals Lame Duck Mode (`ldm: true`) in an `INFO` frame.
    + on_lame_duck: ?fn(Client)()
    // Called after an automatic reconnection succeeds and subscriptions have been restored.
    + on_reconnect: ?fn(Client)()
    // Password for user/pass authentication.
    + pass: String
    // Ask the server to run strict protocol checks.
    + pedantic: bool
    // Interval in milliseconds for client-side periodic `PING` keepalive (0 disables periodic pings).
    + ping_interval_ms: uint
    // Port of the NATS server (1..=65535, used when `servers` is empty).
    + port: u32
    // Randomize the order of multiple servers in the connection pool.
    + randomize_servers: bool
    // Enable automatic reconnection and re-subscription when the connection drops unexpectedly.
    + reconnect: bool
    // Maximum pending publish bytes buffered while reconnecting (`0` disables buffering and fails immediately).
    + reconnect_buf_size: uint
    // Maximum random jitter in milliseconds added to each reconnect wait (`0` disables jitter).
    + reconnect_jitter_ms: uint
    // Maximum backoff delay in milliseconds between reconnect attempts (`0` keeps a fixed `reconnect_wait_ms`).
    + reconnect_max_wait_ms: uint
    // Delay in milliseconds between reconnect attempts.
    + reconnect_wait_ms: uint
    // Optional list of NATS server URLs for cluster failover and reconnection.
    + servers: Array[String]
    // Optional custom nonce signer receiving the server nonce and returning raw 64-byte Ed25519 signature bytes.
    + sign_nonce: ?fn(String)(String !Error)
    // Default maximum buffered payload bytes per subscription before dropping as a slow consumer (0 = unlimited).
    + sub_pending_bytes_limit: uint
    // Default maximum buffered messages per subscription before dropping as a slow consumer (0 = unlimited).
    + sub_pending_msgs_limit: uint
    // Connect, TLS handshake, and write timeout in milliseconds.
    + timeout_ms: uint
    // TLS settings, or null for a plain connection (still upgraded if server sets `tls_required`).
    + tls: ?TlsOptions
    // Username for user/pass authentication.
    + user: String
    // Ask the server to acknowledge every command with `+OK`.
    + verbose: bool
}
```

### Config

Settings for opening a NATS client connection.

#### auth_token

Token for token authentication.

#### creds_file

Path to a NATS `.creds` file containing both user JWT and NKey seed.

#### echo

Whether messages published by this client are echoed back to its own subscriptions.

#### headers

Advertise NATS 2.2+ header (`HPUB`/`HMSG`) support in `CONNECT`.

#### host

Host name or IP address of the NATS server (used when `servers` is empty).

#### inbox_prefix

Prefix used for request/reply inbox subjects (must be a valid NATS publish subject).

#### jwt

NATS user JWT string (paired with `nkey_seed` or `sign_nonce`).

#### max_control_line

Maximum allowed byte length of a single incoming server control line (0 disables the limit).

#### max_incoming_payload

Maximum allowed incoming `MSG`/`HMSG` payload+header size in bytes (0 disables the limit).

#### max_pings_out

Maximum unanswered keepalive `PING`s before treating the connection as stale.

#### max_reconnects

Maximum reconnect attempts after a disconnect (`-1` retries indefinitely until closed).

#### name

Optional client name sent in `CONNECT`.

#### nkey

Public NKey string (e.g. `"UA..."`), optional when using a custom `sign_nonce` callback.

#### nkey_seed

NKey seed string (e.g. `"SUA..."`) for NKey or JWT authentication.

#### no_responders

Advertise `no_responders: true` in `CONNECT` (when `headers` is enabled) so NATS 2.2+ servers return 503 No Responders immediately.

#### on_closed

Called once when the client is permanently closed.

#### on_disconnect

Called when an active connection drops (receives the client and disconnect reason).

#### on_discovered_servers

Called when new cluster servers are discovered from `INFO.connect_urls`.

#### on_error

Called on asynchronous server `-ERR` messages or slow-consumer message drops.

#### on_lame_duck

Called when the server signals Lame Duck Mode (`ldm: true`) in an `INFO` frame.

#### on_reconnect

Called after an automatic reconnection succeeds and subscriptions have been restored.

#### pass

Password for user/pass authentication.

#### pedantic

Ask the server to run strict protocol checks.

#### ping_interval_ms

Interval in milliseconds for client-side periodic `PING` keepalive (0 disables periodic pings).

#### port

Port of the NATS server (1..=65535, used when `servers` is empty).

#### randomize_servers

Randomize the order of multiple servers in the connection pool.

#### reconnect

Enable automatic reconnection and re-subscription when the connection drops unexpectedly.

#### reconnect_buf_size

Maximum pending publish bytes buffered while reconnecting (`0` disables buffering and fails immediately).

#### reconnect_jitter_ms

Maximum random jitter in milliseconds added to each reconnect wait (`0` disables jitter).

#### reconnect_max_wait_ms

Maximum backoff delay in milliseconds between reconnect attempts (`0` keeps a fixed `reconnect_wait_ms`).

#### reconnect_wait_ms

Delay in milliseconds between reconnect attempts.

#### servers

Optional list of NATS server URLs for cluster failover and reconnection.

#### sign_nonce

Optional custom nonce signer receiving the server nonce and returning raw 64-byte Ed25519 signature bytes.

#### sub_pending_bytes_limit

Default maximum buffered payload bytes per subscription before dropping as a slow consumer (0 = unlimited).

#### sub_pending_msgs_limit

Default maximum buffered messages per subscription before dropping as a slow consumer (0 = unlimited).

#### timeout_ms

Connect, TLS handshake, and write timeout in milliseconds.

#### tls

TLS settings, or null for a plain connection (still upgraded if server sets `tls_required`).

#### user

Username for user/pass authentication.

#### verbose

Ask the server to acknowledge every command with `+OK`.

```js
// Configuration for creating a JetStream pull or push consumer.
+ class ConsumerConfig {
    // Acknowledgement policy: `"explicit"`, `"none"`, or `"all"`.
    + ack_policy: String
    // Acknowledgement wait duration in nanoseconds (`0` uses server default).
    + ack_wait: uint
    // Optional queue group for push consumer load-balancing.
    + deliver_group: String
    // Delivery policy: `"all"`, `"last"`, `"new"`, `"by_start_sequence"`, `"by_start_time"`, or `"last_per_subject"`.
    + deliver_policy: String
    // Delivery subject for push consumers; leave empty for pull consumers.
    + deliver_subject: String
    // Optional description.
    + description: String
    // Durable consumer name (persisted across disconnects).
    + durable_name: String
    // Optional subject filter for this consumer.
    + filter_subject: String
    // Optional multi-subject filters (NATS 2.10+).
    + filter_subjects: Array[String]
    // Deliver headers only without message payload.
    + headers_only: bool
    // Idle heartbeat interval in nanoseconds for push consumers (`0` = disabled).
    + idle_heartbeat: uint
    // Inactivity duration in nanoseconds before an ephemeral consumer is removed.
    + inactive_threshold: uint
    // Maximum unacknowledged messages in flight (`0` uses server default).
    + max_ack_pending: int
    // Maximum redelivery attempts (`0` uses server default, `-1` = unlimited).
    + max_deliver: int
    // Maximum waiting pull requests (`0` uses server default).
    + max_waiting: int
    // Consumer name (for ephemeral or durable named consumers).
    + name: String
    // Starting stream sequence when `deliver_policy` is `"by_start_sequence"`.
    + opt_start_seq: uint
    // Starting RFC3339 timestamp when `deliver_policy` is `"by_start_time"`.
    + opt_start_time: String
    // Replay policy: `"instant"` or `"original"`.
    + replay_policy: String
}
```

### ConsumerConfig

Configuration for creating a JetStream pull or push consumer.

#### ack_policy

Acknowledgement policy: `"explicit"`, `"none"`, or `"all"`.

#### ack_wait

Acknowledgement wait duration in nanoseconds (`0` uses server default).

#### deliver_group

Optional queue group for push consumer load-balancing.

#### deliver_policy

Delivery policy: `"all"`, `"last"`, `"new"`, `"by_start_sequence"`, `"by_start_time"`, or `"last_per_subject"`.

#### deliver_subject

Delivery subject for push consumers; leave empty for pull consumers.

#### description

Optional description.

#### durable_name

Durable consumer name (persisted across disconnects).

#### filter_subject

Optional subject filter for this consumer.

#### filter_subjects

Optional multi-subject filters (NATS 2.10+).

#### headers_only

Deliver headers only without message payload.

#### idle_heartbeat

Idle heartbeat interval in nanoseconds for push consumers (`0` = disabled).

#### inactive_threshold

Inactivity duration in nanoseconds before an ephemeral consumer is removed.

#### max_ack_pending

Maximum unacknowledged messages in flight (`0` uses server default).

#### max_deliver

Maximum redelivery attempts (`0` uses server default, `-1` = unlimited).

#### max_waiting

Maximum waiting pull requests (`0` uses server default).

#### name

Consumer name (for ephemeral or durable named consumers).

#### opt_start_seq

Starting stream sequence when `deliver_policy` is `"by_start_sequence"`.

#### opt_start_time

Starting RFC3339 timestamp when `deliver_policy` is `"by_start_time"`.

#### replay_policy

Replay policy: `"instant"` or `"original"`.

```js
// Runtime metadata and state of a JetStream consumer.
+ class ConsumerInfo {
    + ack_floor: ConsumerSequenceInfo
    + config: ConsumerConfig
    + created: String
    + delivered: ConsumerSequenceInfo
    + name: String
    + num_ack_pending: int
    + num_pending: uint
    + num_redelivered: int
    + num_waiting: int
    + stream_name: String
}
```

### ConsumerInfo

Runtime metadata and state of a JetStream consumer.

```js
// Sequence cursor pair in `ConsumerInfo`.
+ class ConsumerSequenceInfo {
    + consumer_seq: uint
    + stream_seq: uint
}
```

### ConsumerSequenceInfo

Sequence cursor pair in `ConsumerInfo`.

```js
// Thrown by every operation of this package.
+ union Error {
    connect(String)
    tls(String)
    auth(String)
    protocol(String)
    server(String)
    invalid_subject(String)
    timeout(String)
    closed(String)

    // Returns the error description carried by any variant.
    + get message: String
    + fn to_string() String
}
```

### Error

Thrown by every operation of this package.

- `connect(message)`: the TCP connection could not be opened, the URL was invalid, or reading/writing failed.
- `tls(message)`: the TLS handshake failed, or its settings could not be used.
- `auth(message)`: the server rejected the credentials or authorization failed.
- `protocol(message)`: the server sent unexpected wire bytes, or a message exceeded `max_payload`.
- `server(message)`: the server replied with a `-ERR` message.
- `invalid_subject(message)`: a subject, reply subject, or queue group was invalid.
- `timeout(message)`: `flush`, `next`, or `request` did not complete in time.
- `closed(message)`: the client or subscription is closed.

#### message

Returns the error description carried by any variant.

```js
// Multi-value NATS/1.0 header container preserving duplicate keys.
+ class Headers {
    // Underlying map from header key to all values in wire order.
    + entries: Map[Array[String]]

    // Appends `value` for `key`, preserving any existing values for `key`.
    + fn add(key: String, value: String) void
    // Removes all headers.
    + fn clear() void
    // Creates a `Headers` container copied from a single-value `Map[String]`.
    + static fn from_map(map: Map[String]) Headers
    // Returns the first value for `key`, or null when absent.
    + fn get(key: String) ?String
    // Returns whether `key` has at least one value.
    + fn has(key: String) bool
    // Returns true when no header keys are set.
    + fn is_empty() bool
    // Number of distinct header keys.
    + get length: uint
    // Creates an empty `Headers` container.
    + static fn new() Headers
    // Removes all values for `key`.
    + fn remove(key: String) void
    // Replaces any existing values for `key` with a single `value`.
    + fn set(key: String, value: String) void
    // Converts to a single-value `Map[String]` containing the first value per key.
    + fn to_map() Map[String]
    // Returns all values for `key`, or an empty array when absent.
    + fn values(key: String) Array[String]
}
```

### Headers

Multi-value NATS/1.0 header container preserving duplicate keys.

Use `Headers` when sending or inspecting multiple values for the same header key
(for example in JetStream or distributed tracing). Single-value `Map[String]` APIs
remain supported alongside `Headers`.

#### entries

Underlying map from header key to all values in wire order.

#### add

Appends `value` for `key`, preserving any existing values for `key`.

#### clear

Removes all headers.

#### from_map

Creates a `Headers` container copied from a single-value `Map[String]`.

#### get

Returns the first value for `key`, or null when absent.

#### has

Returns whether `key` has at least one value.

#### is_empty

Returns true when no header keys are set.

#### length

Number of distinct header keys.

#### new

Creates an empty `Headers` container.

#### remove

Removes all values for `key`.

#### set

Replaces any existing values for `key` with a single `value`.

#### to_map

Converts to a single-value `Map[String]` containing the first value per key.

#### values

Returns all values for `key`, or an empty array when absent.

```js
// JetStream API client operating over a connected NATS `Client` (`$JS.API.*`).
+ class JetStream {
    // JetStream API subject prefix (e.g. `"$JS.API"` or `"$JS.<domain>.API"`).
    + api_prefix: String
    // Underlying NATS client connection.
    + client: Client
    // Most recent structured JetStream API error received, if any.
    ~ last_api_error: ?JsApiError
    // Default request timeout in milliseconds.
    + timeout_ms: uint

    // Queries account-level JetStream usage and limits (`$JS.API.INFO`).
    + fn account_info(timeout_ms: uint (0)) JsAccountInfo !Error
    // Retrieves metadata and state for `consumer` on `stream`.
    + fn consumer_info(stream: String, consumer: String) ConsumerInfo !Error
    // Creates or updates a consumer on `stream`.
    + fn create_consumer(stream: String, config: ConsumerConfig) ConsumerInfo !Error
    // Creates a new JetStream Key-Value bucket backed by stream `KV_<bucket>`.
    + fn create_kv(config: KvConfig) KeyValue !Error
    // Creates a pull consumer on `stream` with `config` and returns a `JsPullSubscription`.
    + fn create_pull_consumer(stream: String, config: ConsumerConfig) JsPullSubscription !Error
    // Creates a new JetStream stream (`$JS.API.STREAM.CREATE.<name>`).
    + fn create_stream(config: StreamConfig) StreamInfo !Error
    // Deletes `consumer` on `stream`.
    + fn delete_consumer(stream: String, consumer: String) bool !Error
    // Deletes a JetStream Key-Value bucket and its backing stream `KV_<bucket>`.
    + fn delete_kv(bucket: String) bool !Error
    // Deletes a stored message by sequence number (`$JS.API.STREAM.MSG.DELETE.<stream>`).
    + fn delete_msg(stream: String, seq: uint, erase: bool (true)) bool !Error
    // Deletes a JetStream stream by `name` (`$JS.API.STREAM.DELETE.<name>`).
    + fn delete_stream(name: String) bool !Error
    // Fetches the latest stored message for `subject` in `stream` (`$JS.API.STREAM.MSG.GET.<stream>`).
    + fn get_last_msg(stream: String, subject: String) JsStoredMessage !Error
    // Fetches a stored message by stream sequence number (`$JS.API.STREAM.MSG.GET.<stream>`).
    + fn get_msg(stream: String, seq: uint) JsStoredMessage !Error
    // Opens an existing JetStream Key-Value bucket by name.
    + fn kv(bucket: String) KeyValue !Error
    // Lists all consumers on `stream`, handling pagination automatically.
    + fn list_consumers(stream: String) Array[ConsumerInfo] !Error
    // Lists stream names (optionally filtered by matching `subject`), handling pagination automatically.
    + fn list_stream_names(subject: String ("")) Array[String] !Error
    // Lists all streams (optionally filtered by matching `subject`), handling pagination automatically.
    + fn list_streams(subject: String ("")) Array[StreamInfo] !Error
    // Creates a `JetStream` context bound to `client` with optional `options`.
    + static fn new(client: Client, options: ?JsOptions (null)) JetStream
    // Publishes `payload` to JetStream `subject` and waits for a `PubAck`.
    + fn publish(subject: String, payload: String, options: ?JsPublishOptions (null)) PubAck !Error
    // Zero-copy variant of `publish` accepting a raw byte slice `payload` and returning a `PubAck`.
    + fn publish_bytes(subject: String, payload: local &[u8], options: ?JsPublishOptions (null)) PubAck !Error
    // Binds a `JsPullSubscription` handle to an existing pull `consumer` on `stream`.
    + fn pull_subscribe(stream: String, consumer: String) JsPullSubscription !Error
    // Purges messages from stream `name`, returning the number of messages purged.
    + fn purge_stream(name: String, filter: String (""), seq: uint (0), keep: uint (0)) uint !Error
    // Creates a push consumer for `subject` (with optional `durable`, `queue`, and `stream`) and returns a `JsPushSubscription`.
    + fn push_subscribe(subject: String, durable: String (""), queue: String (""), stream: String ("")) JsPushSubscription !Error
    // Creates a push consumer on `stream` using `config` (auto-assigning an inbox `deliver_subject` if empty) and subscribes before consumer creation so no messages are missed.
    + fn push_subscribe_with(stream: String, config: ConsumerConfig) JsPushSubscription !Error
    // Retrieves metadata and live state for stream `name` (`$JS.API.STREAM.INFO.<name>`).
    + fn stream_info(name: String) StreamInfo !Error
    // Updates an existing JetStream stream (`$JS.API.STREAM.UPDATE.<name>`).
    + fn update_stream(config: StreamConfig) StreamInfo !Error
}
```

### JetStream

JetStream API client operating over a connected NATS `Client` (`$JS.API.*`).

#### api_prefix

JetStream API subject prefix (e.g. `"$JS.API"` or `"$JS.<domain>.API"`).

#### client

Underlying NATS client connection.

#### last_api_error

Most recent structured JetStream API error received, if any.

#### timeout_ms

Default request timeout in milliseconds.

#### account_info

Queries account-level JetStream usage and limits (`$JS.API.INFO`).

#### consumer_info

Retrieves metadata and state for `consumer` on `stream`.

#### create_consumer

Creates or updates a consumer on `stream`.

#### create_kv

Creates a new JetStream Key-Value bucket backed by stream `KV_<bucket>`.

#### create_pull_consumer

Creates a pull consumer on `stream` with `config` and returns a `JsPullSubscription`.

#### create_stream

Creates a new JetStream stream (`$JS.API.STREAM.CREATE.<name>`).

#### delete_consumer

Deletes `consumer` on `stream`.

#### delete_kv

Deletes a JetStream Key-Value bucket and its backing stream `KV_<bucket>`.

#### delete_msg

Deletes a stored message by sequence number (`$JS.API.STREAM.MSG.DELETE.<stream>`).

#### delete_stream

Deletes a JetStream stream by `name` (`$JS.API.STREAM.DELETE.<name>`).

#### get_last_msg

Fetches the latest stored message for `subject` in `stream` (`$JS.API.STREAM.MSG.GET.<stream>`).

#### get_msg

Fetches a stored message by stream sequence number (`$JS.API.STREAM.MSG.GET.<stream>`).

#### kv

Opens an existing JetStream Key-Value bucket by name.

#### list_consumers

Lists all consumers on `stream`, handling pagination automatically.

#### list_stream_names

Lists stream names (optionally filtered by matching `subject`), handling pagination automatically.

#### list_streams

Lists all streams (optionally filtered by matching `subject`), handling pagination automatically.

#### new

Creates a `JetStream` context bound to `client` with optional `options`.

#### publish

Publishes `payload` to JetStream `subject` and waits for a `PubAck`.

#### publish_bytes

Zero-copy variant of `publish` accepting a raw byte slice `payload` and returning a `PubAck`.

#### pull_subscribe

Binds a `JsPullSubscription` handle to an existing pull `consumer` on `stream`.

#### purge_stream

Purges messages from stream `name`, returning the number of messages purged.

Optionally limits purging to a subject `filter`, up to `seq`, or keeping `keep` tail messages.

#### push_subscribe

Creates a push consumer for `subject` (with optional `durable`, `queue`, and `stream`)
and returns a `JsPushSubscription`.

When `stream` is empty, resolves the stream matching `subject` via `list_stream_names`.

#### push_subscribe_with

Creates a push consumer on `stream` using `config` (auto-assigning an inbox `deliver_subject`
if empty) and subscribes before consumer creation so no messages are missed.

#### stream_info

Retrieves metadata and live state for stream `name` (`$JS.API.STREAM.INFO.<name>`).

#### update_stream

Updates an existing JetStream stream (`$JS.API.STREAM.UPDATE.<name>`).

```js
// Account-level JetStream usage and limits returned by `JetStream.account_info`.
+ class JsAccountInfo {
    + consumers: uint
    + domain: String
    + limits: JsAccountLimits
    + memory: uint
    + storage: uint
    + streams: uint
}
```

### JsAccountInfo

Account-level JetStream usage and limits returned by `JetStream.account_info`.

```js
// Resource limits reported in `JsAccountInfo`.
+ class JsAccountLimits {
    + max_ack_pending: int
    + max_bytes_required: bool
    + max_consumers: int
    + max_memory: int
    + max_storage: int
    + max_streams: int
    + memory_max_stream_bytes: int
    + storage_max_stream_bytes: int
}
```

### JsAccountLimits

Resource limits reported in `JsAccountInfo`.

```js
// Structured error returned inside a JetStream JSON API response.
+ class JsApiError {
    // HTTP-style status code (e.g. `404`, `400`, `503`).
    + code: uint
    // Human-readable error description from the server.
    + description: String
    // NATS JetStream-specific error code (e.g. `10059` stream not found, `10071` wrong last sequence).
    + err_code: uint
}
```

### JsApiError

Structured error returned inside a JetStream JSON API response.

#### code

HTTP-style status code (e.g. `404`, `400`, `503`).

#### description

Human-readable error description from the server.

#### err_code

NATS JetStream-specific error code (e.g. `10059` stream not found, `10071` wrong last sequence).

```js
// A JetStream message with acknowledgement helpers (`ack`, `nak`, `in_progress`, `term`, `ack_sync`).
+ class JsMessage {
    // Underlying core NATS message.
    + msg: Message

    // Positively acknowledges this message (`+ACK`).
    + fn ack() void !Error
    // Positively acknowledges this message (`+ACK`) and waits for server confirmation.
    + fn ack_sync(timeout_ms: uint (5000)) void !Error
    // Returns the first header value for `name`, or null when absent.
    + fn header(name: String) ?String
    // Returns all header values for `name`, or an empty array when absent.
    + fn header_values(name: String) Array[String]
    // Single-value view of NATS/1.0 headers attached to this message.
    + get headers: Map[String]
    // Tells JetStream this message is still being processed (`+WPI`), resetting `ack_wait`.
    + fn in_progress() void !Error
    // Parses JetStream stream/consumer sequence metadata from `this.msg.reply`.
    + fn metadata() JsMetadata !Error
    // Negatively acknowledges this message (`-NAK`) so the server redelivers it immediately.
    + fn nak() void !Error
    // Negatively acknowledges this message and requests redelivery after `delay_ms` milliseconds.
    + fn nak_with_delay(delay_ms: uint) void !Error
    // Raw message payload bytes.
    + get payload: String
    // Reply subject (typically `$JS.ACK.*`).
    + get reply: String
    // Subject the message was published to.
    + get subject: String
    // Terminates redelivery for this message permanently (`+TERM` with optional `reason`).
    + fn term(reason: String ("")) void !Error
}
```

### JsMessage

A JetStream message with acknowledgement helpers (`ack`, `nak`, `in_progress`, `term`, `ack_sync`).

#### msg

Underlying core NATS message.

#### ack

Positively acknowledges this message (`+ACK`).

#### ack_sync

Positively acknowledges this message (`+ACK`) and waits for server confirmation.

#### header

Returns the first header value for `name`, or null when absent.

#### header_values

Returns all header values for `name`, or an empty array when absent.

#### headers

Single-value view of NATS/1.0 headers attached to this message.

#### in_progress

Tells JetStream this message is still being processed (`+WPI`), resetting `ack_wait`.

#### metadata

Parses JetStream stream/consumer sequence metadata from `this.msg.reply`.

#### nak

Negatively acknowledges this message (`-NAK`) so the server redelivers it immediately.

#### nak_with_delay

Negatively acknowledges this message and requests redelivery after `delay_ms` milliseconds.

#### payload

Raw message payload bytes.

#### reply

Reply subject (typically `$JS.ACK.*`).

#### subject

Subject the message was published to.

#### term

Terminates redelivery for this message permanently (`+TERM` with optional `reason`).

```js
// Metadata parsed from a JetStream message's `$JS.ACK.*` reply subject.
+ class JsMetadata {
    + consumer: String
    + consumer_seq: uint
    + domain: String
    + num_delivered: uint
    + num_pending: uint
    + stream: String
    + stream_seq: uint
    + timestamp_ns: uint
}
```

### JsMetadata

Metadata parsed from a JetStream message's `$JS.ACK.*` reply subject.

```js
// Configuration options for creating a `JetStream` context.
+ class JsOptions {
    // Explicit JetStream API subject prefix (overrides `domain`; defaults to `$JS.API`).
    + api_prefix: String
    // Optional JetStream domain; when set, API prefix defaults to `$JS.<domain>.API`.
    + domain: String
    // Default timeout in milliseconds for JetStream API and publish requests.
    + timeout_ms: uint
}
```

### JsOptions

Configuration options for creating a `JetStream` context.

#### api_prefix

Explicit JetStream API subject prefix (overrides `domain`; defaults to `$JS.API`).

#### domain

Optional JetStream domain; when set, API prefix defaults to `$JS.<domain>.API`.

#### timeout_ms

Default timeout in milliseconds for JetStream API and publish requests.

```js
// Optional headers and preconditions for `JetStream.publish` / `publish_bytes`.
+ class JsPublishOptions {
    // Sets `Nats-Expected-Last-Msg-Id` for optimistic concurrency control.
    + expect_last_msg_id: String
    // Sets `Nats-Expected-Last-Sequence` (`0` asserts the stream is empty).
    + expect_last_seq: ?uint
    // Sets `Nats-Expected-Last-Subject-Sequence` (`0` asserts the subject has no messages).
    + expect_last_subject_seq: ?uint
    // Sets `Nats-Expected-Stream` to reject publishing into an unexpected stream.
    + expect_stream: String
    // Optional additional NATS/1.0 headers attached to the published message.
    + headers: ?Headers
    // Sets `Nats-Msg-Id` for server-side publish deduplication.
    + msg_id: String
    // Optional timeout override in milliseconds (`0` uses `JetStream.timeout_ms`).
    + timeout_ms: uint
}
```

### JsPublishOptions

Optional headers and preconditions for `JetStream.publish` / `publish_bytes`.

#### expect_last_msg_id

Sets `Nats-Expected-Last-Msg-Id` for optimistic concurrency control.

#### expect_last_seq

Sets `Nats-Expected-Last-Sequence` (`0` asserts the stream is empty).

#### expect_last_subject_seq

Sets `Nats-Expected-Last-Subject-Sequence` (`0` asserts the subject has no messages).

#### expect_stream

Sets `Nats-Expected-Stream` to reject publishing into an unexpected stream.

#### headers

Optional additional NATS/1.0 headers attached to the published message.

#### msg_id

Sets `Nats-Msg-Id` for server-side publish deduplication.

#### timeout_ms

Optional timeout override in milliseconds (`0` uses `JetStream.timeout_ms`).

```js
// A pull-based JetStream consumer handle for batch fetching messages on demand.
+ class JsPullSubscription {
    // Consumer name on `stream`.
    + consumer: String
    // Stream name this pull consumer reads from.
    + stream: String

    // Closes this pull subscription handle.
    + fn close() void
    // Fetches up to `batch` messages from the pull consumer.
    + fn fetch(batch: uint, timeout_ms: uint (5000), no_wait: bool (false), cancel: ?CancelToken (null)) Array[JsMessage] !Error
    // Fetches a single message from the pull consumer, throwing `timeout` if none arrives.
    + fn fetch_next(timeout_ms: uint (5000), cancel: ?CancelToken (null)) JsMessage !Error
}
```

### JsPullSubscription

A pull-based JetStream consumer handle for batch fetching messages on demand.

#### consumer

Consumer name on `stream`.

#### stream

Stream name this pull consumer reads from.

#### close

Closes this pull subscription handle.

#### fetch

Fetches up to `batch` messages from the pull consumer.

When `no_wait` is true, returns immediately with whatever messages are currently
available (possibly empty) instead of waiting up to `timeout_ms`.

#### fetch_next

Fetches a single message from the pull consumer, throwing `timeout` if none arrives.

```js
// A push-based JetStream consumer subscription.
+ class JsPushSubscription {
    // Consumer name on `stream`.
    + consumer: String
    // Consumer metadata returned when the consumer was created.
    + consumer_info: ConsumerInfo
    // Stream name this consumer reads from.
    + stream: String
    // Underlying core NATS subscription receiving pushed messages.
    + sub: Subscription

    // Gracefully drains the underlying push subscription.
    + fn drain(timeout_ms: uint (5000)) void !Error
    // Waits for and returns the next JetStream message (skipping `100` Idle Heartbeats).
    + fn next(timeout_ms: uint (0), cancel: ?CancelToken (null)) JsMessage !Error
    // Returns the next buffered JetStream message without waiting, or null when empty.
    + fn try_next() ?JsMessage !Error
    // Immediately unsubscribes the underlying push subscription.
    + fn unsubscribe() void !Error
}
```

### JsPushSubscription

A push-based JetStream consumer subscription.

#### consumer

Consumer name on `stream`.

#### consumer_info

Consumer metadata returned when the consumer was created.

#### stream

Stream name this consumer reads from.

#### sub

Underlying core NATS subscription receiving pushed messages.

#### drain

Gracefully drains the underlying push subscription.

#### next

Waits for and returns the next JetStream message (skipping `100` Idle Heartbeats).

#### try_next

Returns the next buffered JetStream message without waiting, or null when empty.

#### unsubscribe

Immediately unsubscribes the underlying push subscription.

```js
// A stored message fetched directly from a stream via `get_msg` or `get_last_msg`.
+ class JsStoredMessage {
    + all_headers: Map[Array[String]]
    + data: String
    + headers: Map[String]
    + seq: uint
    + subject: String
    + time: String

    // Returns the first header value for `name`, or null when absent.
    + fn header(name: String) ?String
    // Returns all header values for `name` (in wire order), or an empty array when absent.
    + fn header_values(name: String) Array[String]
}
```

### JsStoredMessage

A stored message fetched directly from a stream via `get_msg` or `get_last_msg`.

#### header

Returns the first header value for `name`, or null when absent.

#### header_values

Returns all header values for `name` (in wire order), or an empty array when absent.

```js
// JetStream Key-Value bucket backed by a NATS stream (`KV_<bucket>` / `$KV.<bucket>.*`).
+ class KeyValue {
    // Bucket name.
    + bucket: String
    // Underlying JetStream stream name (`KV_<bucket>`).
    + stream: String

    // Atomically creates `key` only if it does not currently exist (or was previously deleted/purged).
    + fn create(key: String, value: local &[u8]) uint !Error
    // Marks `key` as deleted by appending a `DEL` tombstone (retaining prior history).
    + fn delete(key: String, last_revision: ?uint (null)) void !Error
    // Returns the latest live `KvEntry` for `key`.
    + fn get(key: String) KvEntry !Error
    // Returns a specific historical `revision` of `key`.
    + fn get_revision(key: String, revision: uint) KvEntry !Error
    // Returns all stored revisions for `key` in chronological order (including `delete`/`purge` tombstones).
    + fn history(key: String, timeout_ms: uint (5000)) Array[KvEntry] !Error
    // Returns all active (non-deleted, non-purged) keys matching `filter` (default `">"`).
    + fn keys(filter: String (">"), timeout_ms: uint (5000)) Array[String] !Error
    // Purges all historical revisions for `key` and writes a `PURGE` rollup tombstone.
    + fn purge(key: String, last_revision: ?uint (null)) void !Error
    // Stores `value` under `key` and returns the new revision number.
    + fn put(key: String, value: String) uint !Error
    // Zero-copy variant of `put` accepting a raw byte slice `value`, returning the new revision number.
    + fn put_bytes(key: String, value: local &[u8]) uint !Error
    // Returns current bucket statistics and underlying `StreamInfo`.
    + fn status() KvStatus !Error
    // Optimistically updates `key` only if its current revision equals `last_revision`.
    + fn update(key: String, value: local &[u8], last_revision: uint) uint !Error
    // Starts watching live changes matching `pattern` (supporting `*` and `>` wildcards).
    + fn watch(pattern: String (">"), include_history: bool (false), ignore_deletes: bool (false), updates_only: bool (false)) KvWatcher !Error
}
```

### KeyValue

JetStream Key-Value bucket backed by a NATS stream (`KV_<bucket>` / `$KV.<bucket>.*`).

#### bucket

Bucket name.

#### stream

Underlying JetStream stream name (`KV_<bucket>`).

#### create

Atomically creates `key` only if it does not currently exist (or was previously deleted/purged).

Returns the new revision number, or throws `server` if `key` already has a live value.

#### delete

Marks `key` as deleted by appending a `DEL` tombstone (retaining prior history).

#### get

Returns the latest live `KvEntry` for `key`.

Throws `server` if the key does not exist or its latest revision is a delete/purge tombstone.

#### get_revision

Returns a specific historical `revision` of `key`.

#### history

Returns all stored revisions for `key` in chronological order (including `delete`/`purge` tombstones).

#### keys

Returns all active (non-deleted, non-purged) keys matching `filter` (default `">"`).

#### purge

Purges all historical revisions for `key` and writes a `PURGE` rollup tombstone.

#### put

Stores `value` under `key` and returns the new revision number.

#### put_bytes

Zero-copy variant of `put` accepting a raw byte slice `value`, returning the new revision number.

#### status

Returns current bucket statistics and underlying `StreamInfo`.

#### update

Optimistically updates `key` only if its current revision equals `last_revision`.

Returns the new revision number, or throws `server` on revision mismatch.

#### watch

Starts watching live changes matching `pattern` (supporting `*` and `>` wildcards).

By default delivers the latest value for each matching key followed by live updates.
Set `include_history: true` to replay all stored revisions, `updates_only: true` to
only receive future updates, or `ignore_deletes: true` to skip delete/purge tombstones.

```js
// Configuration for creating a JetStream Key-Value bucket (`KV_<bucket>`).
+ class KvConfig {
    // Bucket name (`[a-zA-Z0-9_-]+`).
    + bucket: String
    // Optional human-readable description.
    + description: String
    // Number of historical revisions kept per key (`1..=64`).
    + history: uint
    // Maximum total bucket size in bytes (`-1` = unlimited).
    + max_bytes: int
    // Maximum size of a single value in bytes (`-1` = unlimited).
    + max_value_size: int
    // Number of stream replicas.
    + replicas: uint
    // Storage backend: `"file"` or `"memory"`.
    + storage: String
    // Key time-to-live in milliseconds (`0` = no expiry).
    + ttl_ms: uint
}
```

### KvConfig

Configuration for creating a JetStream Key-Value bucket (`KV_<bucket>`).

#### bucket

Bucket name (`[a-zA-Z0-9_-]+`).

#### description

Optional human-readable description.

#### history

Number of historical revisions kept per key (`1..=64`).

#### max_bytes

Maximum total bucket size in bytes (`-1` = unlimited).

#### max_value_size

Maximum size of a single value in bytes (`-1` = unlimited).

#### replicas

Number of stream replicas.

#### storage

Storage backend: `"file"` or `"memory"`.

#### ttl_ms

Key time-to-live in milliseconds (`0` = no expiry).

```js
// A key-value entry returned by `KeyValue.get`, `history`, or `KvWatcher.next`.
+ class KvEntry {
    // Bucket name.
    + bucket: String
    // Creation timestamp in nanoseconds since Unix epoch (when available).
    + created_ns: uint
    // Number of remaining pending updates in a `watch` / `history` sequence.
    + delta: uint
    // Key name (without the `$KV.<bucket>.` subject prefix).
    + key: String
    // Operation recorded for this revision (`put`, `delete`, or `purge`).
    + operation: KvOperation
    // Monotonically increasing stream sequence number for this revision.
    + revision: uint
    // Raw value bytes (empty for `delete` and `purge` tombstones).
    + value: String
}
```

### KvEntry

A key-value entry returned by `KeyValue.get`, `history`, or `KvWatcher.next`.

#### bucket

Bucket name.

#### created_ns

Creation timestamp in nanoseconds since Unix epoch (when available).

#### delta

Number of remaining pending updates in a `watch` / `history` sequence.

#### key

Key name (without the `$KV.<bucket>.` subject prefix).

#### operation

Operation recorded for this revision (`put`, `delete`, or `purge`).

#### revision

Monotonically increasing stream sequence number for this revision.

#### value

Raw value bytes (empty for `delete` and `purge` tombstones).

```js
// Runtime status and limits for a `KeyValue` bucket.
+ class KvStatus {
    + bucket: String
    + bytes: uint
    + history: uint
    + stream_info: StreamInfo
    + ttl_ms: uint
    + values: uint
}
```

### KvStatus

Runtime status and limits for a `KeyValue` bucket.

```js
// Live watcher over key updates in a `KeyValue` bucket.
+ class KvWatcher {
    // Bucket being watched.
    + bucket: String

    // Waits for and returns the next matching `KvEntry`.
    + fn next(timeout_ms: uint (0), cancel: ?CancelToken (null)) KvEntry !Error
    // Stops watching, unsubscribes, and deletes the ephemeral backing consumer.
    + fn stop() void !Error
    // Returns the next buffered `KvEntry` without waiting, or null when empty.
    + fn try_next() ?KvEntry !Error
}
```

### KvWatcher

Live watcher over key updates in a `KeyValue` bucket.

#### bucket

Bucket being watched.

#### next

Waits for and returns the next matching `KvEntry`.

#### stop

Stops watching, unsubscribes, and deletes the ephemeral backing consumer.

#### try_next

Returns the next buffered `KvEntry` without waiting, or null when empty.

```js
// A message received from a NATS subscription or request reply, or constructed for `publish_msg`/`request_msg`.
+ class Message {
    // Multi-value NATS/1.0 headers preserving duplicate keys in wire order.
    + all_headers: Map[Array[String]]
    // Single-value view of NATS/1.0 headers attached to the message (empty for plain `MSG` frames).
    + headers: Map[String]
    // Message payload bytes.
    + payload: String
    // Optional reply subject for request/reply; empty when absent.
    + reply: String
    // Subscription identifier that received this message.
    + sid: uint
    // Optional status code from the NATS/1.0 header line (for example `"503"` or `"100"`), or `""`.
    + status: String
    // Optional status description text from the NATS/1.0 header line (for example `"No Responders"` or `"Idle Heartbeat"`), or `""`.
    + status_description: String
    // Subject the message was published to.
    + subject: String

    // Returns the first header value for `name`, or null when absent.
    + fn header(name: String) ?String
    // Returns all header values for `name` (in wire order), or an empty array when absent.
    + fn header_values(name: String) Array[String]
    // Returns true if this is a 100 Idle Heartbeat status message.
    + fn is_idle_heartbeat() bool
    // Returns true if this is a 503 No Responders status message.
    + fn is_no_responders() bool
    // Publishes `payload` (and optional `headers`) back to `this.reply`.
    + fn respond(payload: String, headers: ?Map[String] (null)) void !Error
    // Zero-copy variant of `respond` accepting a raw byte slice `payload`.
    + fn respond_bytes(payload: local &[u8], headers: ?Map[String] (null)) void !Error
    // Publishes `payload` and multi-value `headers` back to `this.reply`.
    + fn respond_with_headers(payload: local &[u8], headers: Headers) void !Error
}
```

### Message

A message received from a NATS subscription or request reply, or constructed for `publish_msg`/`request_msg`.

#### all_headers

Multi-value NATS/1.0 headers preserving duplicate keys in wire order.

#### headers

Single-value view of NATS/1.0 headers attached to the message (empty for plain `MSG` frames).

#### payload

Message payload bytes.

#### reply

Optional reply subject for request/reply; empty when absent.

#### sid

Subscription identifier that received this message.

#### status

Optional status code from the NATS/1.0 header line (for example `"503"` or `"100"`), or `""`.

#### status_description

Optional status description text from the NATS/1.0 header line (for example `"No Responders"` or `"Idle Heartbeat"`), or `""`.

#### subject

Subject the message was published to.

#### header

Returns the first header value for `name`, or null when absent.

#### header_values

Returns all header values for `name` (in wire order), or an empty array when absent.

#### is_idle_heartbeat

Returns true if this is a 100 Idle Heartbeat status message.

#### is_no_responders

Returns true if this is a 503 No Responders status message.

#### respond

Publishes `payload` (and optional `headers`) back to `this.reply`.

Throws `invalid_subject` when the message has no reply subject, or `closed` if the
client is closed.

#### respond_bytes

Zero-copy variant of `respond` accepting a raw byte slice `payload`.

#### respond_with_headers

Publishes `payload` and multi-value `headers` back to `this.reply`.

```js
// Acknowledgement returned by the server for a JetStream publish.
+ class PubAck {
    // JetStream domain, if any.
    + domain: String
    // True if the server detected this message as a duplicate via `Nats-Msg-Id`.
    + duplicate: bool
    // Stream sequence number assigned to the message.
    + seq: uint
    // Stream that stored the published message.
    + stream: String
}
```

### PubAck

Acknowledgement returned by the server for a JetStream publish.

#### domain

JetStream domain, if any.

#### duplicate

True if the server detected this message as a duplicate via `Nats-Msg-Id`.

#### seq

Stream sequence number assigned to the message.

#### stream

Stream that stored the published message.

```js
// Server metadata received in the NATS `INFO` message.
+ class ServerInfo {
    // Whether the server requires client authentication.
    + auth_required: bool
    // Client ID assigned by the server.
    + client_id: uint
    // Client IP address as observed by the server.
    + client_ip: String
    // Cluster name advertised by the server, if clustered.
    + cluster: String
    // Additional cluster server URLs advertised by the server.
    + connect_urls: Array[String]
    // JetStream domain advertised by the server, if configured.
    + domain: String
    // Whether the server supports NATS headers (`HPUB`/`HMSG`).
    + headers: bool
    // Host reported by the server.
    + host: String
    // Whether JetStream is enabled on the server.
    + jetstream: bool
    // True when the server has entered Lame Duck Mode and will soon shut down.
    + ldm: bool
    // Maximum payload size in bytes accepted by the server.
    + max_payload: uint
    // Random challenge nonce for NKey/JWT auth, when enabled.
    + nonce: String
    // Port reported by the server.
    + port: u32
    // Protocol version advertised by the server.
    + proto: int
    // Unique identifier of the server.
    + server_id: String
    // Human-readable server name.
    + server_name: String
    // Whether TLS is available on the server.
    + tls_available: bool
    // Whether the server requires a TLS upgrade before `CONNECT`.
    + tls_required: bool
    // Whether the server requests a client certificate during TLS.
    + tls_verify: bool
    // Server software version.
    + version: String
}
```

### ServerInfo

Server metadata received in the NATS `INFO` message.

#### auth_required

Whether the server requires client authentication.

#### client_id

Client ID assigned by the server.

#### client_ip

Client IP address as observed by the server.

#### cluster

Cluster name advertised by the server, if clustered.

#### connect_urls

Additional cluster server URLs advertised by the server.

#### domain

JetStream domain advertised by the server, if configured.

#### headers

Whether the server supports NATS headers (`HPUB`/`HMSG`).

#### host

Host reported by the server.

#### jetstream

Whether JetStream is enabled on the server.

#### ldm

True when the server has entered Lame Duck Mode and will soon shut down.

#### max_payload

Maximum payload size in bytes accepted by the server.

#### nonce

Random challenge nonce for NKey/JWT auth, when enabled.

#### port

Port reported by the server.

#### proto

Protocol version advertised by the server.

#### server_id

Unique identifier of the server.

#### server_name

Human-readable server name.

#### tls_available

Whether TLS is available on the server.

#### tls_required

Whether the server requires a TLS upgrade before `CONNECT`.

#### tls_verify

Whether the server requests a client certificate during TLS.

#### version

Server software version.

```js
// Runtime traffic and lifecycle counters for a `Client`.
+ class Stats {
    // Total incoming messages dropped due to subscription slow-consumer limits.
    + dropped: uint
    // Total payload bytes received from the server.
    + in_bytes: uint
    // Total messages received from the server.
    + in_msgs: uint
    // Total payload bytes published to the server.
    + out_bytes: uint
    // Total messages published to the server.
    + out_msgs: uint
    // Number of successful automatic reconnections completed by this client.
    + reconnects: uint
}
```

### Stats

Runtime traffic and lifecycle counters for a `Client`.

#### dropped

Total incoming messages dropped due to subscription slow-consumer limits.

#### in_bytes

Total payload bytes received from the server.

#### in_msgs

Total messages received from the server.

#### out_bytes

Total payload bytes published to the server.

#### out_msgs

Total messages published to the server.

#### reconnects

Number of successful automatic reconnections completed by this client.

```js
// Configuration for creating or updating a JetStream stream.
+ class StreamConfig {
    // Whether direct read API (`$JS.API.DIRECT.GET.*`) is enabled.
    + allow_direct: bool
    // Whether `Nats-Rollup` headers are permitted on this stream.
    + allow_rollup_hdrs: bool
    // Disallow deleting individual messages.
    + deny_delete: bool
    // Disallow purging the stream.
    + deny_purge: bool
    // Optional human-readable description.
    + description: String
    // Discard policy when limits are reached: `"old"` or `"new"`.
    + discard: String
    // Deduplication tracking window in nanoseconds (`0` uses server default).
    + duplicate_window: uint
    // Maximum message age in nanoseconds (`0` = unlimited).
    + max_age: uint
    // Maximum total bytes (`-1` = unlimited).
    + max_bytes: int
    // Maximum number of consumers (`-1` = unlimited).
    + max_consumers: int
    // Maximum size of a single message in bytes (`-1` = unlimited).
    + max_msg_size: int
    // Maximum number of messages (`-1` = unlimited).
    + max_msgs: int
    // Maximum messages retained per distinct subject (`-1` = unlimited).
    + max_msgs_per_subject: int
    // Optional user-defined stream metadata.
    + metadata: Map[String]
    // Unique stream name (single token without spaces, dots, or wildcards).
    + name: String
    // Number of stream replicas in a cluster.
    + num_replicas: uint
    // Retention policy: `"limits"`, `"interest"`, or `"workqueue"`.
    + retention: String
    // Storage backend: `"file"` or `"memory"`.
    + storage: String
    // Subject patterns captured by this stream (e.g. `.{ "orders.*" }`).
    + subjects: Array[String]
}
```

### StreamConfig

Configuration for creating or updating a JetStream stream.

#### allow_direct

Whether direct read API (`$JS.API.DIRECT.GET.*`) is enabled.

#### allow_rollup_hdrs

Whether `Nats-Rollup` headers are permitted on this stream.

#### deny_delete

Disallow deleting individual messages.

#### deny_purge

Disallow purging the stream.

#### description

Optional human-readable description.

#### discard

Discard policy when limits are reached: `"old"` or `"new"`.

#### duplicate_window

Deduplication tracking window in nanoseconds (`0` uses server default).

#### max_age

Maximum message age in nanoseconds (`0` = unlimited).

#### max_bytes

Maximum total bytes (`-1` = unlimited).

#### max_consumers

Maximum number of consumers (`-1` = unlimited).

#### max_msg_size

Maximum size of a single message in bytes (`-1` = unlimited).

#### max_msgs

Maximum number of messages (`-1` = unlimited).

#### max_msgs_per_subject

Maximum messages retained per distinct subject (`-1` = unlimited).

#### metadata

Optional user-defined stream metadata.

#### name

Unique stream name (single token without spaces, dots, or wildcards).

#### num_replicas

Number of stream replicas in a cluster.

#### retention

Retention policy: `"limits"`, `"interest"`, or `"workqueue"`.

#### storage

Storage backend: `"file"` or `"memory"`.

#### subjects

Subject patterns captured by this stream (e.g. `.{ "orders.*" }`).

```js
// Metadata and state of a JetStream stream.
+ class StreamInfo {
    + config: StreamConfig
    + created: String
    + state: StreamState
}
```

### StreamInfo

Metadata and state of a JetStream stream.

```js
// Live runtime state of a JetStream stream.
+ class StreamState {
    + bytes: uint
    + consumer_count: uint
    + first_seq: uint
    + first_ts: String
    + last_seq: uint
    + last_ts: String
    + messages: uint
    + num_subjects: uint
}
```

### StreamState

Live runtime state of a JetStream stream.

```js
// An active NATS subscription backed by a coroutine-friendly channel.
+ class Subscription {
    // True once the subscription is closed or drained.
    ~ closed: bool
    // Auto-unsubscribe limit set by `unsubscribe(max_msgs)`, or 0 when unlimited.
    ~ max_msgs: uint
    // Optional queue group name; empty for a normal subscription.
    + queue: String
    // Number of messages delivered to this subscription so far.
    ~ received: uint
    // Server-assigned numeric subscription ID.
    + sid: uint
    // The subject pattern this subscription listens on.
    + subject: String

    // Unsubscribes on the server, flushes in-flight messages into this subscription's queue, and closes it cleanly so remaining buffered messages can still be read with `next`.
    + fn drain(timeout_ms: uint (5000)) void !Error
    // Returns how many incoming messages were dropped on this subscription due to slow-consumer limits.
    + fn dropped_msgs() uint
    // Waits for and returns the next message on this subscription.
    + fn next(timeout_ms: uint (0), cancel: ?CancelToken (null)) Message !Error
    // Waits for at least one message and drains up to `max` buffered messages into `out`.
    + fn next_batch(out: Array[Message], max: uint, timeout_ms: uint (0), cancel: ?CancelToken (null)) uint !Error
    // Returns how many messages are currently buffered and ready for `next`.
    + fn pending() uint
    // Returns how many payload bytes are currently buffered in this subscription's queue.
    + fn pending_bytes() uint
    // Configures slow-consumer limits for this subscription (`0` disables a limit).
    + fn set_pending_limits(max_msgs: uint, max_bytes: uint) void
    // Returns the next buffered message without waiting, or null when none is queued yet.
    + fn try_next() ?Message !Error
    // Unsubscribes from the subject.
    + fn unsubscribe(max_msgs: uint (0)) void !Error
}
```

### Subscription

An active NATS subscription backed by a coroutine-friendly channel.

Call `next` or `next_batch` to receive incoming messages, `unsubscribe` to stop receiving
(optionally after `max_msgs` messages), `set_pending_limits` to tune slow-consumer bounds,
or `drain` to process in-flight messages before closing.

#### closed

True once the subscription is closed or drained.

#### max_msgs

Auto-unsubscribe limit set by `unsubscribe(max_msgs)`, or 0 when unlimited.

#### queue

Optional queue group name; empty for a normal subscription.

#### received

Number of messages delivered to this subscription so far.

#### sid

Server-assigned numeric subscription ID.

#### subject

The subject pattern this subscription listens on.

#### drain

Unsubscribes on the server, flushes in-flight messages into this subscription's queue,
and closes it cleanly so remaining buffered messages can still be read with `next`.

#### dropped_msgs

Returns how many incoming messages were dropped on this subscription due to slow-consumer limits.

#### next

Waits for and returns the next message on this subscription.

`timeout_ms` 0 waits forever. Optionally accepts a `cancel` token to abort the wait.
Throws `timeout` when `timeout_ms` passes without a message, and `closed` once the
subscription is unsubscribed/closed and all buffered messages have been read (or when
`cancel` fires).

#### next_batch

Waits for at least one message and drains up to `max` buffered messages into `out`.

Returns the number of messages appended to `out`. Useful for high-throughput batch
consumers that amortize channel wakeups across many queued messages.

#### pending

Returns how many messages are currently buffered and ready for `next`.

#### pending_bytes

Returns how many payload bytes are currently buffered in this subscription's queue.

#### set_pending_limits

Configures slow-consumer limits for this subscription (`0` disables a limit).

Incoming messages that would exceed `max_msgs` queued messages or `max_bytes` queued
payload bytes are dropped and counted in `dropped_msgs()` and `Client.stats().dropped`.

#### try_next

Returns the next buffered message without waiting, or null when none is queued yet.

Throws `closed` once the subscription is closed and empty.

#### unsubscribe

Unsubscribes from the subject.

When `max_msgs` is 0, unsubscribes immediately and discards buffered messages. When
`max_msgs` is greater than 0, tells the server to auto-unsubscribe after `max_msgs`
total messages have been received.

```js
// TLS settings for a NATS connection.
+ class TlsOptions {
    // A directory of certificate authorities to trust instead of the system bundle.
    + ca_dir: ?String
    // A PEM file with certificate authorities to trust instead of the system bundle.
    + ca_file: ?String
    // A PEM file with the client certificate, sent when the server requests one.
    + certificate_file: ?String
    // The hostname to verify the certificate against and send as SNI; empty uses the server host.
    + host: String
    // Password for an encrypted client private key.
    + key_password: String
    // The PEM private key for `certificate_file`; null reads it from `certificate_file`.
    + private_key_file: ?String
    // Whether the server certificate is verified.
    + verify: bool
}
```

### TlsOptions

TLS settings for a NATS connection.

The defaults verify the server certificate against the system CA bundle. For a self-signed
server certificate, pass `ca_file` or set `verify: false` (which disables certificate checks).
Set `certificate_file` and `private_key_file` for mutual TLS.

#### ca_dir

A directory of certificate authorities to trust instead of the system bundle.

#### ca_file

A PEM file with certificate authorities to trust instead of the system bundle.

#### certificate_file

A PEM file with the client certificate, sent when the server requests one.

#### host

The hostname to verify the certificate against and send as SNI; empty uses the server host.

#### key_password

Password for an encrypted client private key.

#### private_key_file

The PEM private key for `certificate_file`; null reads it from `certificate_file`.

#### verify

Whether the server certificate is verified.
