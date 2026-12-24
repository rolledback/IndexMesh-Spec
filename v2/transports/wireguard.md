# IndexMesh + WireGuard

[WireGuard](https://www.wireguard.com/) authenticates both peers and carries IndexMesh requests over a direct, encrypted tunnel.

## Pairing

Exchange and verify the following information through a trusted channel. Never exchange private keys.

| Field | Alice (reachable) | Bob (outbound only) |
| --- | --- | --- |
| WireGuard public key | Alice's Base64 public key | Bob's Base64 public key |
| Private tunnel address | `10.20.0.1` | `10.20.0.2` |
| IndexMesh application port (TCP) | `9698` | `80` |
| WireGuard endpoint (UDP) | `alice.example:51820` | Not needed |

The addresses and ports are examples. Each peer needs a distinct private IPv4 tunnel address. At least one peer must have a reachable WireGuard endpoint. Only the WireGuard endpoint needs to be reachable outside the tunnel.

## Connection and identity

Bind each remote public key to its exclusive tunnel address using a single `/32` allowed address. Alice assigns `10.20.0.2/32` to Bob's key; Bob assigns `10.20.0.1/32` to Alice's. Accept requests only from the authenticated tunnel, never from a matching address on another interface.

If only Alice is reachable, Bob initiates the connection. Alice learns Bob's endpoint from authenticated traffic. If both are reachable, either can initiate. A [persistent keepalive](https://www.wireguard.com/quickstart/#nat-and-firewall-traversal-persistence) of 25 seconds is recommended on the outbound-only side to keep the route open. It does not confirm that IndexMesh is responding.

Either peer can now make requests. The public key bound to the authenticated source address identifies the caller. The destination tunnel address and TCP port inside the encrypted packet must be reserved for IndexMesh. Do not rely on a request header or public address to identify the peer or application.

If applications share an identity, isolate their endpoints and authorize access independently. If that isolation is not possible, use separate keys. On revocation, immediately close the peer's IndexMesh connections, cancel its requests and remove its access to this endpoint.

## Requests and downloads

Send HTTP requests inside the tunnel to the provider's tunnel address and application port. For example, if Alice offers Basic and Bob offers Extended:

```http
GET http://10.20.0.1:9698/api?t=caps
```

Bob asks Alice for her combined feed's capabilities. In the opposite direction, Alice can discover the indexers Bob shares with her:

```http
GET http://10.20.0.2/api?t=indexers
```

The download origin is `http://<provider-tunnel-address>:<application-port>`. For Bob, `http://10.20.0.2` and `http://10.20.0.2:80` are equivalent. Only port 80 may be omitted. Construct requests from the agreed address and port. Never follow redirects or fall back to a route outside the tunnel.
