# mach-quic

Lightweight QUIC transport primitives for Mach.

The packet layer implements the allocation-free wire foundation for QUIC v1 and
v2. It incrementally decodes long and short headers, packet numbers, Version
Negotiation, Retry, every core RFC 9000 frame, and transport parameters. Encoding
uses fixed caller-owned builders and publishes each logical object atomically.

Decoded payloads, tokens, reasons, version lists, and extension parameters are
borrowed views into the input. Connection IDs, reset tokens, path data, and
preferred addresses are copied into bounded values. Callers therefore retain the
input datagram until all borrowed views have been consumed.

Packet headers are decoded after header protection has been removed. The crypto
layer owns header and packet protection, Retry integrity, traffic-key derivation,
key phases, and deterministic key discard.

All decode entry points distinguish incomplete input from malformed input.
Neither a failed nor incomplete operation advances its cursor or publishes its
output. Protocol fields accept the non-minimal varint encodings allowed by RFC
9000. Frame types reject non-minimal encodings as required by the protocol.

## Boundaries

- `wire.varint` owns bounded 62-bit integer encoding.
- `packet` owns invariant and version-specific headers, packet numbers, Version
  Negotiation, Retry, and borrowed packet bodies.
- `frame` owns every core RFC 9000 frame codec. ACK range storage is supplied by
  the caller so decode remains bounded and allocation-free.
- `transport_parameters` owns known parameter validation, peer-role rules,
  defaults, duplicate detection, preferred addresses, and lossless borrowed views
  of unknown extensions.
- `crypto.protection` consumes bounded TLS traffic secrets and owns QUIC-specific
  HKDF labels, AEAD nonces, AES and ChaCha20 header masks, packet protection,
  Retry integrity, key phases, and discard.
- `recovery.ack` owns received-packet ranges and ACK generation.
- `recovery.recovery` owns sent-packet history, RTT, loss detection, probe state,
  and retransmission ownership.
- `congestion` owns NewReno, CUBIC, send allowance, and pacing independently of
  recovery and stream flow-control policy.
- `stream.stream` owns stream creation, ordered byte delivery, independent
  connection and stream flow control, cancellation, and recovery ownership.
- `stream.datagram` owns optional RFC 9221 send and receive queues.
- `path.path` owns network-path identity, validation, migration, per-path
  amplification accounting, and DPLPMTUD policy.
- `connection.core` composes packet protection, handshake, recovery, congestion,
  paths, connection IDs, streams, datagrams, and close into one serialized QUIC
  connection without owning UDP or HTTP semantics.
- `transport` owns the version-neutral application and UDP driver contracts.

HTTP/3 consumes QUIC streams and the version-neutral message contracts from
`mach-http`. It does not belong in the QUIC transport layer.

## Packet protection contracts

`crypto.protection` is allocation-free and uses fixed caller-owned records and
buffers. QUIC v1 and v2 Initial keys are derived from the original destination
connection ID. TLS supplies the traffic secret and negotiated cipher suite for
0-RTT, Handshake, and 1-RTT. QUIC derives `quic key`, `quic iv`, `quic hp`, and
`quic ku` material locally, with the version 2 labels selected automatically.
The supported suites are AES-128-GCM-SHA-256, AES-256-GCM-SHA-384, and
ChaCha20-Poly1305-SHA-256.

`seal_packet` copies an unprotected header, encrypts the payload with the exact
packet-number nonce, then applies header protection from the ciphertext sample.
`open_packet` removes header protection into caller scratch, reconstructs the
packet number, authenticates the complete ciphertext, and only then publishes
plaintext metadata. Authentication failure returns no packet number or header
length and zeroes the rejected plaintext span. Header scratch is unauthenticated
workspace and must not be consumed unless the operation succeeds. Reserved-bit
violations are reported only after authentication and likewise publish no frame
data.

Managed 1-RTT send and receive state uses `SendKeys` and `ReceiveKeys`. The send
path rejects repeated or decreasing packet numbers before touching output. The
first key update requires handshake confirmation. Later updates additionally
require an acknowledgment for a packet sent in the current phase. Header
protection keys remain unchanged across updates. The receive path keeps current
and prederived next keys, retains one previous generation for reordered packets,
and advances its generation only after successful packet authentication. There
is no caller-held candidate key token that can commit a later generation.
`open_receive_packet` reports the authenticated receive generation and whether it
advanced. The connection calls `respond_to_update` before sending its next packet
or an acknowledgment. That operation accepts only the same generation or exactly
one later generation, which makes response idempotence and consecutive-update
rejection explicit. After publishing an updated-phase packet that acknowledges
the exact triggering packet, the connection calls `confirm_update_response` with
that receive generation and triggering packet number. Until then, a consecutive
authenticated update is rejected without publishing plaintext or receive state.
`open_receive_packet` takes the generation this side sends with, so that the
peer's reply to an update of this side's is never taken for an update of its own,
even where the two sides' updates cross.

Expanded keys are kept, never rebuilt per packet. A `KeySet` refers to AEAD
and header-protection contexts through `aead` and `header`, which `bind` points
at storage its holder owns. `SendKeys` holds the send direction's two contexts
inline. `ReceiveKeys` holds one AEAD context per generation (previous, current
and next) and one header-protection context, since header protection keys do
not change on a key update (RFC 9001 section 6). Installing 1-RTT keys expands
the current keys, a key update expands only the new AEAD key, and the receive
side's next generation is expanded by the first packet that needs it, so
forged packets in a new phase cost at most one expansion per phase. The
Initial, 0-RTT and Handshake levels each take one secret pool chunk while their
keys are live (see Connection assembly), view it through std's typed secret
view as two `Contexts`, one per direction, and bind their sets to them before
the keys are derived. `unbind` forgets a set's contexts before that chunk goes
back. No level of a connection expands a key per packet. A set nobody bound,
such as the one the listener seals a single stateless packet with, expands its
keys for each packet. ChaCha20-Poly1305 keeps no expanded AEAD context.

`destroy`, `destroy_initial`, `destroy_send`, and `destroy_receive` zero all
secret, packet-key, IV, and header-key storage and make later operations fail as
discarded. Direct copies of secret-bearing records are unsupported. Retry tags
use the fixed RFC key and nonce for the selected QUIC version. Their pseudo-packet
workspace is caller-owned and bounded by the encoded Retry packet plus the
original destination connection ID.

## Recovery contracts

Recovery is allocation-free. Callers provide bounded storage for ACK ranges and
sent-packet history in each of the Initial, Handshake, and Application Data packet
number spaces. Exhausted history rejects a packet before publication. Exhausted
ACK range storage evicts the oldest ranges and advances a receive floor so an
evicted packet number can never be accepted again.

`recovery.init` binds the three sent-history buffers and validates the recovery
configuration. `recovery.ack.build` returns an ACK frame, the largest acknowledged
packet number, and a receive generation. A successful packet send is published with
`on_ack_sent` using that generation. A stale completion cannot clear ACK work that
arrived after the frame was built. The saved largest acknowledged value can later
be supplied to `on_ack_packet_acked` to release old receive ranges. ACK scheduling
is independent per packet number space and includes cumulative ECN counts.

Each sent packet carries an opaque owner chosen by the connection. ACK, loss, key
discard, and Retry return terminal owner events. PTO returns a non-owning hint and
never declares the hinted packet lost, because QUIC retransmits information rather
than packets. A zero-valued owner is valid and is distinguished with
`has_probe_owner`.

A packet is filled: `generate` takes frames in priority order until none fits, up
to sixteen. An acknowledgement that is due leads its packet and one still held
back joins a packet that goes anyway. The first frame decides whether there is a
packet at all, and one that congestion, pacing or storage holds back never holds
back what is already in it, so a due acknowledgement goes alone when data cannot.
CONNECTION_CLOSE, PATH_CHALLENGE, PATH_RESPONSE and a path MTU probe route or size
their packet and travel alone. The owner keeps one record for each frame, and
publication, acknowledgement and loss settle every one of them once.

Loss timers are generation-tagged snapshots. Timeout calls using an obsolete
generation are rejected without changing state. RTT estimates are shared across
the connection while sent history, largest acknowledgments, loss time, and packet
numbers remain independent per space. Discarding Initial or Handshake keys releases
that space and resets PTO backoff. Retry releases all outstanding owners and resets
loss recovery without reusing packet numbers.

## Congestion contracts

Congestion state and bytes in flight are per network path and shared by all packet
number spaces on that path. `congestion.controller` provides NewReno and CUBIC
behind one bounded, allocation-free contract. Recovery remains authoritative for
connection-wide packet history. Each immutable terminal event carries an owner
that pins its exact path until completion. The connection dispatches ACK, loss,
discard, ECN, and persistent-congestion signals to that saved path's controller
and pacer even after migration.

Controller updates are transactional. Unknown events, impossible byte totals,
backward time, and arithmetic overflow leave the controller unchanged. ACKs are
applied packet by packet even when recovery returns them with losses in the same
batch. Loss response is therefore independent of event order and occurs at most
once per recovery epoch. Retry is an explicit signal because it can occur with no
outstanding owners and therefore with an empty event batch.

`controller.set_limited` records application- and flow-control-limited intervals
separately and removes those intervals from CUBIC's epoch clock. The connection
also supplies `growth_permitted` for each recovery batch after determining
whether the sender was using the available congestion window. Admission keeps
the encoded packet size used for congestion accounting separate from the stream
payload bytes used for flow control. A PTO probe can exceed the congestion window
through the explicit probe input. It still passes through the pacer. Any
ack-eliciting packet sent in the space a timeout probes is that probe, whatever
frame it carries, except a path MTU probe, which waits.

`congestion.pacer` uses a token bucket with a default rate of 1.25 times congestion
window divided by smoothed RTT. A burst is capped at the standard initial congestion
window, or at what the rate sends in a millisecond when that is more, and never
exceeds the congestion window.
ACK-only packets bypass pacing and do not consume pacing budget. Every schedule is
generation tagged. Synchronizing RTT or congestion-window changes and applying a
PMTU reconfiguration preserve the one outstanding send schedule. Publishing or
cancelling settles only that exact token. A successful send is charged only by
`pacer.publish`, so a queued packet that is rebuilt, cancelled, or rejected does
not consume budget.

The connection driver serializes recovery, congestion, and pacing publication for
one path. After a controller or RTT update it calls `pacer.sync` before acting on
any queued pacing timer. Streams retain ownership of connection- and stream-level
flow-control credit. The driver combines that credit with `controller.admit`, then
asks the pacer to schedule the fully encoded packet size. This keeps stream
fairness, congestion blocking, flow-control blocking, PTO exemption, and pacing
as distinct decisions rather than collapsing them into one writable-byte count.

## Path contracts

The path manager is bounded and allocation-free. The caller supplies stable path,
challenge, response, and send-reservation slots. A path is identified by the full
local and peer IP and port pair. IPv6 scope IDs are part of identity. Handles and
all prepared actions carry a source tag, storage index, and generation, so a
released path or reused action slot cannot make a delayed completion valid.

`observe` accepts only an authenticated packet that the receive packet-number
tracker has classified as fresh. Spoofed and duplicate packets publish no path and
grant no amplification credit. Before handshake confirmation, a new peer address
is ignored. A client also ignores packets from a server address it has not first
created with `probe`, including a preferred address. A server creates a candidate
for an authenticated client address, but switches only on the highest-numbered
non-probing packet seen across candidate paths. Reordered traffic therefore cannot
roll migration backward. A port-only peer change on the same local address is
classified as NAT rebinding.

The local `allow_peer_active_migration` policy implements the
`disable_active_migration` transport parameter without disabling NAT rebinding.
The peer's corresponding policy prevents client probing from a new local address,
except for a peer-advertised preferred address. Active migration is client-only,
requires handshake confirmation, and selects only a validated candidate. A path
change reports whether the connection must rotate its destination connection ID,
reset ECN validation, reset congestion and RTT state, and validate the previous
path. Port-only rebinding can explicitly retain congestion and RTT state. Other
changes require fresh state. The driver preflights an unused destination
connection ID through the migration call. A migration that needs rotation remains
blocked and does not change selection until one is available.

Challenge data is supplied by the connection's cryptographic random provider and
must be unpredictable. Outstanding values are unique. Queue, prepare, cancel, and
publish are distinct operations. The validation deadline starts only when the
packet is published and is the configured factor times the larger PTO of the old
and new paths. A path whose address or MTU validation fails is failed: a selected
one reverts to the validated fallback, and with none the connection closes with
NO_VIABLE_PATH, since a path that cannot carry 1200-byte datagrams is not used
(RFC 9000 8.2.4 and 14). `TimeoutResult.mtu_validation_failed` marks an MTU
failure. The fallback is the last selected path whose address and MTU are both
validated, so a path validated by an unpadded challenge becomes it only once its
padded challenge is answered. A matching PATH_RESPONSE can arrive
on any path and validates the path on which its PATH_CHALLENGE was sent. A
challenge below 1200 bytes validates only address ownership. MTU validation needs
a padded challenge. A response that validates a path whose MTU is not yet
validated sets `ValidationResult.validate_mtu`, and the core then queues a padded
MTU challenge on that path, which the validated address lets it send at once
(RFC 9000 8.2.1). On a server, the Handshake packet that validates the client's
address validates the initial path's MTU as well, since the Initials both ways
are padded to 1200 bytes (RFC 9000 8.1 and 14.1). A challenge left unanswered for a probe timeout is sent again
with fresh data, and each later wait doubles, until the validation deadline
(RFC 9000 8.2.1 and 9.4). `on_timeout` reports the path and purpose in
`TimeoutResult.resend`. Once every challenge slot is held, a new challenge takes
the slot of the oldest one sent for the same path and purpose.

Every received PATH_CHALLENGE queues one copied response on its exact receive path,
including duplicates. The response preparation reports the path's amplification
and MTU bounds. It requests 1200-byte padding when permitted. On the selected path
it also reports `require_non_probing`, which tells the packet builder to compose a
PING or another non-probing frame as required by the forwarding-attack defense.
A server cannot reserve non-probing traffic on a new path until it has received
non-probing traffic there.

Server amplification accounting is independent per unvalidated path. A send first
reserves its fully encoded datagram size. Concurrent reservations cannot exceed
three times authenticated bytes received. Publication charges the path, while
cancellation returns the reservation. Once reserved, the exact path handle and
byte charge remain completion-owned across migration, path failure, and connection
close. Publication therefore remains valid until that send is published or
cancelled, while new reservations observe the current selected path and close
state. Probing work remains usable on a non-selected path. The driver calls frame
publication only after its containing datagram publication succeeds.

Congestion, pacing, ECN validation, and PMTU state belong to the path handle, while
QUIC packet-number spaces and recovery history remain connection-wide. The driver
saves the path handle in each recovery owner and applies late ACK or loss events to
that path even after migration. It applies an `Observation` reset signal before
sending on the newly selected path. Traffic from an old path never grows the new
path's congestion window or updates its RTT. If validation of an unvalidated
selected path fails, the manager returns the last validated fallback or reports
that path connectivity is lost.

DPLPMTUD probes have their own generation-tagged prepare, send, publish, cancel,
and terminal lifecycle. `reserve_mtu_send` binds the exact padded datagram size to
the MTU token. The probe cannot publish to recovery before that datagram publishes,
and it cannot cancel while the datagram is reserved or after it was sent. ACK
raises the path MTU. Repeated probe loss narrows the search bound without treating
ordinary loss as proof. Repeated qualifying large-packet loss falls back to 1200
and asks the driver to reconfigure congestion and pacing. An ICMP Packet Too Big
value is only accepted after the connection authenticates its quoted datagram,
and it remains a bounded search hint. Migration begins at the base MTU on the new
path.

`begin_close` stops new work and discards unowned queues. Prepared challenges,
responses, send reservations, and MTU probes remain completion-owned until they
publish, cancel, or become stale. `finish_close` refuses to invalidate storage
while any owner remains. Failed paths likewise cannot be released until their
owners drain. Restart increments the path generation before accepting traffic
again, and only prepared work holds it back. Packets still in flight on the
failed path do not: `PathResult.released` names the old generation, and the
core detaches those packets' owners so they settle without charging any path. A
client that probes a local address whose validation failed restarts that path
under the same limits as a new probe, so it is validated afresh with new
challenge data. `probe` returns STATUS_BLOCKED while prepared work still holds
the failed path (RFC 9000 8.2, 9.1 and 9.3). A server that receives a packet from a failed path's address once
the handshake is confirmed, probing or not, gives up that path and validates the
address afresh as it would a new one, answering any challenge the packet carries
(RFC 9000 8.2.2, 9.1 and 9.3). Only a non-probing packet migrates to it. Only prepared work, a
prepared challenge or response, a send reservation or an MTU probe, holds it.
Packets still in flight on it do not, since only the peer's packets from that
address could settle them: `Observation.released` names the path, and the core
detaches those packets' owners so they settle without charging any path.

A server whose path slots are all held gives up a path the connection no longer
needs to make room for a peer's new address: one that is not selected, is not
the validated fallback a failed migration would revert to, and holds no prepared
challenge, response, send reservation or MTU probe. A failed path goes first,
then the one heard from least recently. Any validation under way on it is
abandoned (RFC 9000 9.3), and `Observation.released` names it when packets sent
on it were still in flight, so the core settles those packets without charging
any path. With nothing to give up, the packet is refused with STATUS_BLOCKED and
ERROR_CAPACITY and the connection stays open, so the peer's retransmission tries
again.

## Stream contracts

The stream manager is allocation-free. The caller supplies stable stream slots,
per-stream send and receive rings, byte state, and transmission-attempt records.
Initialization rejects any advertised receive window that exceeds those physical
bounds. Local and peer bidirectional and unidirectional stream limits are tracked
independently. An incoming frame that implicitly opens peer streams preflights the
entire range before publishing any stream or consuming flow-control credit.

Handles and transmission attempts carry a source tag, storage index, and
generation. Reusing a slot therefore cannot make an old application or recovery
token valid. `write` copies bytes into a bounded ring and charges connection and
stream credit exactly once when the bytes are accepted. Its result separately
reports connection, stream, and storage backpressure. `prepare` reserves the next
range as an attempt of its own, so several may be reserved for one packet and none
repeats another. A range may run on into the next chunk, and `Prepared` then gives
it as two spans. The connection either calls `cancel_prepared`, which puts the
range back as a loss would, or copies it into a packet and calls `publish`.
Publication transfers the attempt token to recovery. Each ACK or loss is returned
exactly once through `on_terminal`. Probe attempts can duplicate an in-flight
range, and the ring remains pinned until every duplicate terminates.

Receive processing charges only increases in a stream's highest offset. Duplicate
and reordered bytes do not consume connection credit twice. Conflicting overlap,
flow-control violations, stream exhaustion, invalid direction, and inconsistent
final sizes publish no state. `read` copies only the contiguous prefix and reports
the current MAX_DATA and MAX_STREAM_DATA values without changing either.

Delivery and flow-control credit are separate operations. `read` moves bytes into
caller storage and adds them to the stream's outstanding uncredited total; it
returns no window. `credit` returns exactly the bytes whose caller ownership has
ended and rejects any amount above that outstanding total. A peer therefore cannot
be invited to send more because the driver handed bytes over, only because the
caller released them. This is what lets a caller hold delivered bytes — a
QPACK-blocked field section, an application-held DATA payload — without the
receive window being sized against the driver's ring instead of against what the
application actually holds. Cancelling a receive side, acknowledging a reset, and
releasing a stream each reconcile the outstanding total exactly once, so
abandoning a stream returns its window rather than leaking it. RESET_STREAM,
STOP_SENDING, application cancellation, and FIN each retain their distinct
terminal and retransmission ownership. Delayed frames for a released stream are
recognized from the cumulative stream counters and discarded instead of being
misclassified as frames that exceed the advertised stream limit.
Frame-level flow-control entry points implement the RFC stream-creation rules for
MAX_STREAM_DATA and STREAM_DATA_BLOCKED and return the current exact limit for a
driver response without exposing private lookup state.
Consumed receive credit is queued as generation-owned MAX_DATA,
MAX_STREAM_DATA, and MAX_STREAMS work. Cancellation returns the exact maximum to
the queue, loss retransmits it, and only acknowledgment advances the advertised
limit. A zero peer send limit remains zero until authenticated peer transport
parameters are bound exactly once.

The manager is serialized by the connection driver. `begin_close` prevents new
application work and cancels unsent work, while published and prepared attempt
tokens remain valid. Recovery completes published attempts and the packet builder
cancels prepared attempts before `finish_close` can invalidate storage. This is a
two-phase ownership boundary, not a best-effort drain.

## Datagram contracts

RFC 9221 DATAGRAM support is negotiated with `max_datagram_frame_size`. Disabled
mode needs no queue storage. Enabled mode uses caller-owned fixed-capacity send and
receive entry tables and copies every payload at admission into a chunk from the
connection's buffer source, so application buffers can be released immediately.
A payload holds its chunk only until it is published, cancelled or released. When
no chunk is available, a send reports backpressure and a received DATAGRAM is
dropped. Send publication frees a datagram only after its frame
has been copied into a successfully published packet. DATAGRAM frames are never
given retransmission ownership.

The receive queue reports capacity before copying when it is full. The connection
drops that DATAGRAM without closing, as required for an unreliable extension, and
charges the peer's negotiated limit against the complete encoded frame size.
Delivery borrows the queue's copied payload until
`release`. Two-phase close preserves delivered receive payloads and prepared send
payloads until their owners release or cancel them. The DATAGRAM form without a
Length field consumes the remainder of a QUIC packet and must therefore be
selected only for the final frame. The length-bearing form can be composed with
later frames. The connection core always emits the length-bearing form, so
required QUIC padding is never interpreted as application payload.

## Connection core contracts

`connection.core` is allocation-free and serialized. `Core` contains public
protocol state. `Secrets` contains the TLS adapter, packet keys, and secret
plaintext scratch. Every operation takes both records explicitly, so secret-welded
state is never erased through a generic public pointer. Both records and all
caller-supplied storage keep fixed addresses until `finish_close` succeeds.
Every aggregate helper uses pointer-output `initialize` operations. They validate
inclusive pointer ranges, checked array products, and pairwise disjoint output,
configuration, and owned-storage regions before clearing or publishing anything.
Core initialization additionally validates one combined ownership set containing
Core, Secrets, handshake, CID, path, stream, DATAGRAM, and every nested backing
array. A mixed secret/public record is anchored through a public field
before its complete range is admitted. Reinitializing a live object is rejected
without changing its prior state.

Every refusal is attributed. `InitResult.error` remains the wire-facing transport
error, and `InitResult.reason` names the check that rejected: a capacity relation,
owned storage ranges aliasing each other, the two secret plaintext buffers
aliasing, a borrowed configuration range aliasing storage or a component, the
combined component set aliasing, a malformed provider record, provider secrets
aliasing the plaintext buffers, a state precondition, connection ID or path
identity, local transport parameters, recovery or acknowledgement state, a
refused manager lease, Initial key derivation, path configuration, or the
provider refusing to start. For the ownership reasons `reason_kind` distinguishes
a malformed list, a malformed range, and an overlapping pair, and `reason_first`
and `reason_second` carry the range indices, so a caller that wired one buffer
into two roles is told which two rather than left to bisect its own storage.

Client and server initialization binds the initial connection IDs and path,
derives Initial keys, starts TLS with the exact ALPN, server name, role, QUIC
version, and encoded local transport parameters, and initializes independent
packet-number and recovery spaces. The client validates Version Negotiation and
Retry identity before restarting. Restart releases every prepared and published
owner, resets the required packet-number spaces, rotates the Retry destination
connection ID, preserves the original destination identity, rederives Initial
keys, and restarts TLS with an explicit reason. Stateless server preflight parses
and validates Initial packets before connection allocation. Listener admission
charges connection and peer limits before token validation or state allocation.
Admission peers and charges, remembered Retry nonces, and pending Initials live in
storage each manager draws from the allocator it was initialized with. It grows
with what is admitted and is released at close, so nothing is sized for a maximum
connection count. `max_connections` and `max_connections_per_peer` are optional
counts, and an absent limit is unbounded. `max_replay` is a required count: at
the bound a Retry token is refused (the Initial is blocked with
`token.ERROR_REPLAY_FULL` and nothing is kept) rather than remembered over a live
nonce, so a flood of valid tokens can neither grow the store nor weaken replay
protection, and the client retransmits once expiry frees room. Peers and nonces are found
through a hash index under a random key, so lookups do not scan and a peer cannot
choose colliding addresses. Handles carry indices and generations rather than
addresses, because storage moves when it grows. A growth the allocator refuses
blocks that one Initial with a memory error and leaves nothing charged, and a
close whose release is refused keeps what it holds for a retried close.
The listener exclusively leases its admission and token managers until close.
`initialize_result` records those leases and its pending storage independently
and returns a generation-tagged `LeaseHandle`. A caller whose enclosing server
transaction is not published can pass that handle to `abort_initialize`.
Initialization abort and normal close attempt both manager lease legs, retain
only refusals, and expose every attempted and retained leg.
`retry_initialization_cleanup` accepts the same handle and touches only retained
legs. Pending storage is released only after both manager leases have been
released, so neither the Listener nor its storage can be reused early.
Every successful preflight returns an `Acceptance` that owns its admission charge
and, for Retry, its replay reservation through one pending slot. `commit` and
`cancel` attempt both cleanup legs even if one fails. Their cleanup result names
which legs were attempted, their exact subsystem status and error, and which
ownership remains. A retained slot enters cleanup state and cannot be reused.
The socket owner calls `retry_cleanup` with the same generation-tagged
`Acceptance`; retries touch only retained legs, and the slot is released only
after both complete.
The core transactionally leases handshake, CID, path, stream, and DATAGRAM
managers before the first provider callback and releases every acquired lease on
failure. Protocol-side mutations require the matching lease-scoped entry point,
while application stream and DATAGRAM operations retain their documented public
surface. A second connection owner cannot mutate a leased manager.
The peer's sequence-zero stateless reset token is installed separately from later
NEW_CONNECTION_ID tokens and participates in collision and reset matching.

The TLS adapter is a strict event and ownership boundary. The provider receives
contiguous CRYPTO input with its encryption level, offset, and monotonic time. It
publishes bounded CRYPTO output, directional traffic-secret generations, peer
transport parameters, early-data disposition, peer-authentication disposition,
handshake completion, and terminal alerts. Each borrowed event remains provider
owned until `complete_event`. Each prepared CRYPTO range is cancelled or
published, then remains recovery-owned until ACK, loss, key discard, Retry, or
terminal connection drain. `poll` lets an asynchronous provider advance without
inventing network input. A CRYPTO event may be of any length. What of it finds no
room yet is kept as the borrowed event, and goes on as the peer acknowledges the
rest or as chunks come back. Retry and Version Negotiation are explicit provider
restart events rather than implicit fallback behavior.

`connection.handshake.initialize_tls_client` binds a caller-owned
`tls.client.Client` directly to
that adapter. The binding is typed because a TLS client contains welded secret
state and cannot safely pass through an untyped callback context. Its ownership
descriptor includes the entropy provider's public and secret context sizes. The
binding validates the client record, every nested writable TLS buffer, immutable
configuration anchor, persistent TLS secret, entropy context, and clock source
against the adapter and connection storage before initialization. It also validates
the exact SNI, single ALPN, QUIC transport-parameter extension, client role, and
QUIC version before starting. Certificate verification reads wall time from the
`mach-tls` config's `clock`, a `tls.clock.Source` the caller supplies and
may share across connections. quic never sources a clock of its own. The optional handshake deadline, every public `now`, and
every reported timer deadline are `std.chrono.time.Instant` readings of the
monotonic clock, and configured spans are `std.chrono.duration.Duration`.
`quic.clock` converts them to the u64 nanoseconds the core runs on. TLS Initial, Handshake, and
Application levels, all three TLS 1.3 suites, both directions, traffic-secret
generations, peer parameters, early-data disposition, authentication, completion,
and alerts map without inference. Provider failures retain their exact raw error
alongside the QUIC transport failure. TLS failures that own a terminal alert are
forwarded through the alert event before teardown.

The binding independently accounts for every accepted ingress and emitted egress
CRYPTO byte. Retry and Version Negotiation clear QUIC CRYPTO ownership, reset the
appropriate offsets, and require `mach-tls` to republish its retained ClientHello
at Initial offset zero. Packet loss and cancellation affect only QUIC's copied
CRYPTO ranges. They never invalidate a borrowed TLS event or cause TLS to
regenerate handshake state.

Authenticated datagrams are opened before frame state is published. Duplicate
packet numbers and unauthenticated paths publish no frame effects. The core
enforces per-path pre-authentication amplification limits, peer transport
parameters, stream and connection flow control, connection-ID limits, path
validation, congestion admission, pacing, DPLPMTUD, and packet-history capacity.
A datagram is sent once `generate` returns it: its frame, path, pacing, and
recovery ownership are committed in the same call, at the instant the caller
gave. Nothing is owed for it afterwards. One the local socket refuses is a
datagram the network dropped, and loss recovery sends its frames again. ACK,
loss, Retry, key discard, and teardown settle each owner exactly once.

Timers are generation-tagged and cover idle timeout, closing, draining, recovery,
delayed ACK, and path validation. Graceful close can retransmit CONNECTION_CLOSE until
draining begins. Draining and abortive close reject all further receive and
non-close generation work. Both
paths first drain recovery-owned work. `finish_close` then destroys
the TLS provider and all packet keys, zeroes secret scratch, and invalidates CID
and path storage.

The core exposes direct transport-shaped `receive`, `generate`, `timer`, `on_timeout`, `begin_close`, `close_ready`, and `finish_close`
operations. It also exposes lease-safe path probing, validation work, active
migration, and authenticated Packet Too Big handling without releasing manager
ownership. A UDP or application driver owns the stable `Core` and `Secrets`
records and serializes those calls. This direct split is intentional: the driver's protocol
context is typed for exactly this reason, because a generic public context
cannot erase secret-welded state.

What the handshake holds has no size of its own to configure:

- What this side sends, a certificate chain of any length above all, shares the
  room for stream data: twice the congestion window, up to `Config.send_max_data`.
  Each level may always hold 4 KiB of it, whatever the streams hold.
- What the peer sends is bounded past the contiguous offset, by 4 KiB a level. Only
  while its certificates are owed, to a client or to a server that asks for them,
  does the Handshake level take as much more as the TLS engine takes for one
  certificate message, within `Config.receive_max_data`. More closes the connection
  with CRYPTO_BUFFER_EXCEEDED. What is contiguous goes to the TLS engine, whose
  message limits bound the whole.

A handshake that fails closes the connection, and the close is sent at every level
the peer may have keys for (RFC 9000 10.2.3). `connection.core.snapshot` names the
wire code in `close_error` and the TLS engine's own reason in `provider_error`. The
`generate` call that sends the close carries both too.

The adapter contract is covered by deterministic simulated providers and the real
`mach-tls` client provider. Client CRYPTO ownership, loss, Retry, Version
Negotiation, malformed-alert forwarding, deadlines, and destruction are exercised
against the exact pinned TLS client. The real `mach-tls` server handshake provider
exists: `connection.handshake.initialize_tls_server`, wrapped by
`connection.tls_server.initialize`, is selected by the production assembly. No
simulated or fallback provider is selected by the production client path.

What has *not* been demonstrated is interoperability against a major
third-party QUIC implementation. This repository ships no interop harness and
no `test/` tree, so every claim here rests on this library talking to itself
over real packet protection with real `mach-tls` on both ends. That is a
genuine end-to-end exercise of the stack and it is not the same thing as
proving wire compatibility with quiche, quic-go or ngtcp2. Issue #3 was closed
on its implementation criteria with that one left explicitly undemonstrated.

## Connection assembly

`connection.assembly` builds a connection and every manager it owns from one
`Config`. `Connection` is the small secret-welded control record. The caller
separately owns a public `Storage` holding the connection's fixed state, a
`std.memory.buffers.Source` for everything taken on demand, a
`std.memory.buffers.SecretSource` over the same pool for key contexts, which
must bind typed views (`fn_bind`), and a
per-pump scratch pair: a public `Scratch` with the per-call packet and event buffers,
and a secret-welded `SecretScratch` with the two secret plaintext buffers. One
pair serves every connection on a pump. A connection binds it at init and
lends it to the core around each call. A call that finds the pair in use,
through reentry or from another thread, is refused with `ERROR_STATE` before
the core runs, and the core leaves no secret byte in the pair when a call
returns. Their types enforce every required capacity. `Storage` and the pair
remain at fixed addresses until release succeeds, a fresh `Storage` must have
clear `source` and `leased` headers, and the pair must outlive every
connection bound to it. The consumer also supplies identities, endpoints,
limits, a `mach-tls` engine, and a cancellation scope to `init_client` or
`init_server`.

The engine's memory is the connection's own. Before `init_client` or
`init_server`, the caller takes `assembly.tls_lease(c)` and initializes the
engine with it. The lease points into `c`, so `c` must stay at its address
from then until `release_closed` succeeds. Init opens the connection's one
account on the source and refuses an engine holding any other lease with
`STAGE_HANDSHAKE`. tls charges that account on a third lane,
`supply.TLS`, bounded by `Config.tls_budget` (64 KiB by default). The source
must offer the classes `supply.classes` names: 512, 4,096 and 17,408 bytes
and a secret 4,096-byte class, and declare exactly `supply.LANES` (3) lanes,
as `supply.pool_config` does. The account supplies one budget per quic lane, so init refuses any other count,
read through `buffers.source_lanes`. A host that wraps a `Source` must forward
its `fn_lanes`. A wrapper that does not reports 0 lanes and its connections are
refused.

A host that keeps its own per-connection memory beside quic's composes it
into the same account. `Config.extra_budgets` and `Config.extra_lanes` add the
host's budgets, in bytes, on the lanes after quic's three, so the host charges
lane `supply.LANES + i` for its `i`th budget. The source must then declare
exactly `supply.LANES + extra_lanes` lanes, as `supply.pool_config_lanes`
does, and a total above `supply.MAX_LANES` (8) is refused at `STAGE_CONFIG`,
never clamped. There is no base offset: quic's lanes are always 0 to 2.
`Config.account_handle` is the handle the account is opened under, `source`
unless set. It is opaque to quic and fixed for the account's life, and it is
what the source reports when it wakes the account. A wake reported for that
handle must reach `transport.storage_ready` for this connection. A stale or
foreign wake is harmless, as `storage_ready` only retries what was refused.
When tls finds no memory it consumes nothing. The connection stops polling
it until the source wakes the account's handle, and the caller passes that
wake to `transport.storage_ready`, which retries the same call. Once the
handshake has handed everything over, the adapter moves tls's established
core out of the engine and the engine holds no memory.

Memory per connection is measured two ways, and tests pin the chunks it holds.
The fixed records are `assembly.Storage` at 7,784 bytes and `Connection` at 8,824,
which includes tls's established core and the expanded 1-RTT key contexts
(2,288 bytes to send, 4,784 to receive). On a live connection that has gone
idle, an established connection with no streams holds no chunks at all, and
tls holds nothing on its lane. The one exception is a connection whose 0-RTT
keys were accepted, which keeps them and their secret chunk until teardown. With the six H3 control streams open and drained, it
holds one 4,096-byte chunk of stream records.

What a connection holds past that follows what it has in flight. The owner
table, the packet histories and the stream attempts are `storage.flight` tables:
they take one chunk for each run of forty to sixty-four records, give it back
when the last record in it settles, and find a record by its number without a
search. A stream takes chunks for the bytes written and not yet acknowledged,
and for received bytes not yet read. How much the streams may keep written
together follows twice the congestion window, up to `Config.send_max_data`
(1 MiB by default), and each may always keep 4 KiB whatever the others hold. The
peer's credit is `Config.receive_max_data` (512 KiB) for the connection and
`Config.receive_stream_data` (256 KiB) for each stream. The most any of them can
be raised to is `assembly.MAX_STREAM_DATA` for one stream, about 408 KiB, and
`assembly.MAX_DATA` for the connection. The connection's account is budgeted for
what those three allow, with the tables' share apart from the data's, and a
chunk the account or the source refuses is backpressure: nothing is sent or
written until chunks come back.

With the peer granting a stream 4 KiB, the sending end holds at most six chunks
while 64 KiB crosses it and the receiving end five (four on the send lane, one
on the receive lane): a record block, the owner table, one packet history and
the attempt block while packets are in flight, plus the data. A NEW_TOKEN holds a chunk only while it waits, on the server until it is
acknowledged and on the client until the owner takes it. The scratch pair is paid once per
pump, not per connection. During a handshake with short certificate chains the dialer holds at most five
send-lane chunks and 8,704 tls bytes after any call, and the listener eight and
18,944. A longer chain takes chunks for its bytes in flight. Those chunks include one secret chunk for each handshake level whose
keys are live, given back when that level's keys are discarded. The caller's
`mach-tls` handshake record, 6,424 bytes for a client and 6,224 for a server, must stay put until `assembly.tls_released(c)`. From then
the connection never refers to it again and it may be initialized for another
connection, so an owner needs one per connection in handshake, not one per
connection.

The reason this belongs in the library rather than in each consumer is that the
core requires twelve exact equalities between the encoded local transport
parameters and the manager configurations those parameters describe — the
connection-level and stream-level data limits, the stream counts, the active
connection ID limit, the idle timeout in milliseconds against the same timeout in
nanoseconds, the DATAGRAM frame size, and the migration flag against the path
manager's own. The assembly derives the manager configurations and the encoded
parameters from the same record, so they cannot disagree. `encode_parameters`
exposes those bytes before the connection exists, because the TLS engine has to
carry them as its `quic_transport_parameters` extension; init re-derives them
from the same `Config` rather than accepting a copy.

A refusal reports the stage that rejected, and a refusal from the core carries
the core's own `InitReason` and the offending ownership range indices.

`Config.stream_capacity` is how many streams either side may have open at once,
twenty-two by default (`STREAM_CAPACITY`) and at most 1,024
(`MAX_STREAM_CAPACITY`). The streams the peer is offered and three critical
streams of this side's own must fit in it. The default profile's named HTTP/3
contract is three local critical unidirectional streams, three peer critical
unidirectional streams, and eight concurrent request streams. A server that
offers 100 requests sets `peer_bidirectional_streams` to 100 and
`stream_capacity` to 106. A stream past the offer ends the connection with
`STREAM_LIMIT_ERROR`, and a peer stream that is released is offered again.

The streams the peer may still open keep their places. This side opens its own
in what is left, and past that `open_stream` is blocked with `storage_blocked`
until one of its own ends. The default holds what one side offers and as many
streams of its own. An HTTP/3 client can offer no bidirectional streams, since
a server opens none, and has their places for its requests.

A connection holds records for the streams it has open, six to a 4,096-byte
chunk, and one more chunk to find them by once more than 24 are open. Finding a
stream by its ID, accepting one and finding the next one with something to send
do not depend on how many are open. Streams with something to send take turns,
a frame each.

`assembly.send_budget` and `assembly.receive_budget` give the most bytes a
connection made with a `Config` can hold on quic's two lanes. With
`Config.tls_budget` and the host's `extra_budgets` that is all the memory it can
take from its source. By default they are 1,904,640 and 921,600 bytes. With a
`stream_capacity` of 106 they are 3,686,400 and 2,297,856, and with 1,024 they
are 13,676,544 and 9,998,336, as every stream may keep 4 KiB written and has a
partly filled chunk at its ends. What is not in use is not held.

The data limits of one `Config` size the account's budgets and are the limits
`encode_parameters` accepts and encodes.

A server passes the complete result from `connection.listener.commit` through
`apply_server_acceptance` before encoding parameters or calling `init_server`.
That single transaction preserves the received Initial destination used for
Initial keys, the original destination carried in the server transport
parameters, the client Initial source used as the peer destination, and the
optional Retry source. Address validation alone does not imply Retry.

The socket owner inventories routing IDs through `routing_snapshot`, `route_at`,
and `route_valid` on the assembly. Entries contain copied ID bytes plus source,
index, sequence, and generation. Publication happens only after driver
initialization. Retirement happens inside the serialized production binding
close callback. The current production core supports one stable sequence-zero
local routing ID. The inventory is deliberately bounded and generation-tagged
so later issuance can extend that contract without exposing CID-manager or
packet internals to the socket multiplexer.

Before that lookup, `connection.listener.classify_datagram` validates the
visible header invariants and copies the destination ID into its result. It
identifies a v1 or v2 Initial admission candidate, an unsupported nonzero
version that may receive Version Negotiation, and traffic that must already
have a route. Short headers take the socket owner's fixed local ID length.
Malformed, truncated, zero-length, and oversized datagrams return
`DATAGRAM_MALFORMED`; the result retains no input pointer. Retry construction is
also copying: `set_retry_source` copies caller bytes into the `listener.ConnectionId`
held by `Request`, so a socket owner never constructs a packet-layer ID or keeps
its source storage alive through `preflight`.

## Scheduling boundary

The division of labour is not symmetric and is worth stating outright.

**This library owns** the connection state machine, packet protection, recovery,
congestion control, path validation, streams, DATAGRAMs, the TLS adapter, and —
through `connection.assembly` — the construction of all of them from one
configuration.

**The consumer owns** the socket, the clock and the pump. It decides when to call
`generate` and where to send the bytes, when a timer fired, and when a received datagram arrives. It also owns the `Core` and
`Secrets` records themselves, at fixed addresses, with `Secrets` in secret-welded
storage.

`transport.Driver[T]` sits between the two. `transport.binding` supplies the
production `Protocol[Binding]` over a real `Core` and `Secrets`, and the assembly
constructs the driver over it, so an owner pumps datagrams through
`transport.generate` and `receive_datagram` and reaches streams
and DATAGRAMs through the driver's public handles.

`release_stream` reports `STATUS_BLOCKED` while either stream direction or
recovery-owned work is unsettled. A stale generation remains `STATUS_STALE`, and
an actual transport failure remains `STATUS_ERROR`, so HTTP/3 consumers do not
need stream-manager error constants.

The protocol context is typed rather than an untyped `ptr`, and that is a
correctness requirement rather than a convenience. Every connection operation
takes the public record and the secret-welded `Secrets` together, and mach
refuses to erase a secret-welded pointer to `ptr` — as it refuses `usize` to
`*Secrets` and `*Secrets` to `*u8`. A vtable with an opaque context can therefore
only ever be implemented by a test double whose context holds no secrets, which
is exactly what the tree contained before. `Protocol[T]` carries `context: *T`
and a `context_range` entry, because the same rule stops the driver taking the
context's byte range by casting it; the provider answers for its own memory the
way `handshake.provider_ranges` already does.

Two consequences are worth stating. The driver's own extent is anchored on a
public field rather than cast, since a `Driver[T]` over a secret context inherits
the weld. And the cancellation scope's callback is handed an untyped `ptr` by
`std.sync.cancel`, so it cannot reach the protocol at all: it records the
cancellation and the owner's next call performs the close, on the thread that
owns the protocol. `cancel_connection` stays synchronous, because the owner calls
it with the driver already typed.

## Connection driver contracts

`transport.Driver` is the version-neutral client and server application boundary. HTTP/3 can
open, accept, read, credit, write, finish, cancel, inspect, and release streams through
driver-owned public handles. It can send and receive QUIC DATAGRAM values and
inspect connection state without importing packet, crypto, recovery, congestion,
path, or stream implementation modules. A connection owner adapts the core's
direct serialized operations to its UDP scheduling boundary while retaining
`Secrets` in secret-welded storage.

The driver, its stream and DATAGRAM managers, protocol context, cancellation
scope, output slots, and every buffer referenced by an active output token have
fixed caller-owned addresses. They are not moved or reclaimed before
`finish_close` succeeds. The driver allocates nothing. Every public handle and
generated-datagram token carries a source, index, and generation. Capacity
exhaustion is reported before the protocol generator runs, and invalid, stale,
early, oversized, or backward-time operations publish no ownership change.
The caller assigns a nonzero source unique among simultaneously live drivers.

Incoming UDP payloads are borrowed only for the synchronous `receive_datagram`
callback. `receive_native` maps a completed `std.net.async.types.Packet` into the
same contract, including destination-address and interface metadata. Stream writes
and application DATAGRAM sends copy their inputs before returning. Stream reads
copy into application storage and return no flow-control credit; `credit_stream`
returns it once the caller has finished with those exact bytes. Received application DATAGRAM views remain borrowed
until their exact `DatagramToken` is released.

`generate` writes one protected QUIC datagram into caller storage, and the
protocol counts it as sent at the instant it was given. The buffer is the
caller's again at once and the driver keeps nothing about it, so a caller calls
`generate` until it stops answering `STATUS_OK` and submits everything it built
as one batch. `native_packet` turns a generated datagram into the
`std.net.async.types.Packet` that `submit_send_batch` takes. The caller puts the
datagrams on the wire in the order they were generated, and may drop one it
cannot send. The connection learns of that as it learns of any loss, from the
peer's acknowledgements or its own probe.

Timers are absolute monotonic deadlines carrying the driver source and protocol
generation. `on_timeout` revalidates both the deadline and generation before
advancing driver time. Early and obsolete observations do not affect later work.
Protocol callbacks are invoked under the connection lock and cannot reenter the
same driver. Same-thread reentry is rejected before lock acquisition. The guard
compares the caller's `std.sync.thread.current_token` with the running
callback's, which costs no system call. On linux x86_64 only the main thread or a
thread std spawned may call into a driver, since the token reads a thread pointer
that std installs on those threads alone. Immutable driver anchors and
lifecycle state are snapshotted around each callback, and unauthorized callback
mutation is restored and reported as a protocol error. Callbacks must be
transactional on non-OK returns.

The connection cancellation scope may be a child of a process or listener scope.
Cancellation and deadline propagation begin abortive close under the same lock as
input, output completion, timers, and application operations. Graceful close stops
new application work while continuing protocol input, timed work, and final
generated datagrams. Abortive close stops new generation. In both modes, existing
output tokens and delivered application DATAGRAM views retain their storage until
terminal completion or release.

Close is two-phase. `begin_close` borrows its reason only for the protocol callback,
which must copy anything it needs. `close_ready` preflights protocol ownership and
`finish_close` is idempotent after readiness. The driver then detaches cancellation
and invalidates stream and DATAGRAM storage only after all generated datagrams,
stream attempts, prepared DATAGRAM sends, and delivered DATAGRAM views have drained.
The initiating close cause and a later abortive terminal cause are preserved
separately.

`connection.assembly.release_closed` is the terminal transaction that makes a
finished connection and both backing classes reusable. It refuses without mutation until the
driver is closed, cancellation is detached, routing is retired, the core and TLS
provider are destroyed, and every manager lease and application borrower is gone.
Success removes retained protocol and configuration references while preserving
route epochs and generated-datagram slot generations. A second call after success
is idempotent. The next `init_client` or `init_server` may use the same assembly
address and backing records with a newly initialized TLS provider and
cancellation scope, and delayed routes or transport tokens from its prior use
remain stale.

Initialization has the same ownership boundary. A failed `init_client` or
`init_server` retires any route that was staged internally, releases core leases,
detaches the handshake adapter, destroys the caller's TLS engine only if it was
started (its memory is on the account being closed), and
closes every manager initialized by that attempt. If rollback retains ownership,
`InitResult.cleanup_retained` is true and both backing leases remain held.
`release_closed` retries that unpublished initialization cleanup without requiring
a live driver. Only complete cleanup clears both lease headers. `reusable`
confirms the complete rollback before a bounded owner reclaims either backing
class or returns the control record to its free list.

### Pending work

Two queries answer whether a connection holds work its host must act on, with
nothing changed and nothing allocated, so asking never alters what the connection
does next. A host's audit uses them to find a connection that holds work nobody
will drive. They follow `pending_work` in mach-http's h2 engine, split in two
because the work has two drivers here: `generate` sends output, and the stream
owner takes news through `ready_stream` and `accept_stream`.

| Query | Driven by | Pending when |
| --- | --- | --- |
| `pending_output(driver, now)` | `generate` | the next `generate` at `now` would produce a datagram |
| `pending_stream_news(driver)` | `ready_stream`, `accept_stream` | a stream has data, a fin, a reset or a flow-control opening its owner has not taken, or a peer stream has not been accepted |

`pending_stream_news` is O(1). `pending_output` takes the instant because a
delayed ACK, the pacer and the idle-cache deadline make the answer depend on time.
It answers for a buffer of at least the connection's maximum UDP payload. It
costs one frame choice of `generate`'s, a walk bounded by the connection's
stream and path capacity (22 streams and 2 paths in `connection.assembly`). The
core's answer comes from the same decisions `generate` takes: `generate` chooses
its frame with a pure `select_frame` and checks the packet with a pure
`plan_packet` (size, padding, header, history room, congestion, pacing and the
path's amplification limit) before it takes anything, and the query runs those
two. So the query and `generate` cannot drift apart, and `generate` checks that
the packet it encodes is the one it planned.

It is exact but for these edges:

- Pending handshake work answers true: new crypto the provider has not been
  polled for, a wake after the provider was refused memory, or a provider whose
  last poll did not end waiting for input (`core.handshake_pending`). Only
  running the provider tells whether it hands over a flight.
- A pool refusal answers false. Once the pool refuses a chunk a send needs, a
  send that needs one it does not hold waits for `storage_ready`, the account's
  wake, and both `generate` and the query pass over it until then. Before any
  refusal the pool is assumed to grant.
- A cancellation recorded but not yet applied answers true. The next call
  applies it, an abortive close the host must give the connection a turn for,
  although the `generate` that applies it sends nothing.

These answer false, as `generate` produces nothing for them: a closed or
abortively closing driver, a scope no longer active once its cancellation is
applied, an instant before the
driver's last call, and output held by congestion, the pacer or the amplification limit. The
pacer's hold ends at its deadline, which `timer` reports, and the query answers
true from that instant.

## Development

quic requires mach 8.23.0 or later. mach-std, mach-crypto, mach-tls and mach-pki are each
selected by a release range in `mach.toml` and pinned there by its `pin`.

```sh
mach dep pull .
mach build .
mach test . --all
```

mach tests only the selected artifact's closure, and the library does not
reach every test module, so the test-only `tests` artifact reaches them all. `--all` selects every
artifact, `tests` included.
`tools/test-selection` fails when a test under `src` is collected on no target.

Build products are written under `out/<target>/<profile>/`, the work
directory `mach.toml` names. The library is `lib/libquic.a` there
(`lib/libquic.lib` on windows).
