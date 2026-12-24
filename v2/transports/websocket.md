# IndexMesh + WebSocket

One secure WebSocket carries IndexMesh requests in both directions, directly or through one or more reverse proxies.

## Pairing

At least one peer must accept connections. Here Bob connects to Alice, but **either peer can start a search**.

| What they exchange | Alice (listener) | Bob (dialer) |
| --- | --- | --- |
| Identity | Alice's Ed25519 public key | Bob's Ed25519 public key |
| WebSocket endpoint | `wss://alice.example/indexmesh` | Not needed |

Exchange the raw 32-byte public keys in standard Base64 with padding. Verify them through a trusted channel. Never exchange private keys. If both peers are reachable, choose one dialer. Pairing alone grants no indexer access.

## Serving the endpoint

Alice can serve `wss://alice.example/indexmesh` on her existing **TCP port 443** without forwarding another port. Expose only the WebSocket endpoint, not `/api`. Present a certificate Bob trusts for `alice.example`.

If a reverse proxy sits between Bob and Alice, configure each proxy to:

- Route `/indexmesh` to the WebSocket listener without redirects, login pages or browser challenges.
- Support the HTTP/1.1 WebSocket upgrade, including the `Upgrade` and `Connection` headers, and relay binary messages in both directions.
- Verify the upstream certificate and hostname when connecting over HTTPS.

A successful upgrade returns `101 Switching Protocols`. It does not authenticate the peer.

## Establishing the connection

The two layers of encryption authenticate different things:

1. **The endpoint.** Bob verifies the HTTPS certificate and hostname and requests an [HTTP/1.1 WebSocket upgrade](https://www.rfc-editor.org/rfc/rfc6455). Do not negotiate compression. A proxy may terminate HTTPS.
2. **The peers.** Bob starts [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) inside the WebSocket. Alice requires a client certificate. Only the peers terminate this inner connection. Proxies can see traffic timing and volume, not the requests or responses.

Carry TLS bytes in binary WebSocket messages of **at most 64 KiB each**, including during the handshake. Split larger writes. Concatenate received payloads in order, regardless of TLS record boundaries. Reject text and oversized messages. This profile limits each complete message across all its frames, not the entire response.

### Verifying the peer

Each peer presents a valid self-signed X.509 certificate for its Ed25519 key, usable for client and server authentication. Both peers must:

- Verify proof of private key possession and compare the certificate's raw public key, not its fingerprint or name. Bob must match Alice's specific key. Alice must match a key authorized for IndexMesh.
- Negotiate exactly `indexmesh/2` inside TLS using [Application-Layer Protocol Negotiation](https://www.rfc-editor.org/rfc/rfc7301). This binds the connection to IndexMesh, not to Basic or Extended. The outer hostname and path cannot substitute for this check.

Disable inner session resumption and early data. Close the connection if any check fails. Renewing a certificate preserves identity; changing the key requires new authorization.

## Exchanging requests

After authentication, run [Yamux version 0](https://github.com/hashicorp/yamux/blob/master/spec.md) inside TLS. Either peer can open independent streams while other requests are in progress.

| Peer | Yamux role | Streams it opens |
| --- | --- | --- |
| Bob (dialer) | Client | Odd numbers starting at 1 |
| Alice (listener) | Server | Even numbers starting at 2 |

Each stream carries one [HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) exchange. The opener sends the request with `Host: peer.invalid`. The other peer replies on that stream using `Content-Length` or chunked transfer encoding. Close the stream after the response, not the shared connection.

```mermaid
sequenceDiagram
    participant A as Alice (listener)
    participant B as Bob (dialer)
    B->>A: Open WebSocket
    Note over A,B: Both peers complete mutual TLS
    A->>B: Stream 2: GET /api?t=indexers
    B->>A: Stream 1: GET /api?t=caps
    B-->>A: Stream 2: 200 OK, indexer list (XML)
    A-->>B: Stream 1: 200 OK, capabilities (XML)
```

Alice uses Extended to list Bob's indexers while Bob uses Basic to check Alice's feed.

### Downloads

The only valid download origin is `https://peer.invalid`. It means **the authenticated peer that returned the result**. Never resolve this name. For example, `https://peer.invalid/api?t=get&id=abc123` becomes this request on a new stream to that peer:

```http
GET /api?t=get&id=abc123 HTTP/1.1
Host: peer.invalid
```

The provider returns the NZB bytes or an IndexMesh error. Extended requests also carry the original `indexer` UUID. Never open a separate connection to a download URL.

## Connection lifecycle

**Health.** Both peers periodically send a Yamux Ping on stream 0 inside TLS and acknowledge incoming pings with the same value. Close the connection on a missed reply deadline. An outer WebSocket Pong alone cannot confirm end-to-end health.

**Limits.** Bound pending connections and handshake time. Limit concurrent streams and buffered bytes per authenticated peer. Refuse excess work. If a stream was already accepted, return `503` with code `900` when possible.

**Cancellation.** On timeout or cancellation, close or reset only the affected stream. Stop local work, unblock pending reads and writes, and release resources within a bounded time. Do the same on receiving a reset. A close (`FIN`) ends only one direction and does not confirm remote cancellation. An immediate reset (`RST`) is not required.

**Reconnect.** Proxies may close idle connections or restart. Fail incomplete exchanges, including truncated downloads. Never replay requests automatically. After a transient failure, the dialer retries with exponential backoff and jitter. Repeat both handshakes. Stop retrying identity or protocol mismatches until corrected.

**Duplicates and revocation.** The dialer makes one attempt at a time. Replace the old connection only when the same peer successfully authenticates a new one. Revocation immediately closes all sessions and cancels pending attempts for that key.

### Recommended defaults

These are local recommendations, not protocol requirements.

| Setting | Starting point |
| --- | --- |
| Setup | 30 seconds to connect and upgrade, then 15 seconds for inner TLS |
| Health | Ping every 25 seconds; allow 15 seconds for a reply |
| Requests | 30 seconds per query. For downloads, allow 60 seconds without progress and 5 minutes overall. |
| Concurrent inbound streams | 16 per peer |
| Reconnect delay | Randomly wait 0–1 second. Double the upper bound after each failure up to 60 seconds. Reset after a minute of healthy traffic. |

Keep the ping interval plus the reply deadline below the shortest idle or read timeout along the route. Some proxies count only traffic from the upstream server. With the defaults above, allow more than 40 seconds between reads.
