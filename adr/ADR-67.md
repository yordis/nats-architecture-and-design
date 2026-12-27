# Core NATS Subscription Permission Errors

| Metadata | Value |
|----------|-------|
| Date     | 2026-12-26 |
| Author   | @yordis |
| Status   | Proposed |
| Tags     | server, client, spec, refinement |
| Updates  | ADR-7, ADR-40 |

| Revision | Date       | Author | Info |
|----------|------------|--------|------|
| 1        | 2026-12-26 | @yordis | Initial design |

## Context and Problem Statement

We ran into a problem while trying to determine which subscription a client
should close after a permissions change. Two subscriptions on one connection
can have the same subject and queue group, yet each has its own callback.
How can the client tell which callback should receive an error?

Consider a client that sends two subscriptions with different subscription
IDs (SIDs).

```text
SUB orders workers 7
SUB orders workers 8
```

If a configuration reload removes permission for both subscriptions, the
[server can report the removals][removal] in either order. The first error
could be for SID `8`.

```text
-ERR 'Permissions Violation for Subscription to "orders" using queue "workers" (sid "8")'
```

[ADR-40](ADR-40.md#permissions-violation) describes notifying the first
subscription that matches the subject and queue. For example, nats.js
[parses the subject and queue][parse] and [selects the first match][match].
That can deliver the error for SID `8` to the callback for SID `7`. Both
subscriptions eventually close, but the callbacks can receive each
other's errors.

There is a second problem. If the client sends the same two commands when
permission is already denied, the [server rejects each new subscription][denial]
with identical text.

```text
-ERR 'Permissions Violation for Subscription to "orders" using queue "workers"'
```

Parsing the SID suffix would help with removals. It cannot recover a SID
that the server never sent. A client also has to recognize English wording
to decide what happened. [ADR-7](ADR-7.md#context) describes how that
makes error descriptions part of the public API.

[removal]: https://github.com/nats-io/nats-server/blob/b6651ea794f730b5941f3fe76424fbce01863811/server/client.go#L6506-L6548
[denial]: https://github.com/nats-io/nats-server/blob/b6651ea794f730b5941f3fe76424fbce01863811/server/client.go#L6158-L6169
[parse]: https://github.com/nats-io/nats.js/blob/343dfe5fa81fd5bd44fd236747f94b8eb6370a86/core/src/errors.ts#L263-L283
[match]: https://github.com/nats-io/nats.js/blob/343dfe5fa81fd5bd44fd236747f94b8eb6370a86/core/src/protocol.ts#L383-L402

## Design

We propose including an error code and the original SID in both errors.
In the example above, the client could route a revocation for SID `8` to
its callback even if it registered SID `7` first. The error for a denied `SUB`
would carry the same SID the client supplied, even though the server never
installed the subscription.

### Negotiation

Following the [message headers precedent](ADR-4.md#enabling-message-headers),
the server advertises `"subscription_errors":true` in the initial `INFO`.
A supporting client MAY opt in by sending the same field in its initial
`CONNECT`. It MUST omit the field when the server does not advertise it.
The field name is provisional.

Both peers MUST opt in before the server sends the JSON form below.
Otherwise the server MUST preserve the existing text format. The choice
applies to one connection. Later `INFO` and `CONNECT` messages cannot
change it. Negotiate again on every reconnect. All other errors retain
their current format, including login failures and publish permission errors.

### Wire format

When both peers opt in, the server MUST send one `-ERR` per affected SID
for subscription permission denials and revocations. A space follows `-ERR`,
then a single UTF-8 JSON object and a terminating CRLF. Each example below
represents a separate event.

```text
-ERR {"err_code":30001,"sid":"7","subject":"orders","queue":"workers","description":"Subscription denied"}
-ERR {"err_code":30002,"sid":"8","subject":"orders","queue":"workers","description":"Subscription revoked"}
```

The proposed numbers use the [ADR-7](ADR-7.md#design) convention and
await allocation. This proposal leaves JetStream API responses unchanged.

| Proposed `err_code` | Meaning | Server action |
|---------------------|---------|---------------|
| 30001 | Denied | The server rejected the attempted `SUB` for lack of permission. |
| 30002 | Revoked | The server removed a previously accepted subscription after a permission change. |

The server MUST send an integer `err_code` and the original nonempty
`sid` and `subject` strings from `SUB`. It MUST include the original
`queue` string for a queue subscription and omit it otherwise. The
optional `description` string is for people. Clients MUST NOT parse it
to determine the cause or select a subscription.

Both errors end only the identified subscription. The connection stays
open. The server MUST enforce permissions independently of client error
handling and MUST NOT send a second text error for the same event.

### Client handling

1. Accept the JSON form only in a negotiated `-ERR` frame on the current
   connection. Ignore events from a previous connection.
2. Check the code and look up the SID on that connection. Compare the
   original subject and queue, including the absence of a queue. Treat
   SIDs as opaque strings. `"7"` and `"07"` are distinct.
3. On an exact match, end that subscription, wake waiting readers, notify
   its callback and the asynchronous error handler where available, and
   exclude it from reconnect replay. A revocation can arrive at any time.
4. For an unknown code, missing or stale SID, mismatched fields or malformed
   JSON, report the error without closing any subscription. Reject duplicate
   field names and invalid field types. Ignore unknown optional fields.
   Never fall back to parsing the description or choosing the first match.

On a legacy connection, clients can use a valid SID suffix after checking
the subject and queue. Only a recognized legacy error with no SID qualifies
for the subject and queue matching described in ADR-40. A malformed SID
does not qualify.

### SID scope and safety

The [client protocol](https://docs.nats.io/reference/protocols/client)
already returns the client-supplied SID in `MSG` and `HMSG`. The server
looks up `UNSUB` on the issuing connection. Knowing another connection's
SID grants no authority over its subscriptions.

- Return each error only to the connection that supplied the SID. Clients
  sharing a connection share its SID namespace.
- Clients opting in MUST NOT reuse a SID on the same connection. A delayed
  error could otherwise close a replacement subscription with identical
  subject and queue.
- Treat identifiers as untrusted input. Serialize them with a JSON encoder
  and bound the encoded control line. If a field cannot be encoded
  losslessly or the line exceeds the limit, close the connection. Truncating
  or replacing bytes can change which subscription matches.
- Keep sensitive data out of SIDs. Logs, traces and monitoring can expose
  them even when the error goes only to the originating connection.

## Consequences

Existing clients need no changes. Peers that opt in must support both
error formats on one connection because unrelated errors remain text.
Adding a SID to the text of every denial would still require clients to
parse an English description. Adding only a numeric code would distinguish
the causes but leave duplicate subscriptions ambiguous.

## Interoperability checks

| Scenario | Expected result |
|----------|-----------------|
| Either peer omits the capability | Both cases retain their legacy wire format. |
| Both peers opt in and two identical subscriptions lose permission | Each callback receives its own SID, even in reverse order. |
| Two connections use SID `7` | An error on one leaves the other untouched. |
| A plain subscription uses SID `07` | The error omits `queue` and never matches SID `7`. |
| The description changes or is absent | The client takes the same action. |
| A negotiated error lacks a SID or repeats a field | The client reports the error without guessing a subscription. |
| A message payload contains the same JSON | The client delivers it as data. |
| A client reconnects to an older server | It omits the capability and ignores late errors from the old connection. |

## Open questions

- What capability name best conveys the scope of these two errors?
- Which error numbers should ADR-7 allocate for Core NATS?
- What encoded line limit can servers and clients support after JSON escaping?
