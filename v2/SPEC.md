# IndexMesh Protocol

An **indexer** is a searchable catalog of Usenet releases. IndexMesh lets one peer (the **requester**) search indexers shared by another (the **provider**). Each match includes a link to an NZB file that describes where to find the release on Usenet.

## Before the first request

Peers agree on how to reach each other. Every transport must **mutually authenticate the peers and protect confidentiality and integrity end to end**, even through a proxy. Bind each exchange to a unique peer identity and to IndexMesh.

Applications may reuse an identity. Each must verify that the exchange is for its protocol and authorize peers independently. Sharing a private key lets any holder impersonate that identity across applications. Use separate keys when that risk is unacceptable.

Peers also agree in advance, **separately for each direction**, on Basic, Extended or both. For example, Alice can search Bob's individual indexers while Bob can search only Alice's combined feed. Sharing can also be one-way.

| Mode | What the requester can search | How to ask |
|---|---|---|
| Basic | One combined feed of shared indexers | Use existing Newznab requests without `indexer`. |
| Extended | One shared indexer at a time | Discover its identifier, then include `indexer` in each request for it. |

Neither mode requires the other. If both are agreed, the requester chooses per request. There is no automatic negotiation or fallback.

**Nothing is shared by default.** Check access on every request. A provider may share only its own indexers. It must not forward requests or re-share another peer's indexers.

Revocation is immediate. Cancel affected requests and transfers, invalidate their download tokens and exclude revoked sources from subsequent pages. Revoking a peer also ends all its IndexMesh sessions. Cached results never grant access.

## Requests and responses

IndexMesh uses [Newznab](https://newznab.readthedocs.io/en/latest/misc/api.html) query parameters. `t` selects the operation. IndexMesh adds `t=indexers` for discovery and `indexer` for selection.

Accept only **`GET` requests with no body and the exact path `/api`**. Match the path before decoding or normalization. Require one `t` naming a defined operation. Allow only the parameters listed for that operation and mode, each at most once. Reject invalid requests before contacting any indexer; never redirect or forward them.

Success returns `200 OK` with UTF-8 XML, except `t=get`, which returns the NZB file.

The examples follow one Extended search from discovery to download. **Basic skips discovery** and omits `indexer` throughout.

### 1. Discover indexers (Extended only)

```http
GET /api?t=indexers
```

The provider returns one `<indexer>` per indexer currently shared with the requester, or `<indexers/>` if none are shared. An empty catalog does not change the agreed modes.

```xml
<indexers>
  <indexer id="34ce204d-5a47-479a-b1e7-871c7cc1ae36" name="NZBGeek"/>
  <indexer id="1d8e2ff3-4ca9-4af1-8632-e40e3303ade2" name="DrunkenSlug"/>
</indexers>
```

`name` is a display label. `id` is a UUID assigned by the provider. It survives renames and restarts and must never be reassigned to another indexer. The same UUID from a different provider identifies a different source.

### 2. Check capabilities

```http
GET /api?t=caps
GET /api?t=caps&indexer=34ce204d-5a47-479a-b1e7-871c7cc1ae36
```

The first request describes the Basic feed. The second describes only NZBGeek. Each returns a Newznab `<caps>` document listing supported searches, filters, categories and page limits. For NZBGeek, that might look like this:

```xml
<caps>
  <server version="1.0" title="NZBGeek"/>
  <limits default="100" max="100"/>
  <searching>
    <search available="yes" supportedParams="q,cat"/>
    <tv-search available="yes" supportedParams="q,cat,season,ep"/>
  </searching>
  <categories><category id="5000" name="TV"/></categories>
</caps>
```

### 3. Search

For example, `GET /api?t=search&q=Example` searches the Basic feed. To find a specific episode on NZBGeek alone:

```http
GET /api?t=tvsearch&indexer=34ce204d-5a47-479a-b1e7-871c7cc1ae36&q=Example&season=1&ep=2
```

Successful searches return a Newznab RSS feed. Each `<item>` gives the release title, publication date, size in bytes and download link. An empty page is a `<channel>` with no items. Here `https://peer.example` stands for the provider's download origin as defined by the transport.

```xml
<rss version="2.0" xmlns:newznab="http://www.newznab.com/DTD/2010/feeds/attributes/">
  <channel>
    <title>NZBGeek</title>
    <newznab:response offset="0" total="1"/>
    <item>
      <title>Example.S01E02</title>
      <pubDate>Wed, 23 Dec 2026 12:00:00 +0000</pubDate>
      <newznab:attr name="category" value="5000"/>
      <newznab:attr name="size" value="104857600"/>
      <link>https://peer.example/api?t=get&amp;id=abc123&amp;indexer=34ce204d-5a47-479a-b1e7-871c7cc1ae36</link>
      <enclosure type="application/x-nzb" length="104857600"
        url="https://peer.example/api?t=get&amp;id=abc123&amp;indexer=34ce204d-5a47-479a-b1e7-871c7cc1ae36"/>
    </item>
  </channel>
</rss>
```

Use the filters advertised for the requested feed. The Newznab `extended` result-detail flag is unrelated to the Extended mode's `indexer` selector.

| Applies to | Query parameters |
|---|---|
| All searches (`search`, `tvsearch`, `movie`) | `q`, `cat` (comma-separated category IDs), `extended`, `offset`, `limit`, `minage`, `maxage`, `minsize`, `maxsize` |
| `tvsearch` and `movie` | Also `imdbid`, `tmdbid`, `traktid`, `year` |
| `tvsearch` only | Also `tvdbid`, `tvmazeid`, `rid`, `season`, `ep` |

Age is in days and size in bytes. Bounds are inclusive, nonnegative integers (signed 32-bit age, signed 64-bit size). Zero or omission means no bound.

#### Paging

`offset` defaults to zero and counts items in the requested feed, not in each contributing indexer. Return at most `limit` items. The default and maximum are 100 items unless the feed advertises lower limits.

Advance by the number returned, including duplicates. After 100 items at offset 100, the next offset is **200**, even if only 87 releases were distinct. Stop when a page has fewer than `limit` items. If present, `newznab:response` echoes the requested `offset`; its nonnegative `total` is an estimate, not a stopping condition.

#### When an indexer fails

An indexer timeout, malformed response or error counts as a failure. **Extended** returns `502` with code `900` if the selected source fails. **Basic** can return partial results:

| Basic search outcome | Response |
|---|---|
| No indexers are shared | `403` with code `102` |
| All succeeded | `200 OK`, including an empty page if there are no matches left |
| Some failed, but matches remain at the requested offset | `200 OK` with the available matches |
| Any failed and the requested page has no matches | `502` with code `900`, not an empty page |

Apply `offset`, `limit` and `total` only to the combined results of successful sources. A short page ends that result set. A recovered source can join a fresh search at offset zero, not a continuation.

**An offset is a position, not a cursor.** Concurrent searches by the same peer with the same operation, indexer and filters may share one ordered result set. Each request reads its own `offset` and `limit` without advancing another request.

There is no search identifier or guaranteed retention time. If the provider cannot preserve the requested position, including after state expires, return `502` with code `900`. The requester can restart at offset zero.

For example, two identical searches get different first pages because an indexer recovered between them. A request for offset 100 cannot say which page it follows. If the next pages would differ, return the error rather than guessing.

### 4. Retrieve the NZB

The result's `link` and `enclosure` must identify the same download. The example above gives this request:

```http
GET /api?t=get&id=abc123&indexer=34ce204d-5a47-479a-b1e7-871c7cc1ae36
```

- `id` identifies the release. It is an opaque token of up to 2,048 decoded bytes.
- `indexer` identifies the source. Extended requires the **same UUID as the search** in the link, enclosure URL and download request. Basic omits it: `GET /api?t=get&id=abc123`.

**The peer supplies a token, not a destination.** Both URLs must match the agreed scheme, host and port, the exact path `/api` and the parameters shown for the mode. Reject embedded credentials, fragments, duplicate or extra parameters, conflicting links and redirects. Rebuild `t=get` from the validated values and send it only to the original authenticated provider. Never fetch a `guid` or `comments` URL.

The provider verifies the token's original requester, source, mode and current access, then returns the NZB bytes as `application/x-nzb`. No response may expose upstream credentials or private download addresses.

## Errors

Reject a wrong path with `404` and a non-`GET` method on `/api` with `405` and `Allow: GET`. Do not send a body in response to `HEAD`. Reject a request body with `400` and code `201`.

Give each request a finite deadline. On timeout, cancellation or disconnect, stop local work. An incomplete response is a failure, not an empty page or a complete file.

For operation errors, return a Newznab XML error when possible. An `<error>` means failure even with `200 OK`. If a response has already started, abort it rather than appending an error.

```xml
<error code="102" description="Insufficient privileges"/>
```

Reject requests outside the agreed modes. Never ignore an invalid `indexer` or retry against a broader feed. An Extended download with a missing or mismatched `indexer` fails even when Basic is also available.

| HTTP status | Newznab code | Meaning |
|---|---|---|
| 400 | `200` | Missing required parameter |
| 400 | `201` | Invalid parameter, including an empty, malformed or repeated `indexer` |
| 400 | `202` | Unsupported operation |
| 403 | `102` | Access denied, including an unknown, unshared or revoked indexer |
| 404 | `300` | Unknown or expired download token |
| 502 / 503 | `900` | Upstream request failed / service unavailable |
