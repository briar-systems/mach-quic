[quic](../README.md) / [recovery](README.md) / **recovery**

# quic.recovery.recovery

Source: [`src/recovery/recovery.mach`](../../../../src/recovery/recovery.mach)

Uses types from [`quic.frame.frame`](../frame/frame.md), [`quic.storage.flight`](../storage/flight.md), [`quic.storage.ranges`](../storage/ranges.md).

| Type | | |
| :--- | :--- | :--- |
| [`Config`](#config) | `rec` |  |
| [`Rtt`](#rtt) | `rec` |  |
| [`SentPacket`](#sentpacket) | `rec` |  |
| [`History`](#history) | `rec` | the packets a space tracks, under their packet numbers |
| [`Timer`](#timer) | `rec` |  |
| [`Event`](#event) | `rec` |  |
| [`Settled`](#settled) | `rec` | packets that recovery has settled and next_event has not handed over yet, counted by event kind, and how far the walk over them has come |
| [`Recovery`](#recovery) | `rec` |  |
| [`OperationResult`](#operationresult) | `rec` |  |
| [`AckResult`](#ackresult) | `rec` |  |
| [`TimeoutResult`](#timeoutresult) | `rec` |  |
| [`DiscardResult`](#discardresult) | `rec` |  |

| Functions | |
| :--- | :--- |
| [`default_config`](#default_config) | |
| [`init`](#init) | the histories take their blocks from `storage`, only while packets are tracked |
| [`has_room`](#has_room) | whether packet `number` can be recorded as sent without taking a chunk |
| [`make_room`](#make_room) | makes sure packet `number` can be recorded as sent |
| [`drop_room`](#drop_room) | |
| [`release`](#release) | gives every block back and forgets what was tracked |
| [`update_rtt`](#update_rtt), [`current_pto`](#current_pto) | |
| [`initial_pto`](#initial_pto) | rfc 9000 8.2.4 and rfc 9002 6.2.2: the pto of a path with no rtt sample yet, from kInitialRtt and without backoff |
| [`timer`](#timer-1), [`set_handshake_keys`](#set_handshake_keys), [`confirm_handshake`](#confirm_handshake), [`set_peer_address_validated`](#set_peer_address_validated), [`set_amplification_blocked`](#set_amplification_blocked), [`reset_path`](#reset_path), [`set_max_ack_delay`](#set_max_ack_delay) | |
| [`on_untracked_sent`](#on_untracked_sent) | record a packet that carried nothing recoverable so an acknowledgement covering its number is accepted; it is never tracked for loss or rtt |
| [`on_packet_sent`](#on_packet_sent) | |
| [`next_event`](#next_event) | hands over the next packet recovery settled and forgets it: acknowledged ones first, then lost ones, each from the oldest |
| [`on_ack_path`](#on_ack_path) | applies an ACK frame |
| [`on_ack`](#on_ack) | |
| [`on_timeout_path`](#on_timeout_path) | as on_ack_path, the packets a loss timeout settles come from next_event |
| [`on_timeout`](#on_timeout) | |
| [`discard_space`](#discard_space) | drops the Initial or Handshake space with its keys |
| [`on_retry`](#on_retry) | starts over after a Retry, keeping only the packet numbers used |
| [`on_version_change`](#on_version_change) | starts over after a version change, as on_retry does, but with every packet number free again: the connection in the new version counts from zero |
| [`discard_all`](#discard_all) | drains every packet-number space during terminal connection teardown |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `TIMER_NONE` | `u8` | `0` |  |
| `TIMER_LOSS` | `u8` | `1` |  |
| `TIMER_PTO` | `u8` | `2` |  |
| `EVENT_ACKED` | `u8` | `1` |  |
| `EVENT_LOST` | `u8` | `2` |  |
| `EVENT_DISCARDED` | `u8` | `3` |  |
| `EVENT_RETRY` | `u8` | `4` |  |
| `TIMEOUT_NONE` | `u8` | `0` |  |
| `TIMEOUT_LOSS` | `u8` | `1` |  |
| `TIMEOUT_PROBE` | `u8` | `2` |  |
| `TIMEOUT_STALE` | `u8` | `3` |  |
| `TIMEOUT_EARLY` | `u8` | `4` |  |
| `TIMEOUT_ERROR` | `u8` | `5` |  |
| `ERROR_NONE` | `u8` | `0` |  |
| `ERROR_STATE` | `u8` | `1` |  |
| `ERROR_SPACE` | `u8` | `2` |  |
| `ERROR_STORAGE` | `u8` | `3` | the pool refused a block the packet's record needs |
| `ERROR_PACKET_NUMBER` | `u8` | `4` |  |
| `ERROR_TIME` | `u8` | `5` |  |
| `ERROR_OVERFLOW` | `u8` | `6` |  |
| `ERROR_ACK` | `u8` | `7` |  |
| `ERROR_ECN` | `u8` | `8` |  |

## Types

### Config

```mach
pub rec Config {
    initial_rtt_ns:                  u64;
    granularity_ns:                  u64;
    max_ack_delay_ns:                u64;
    packet_threshold:                u64;
    persistent_congestion_threshold: u8;
    max_pto_backoff:                 u8;
}
```

### Rtt

```mach
pub rec Rtt {
    latest_ns:          u64;
    minimum_ns:         u64;
    smoothed_ns:        u64;
    variance_ns:        u64;
    first_sample_at_ns: u64;
    has_sample:         bool;
}
```

### SentPacket

```mach
pub rec SentPacket {
    number:                u64;
    sent_at_ns:            u64;
    bytes:                 usize;
    owner:                 u64;
    path_source:           u64;
    path_index:            usize;
    path_generation:       u64;
    ecn:                   u8;
    ack_eliciting:         bool;
    in_flight:             bool;
    sent_after_rtt_sample: bool;
    # the event that settled it, 0 while it is tracked
    settled: u8;
}
```

### History

```mach
pub rec History {
    packets:                  quic.storage.flight.Flight[SentPacket];
    len:                      usize;
    largest_sent:             u64;
    largest_acked:            u64;
    loss_time_ns:             u64;
    last_ack_eliciting_at_ns: u64;
    ack_eliciting_in_flight:  usize;
    has_largest_sent:         bool;
    has_largest_acked:        bool;
    active:                   bool;
}
```

the packets a space tracks, under their packet numbers. `len` counts the
tracked ones, not those settled and waiting for next_event

### Timer

```mach
pub rec Timer {
    armed:       bool;
    kind:        u8;
    space:       u8;
    deadline_ns: u64;
    generation:  u64;
}
```

### Event

```mach
pub rec Event {
    kind:                  u8;
    space:                 u8;
    number:                u64;
    sent_at_ns:            u64;
    bytes:                 usize;
    owner:                 u64;
    path_source:           u64;
    path_index:            usize;
    path_generation:       u64;
    ecn:                   u8;
    ack_eliciting:         bool;
    in_flight:             bool;
    sent_after_rtt_sample: bool;
}
```

### Settled

```mach
pub rec Settled {
    counts: [5]usize;
    total:  usize;
    kind:   u8;
    space:  usize;
    number: u64;
}
```

packets that recovery has settled and next_event has not handed over yet,
counted by event kind, and how far the walk over them has come

### Recovery

```mach
pub rec Recovery {
    spaces:                   [3]History;
    settled:                  Settled;
    storage:                  quic.storage.ranges.Source;
    rtt:                      Rtt;
    config:                   Config;
    timer:                    Timer;
    bytes_in_flight:          usize;
    pto_count:                u32;
    last_sent_at_ns:          u64;
    latest_acked_sent_at_ns:  u64;
    persistent_start_ns:      u64;
    persistent_end_ns:        u64;
    valid:                    bool;
    has_last_sent:            bool;
    has_latest_acked_sent:    bool;
    persistent_active:        bool;
    handshake_confirmed:      bool;
    handshake_keys_available: bool;
    peer_address_validated:   bool;
    amplification_blocked:    bool;
}
```

### OperationResult

```mach
pub rec OperationResult {
    ok:    bool;
    error: u8;
    timer: Timer;
}
```

### AckResult

```mach
pub rec AckResult {
    ok:                    bool;
    error:                 u8;
    event_count:           usize;
    acked_count:           usize;
    lost_count:            usize;
    persistent_congestion: bool;
    timer:                 Timer;
}
```

### TimeoutResult

```mach
pub rec TimeoutResult {
    status:                u8;
    error:                 u8;
    event_count:           usize;
    probe_count:           u8;
    probe_space:           u8;
    probe_owner:           u64;
    persistent_congestion: bool;
    has_probe_owner:       bool;
    timer:                 Timer;
}
```

### DiscardResult

```mach
pub rec DiscardResult {
    ok:          bool;
    error:       u8;
    event_count: usize;
    timer:       Timer;
}
```

## Functions

### default_config

```mach
pub fun default_config() Config
```

### init

```mach
pub fun init(storage: quic.storage.ranges.Source, config: Config) Recovery
```

the histories take their blocks from `storage`, only while packets are tracked

### has_room

```mach
pub fun has_room(recovery: *Recovery, pn_space: u8, number: u64) bool
```

whether packet `number` can be recorded as sent without taking a chunk

### make_room

```mach
pub fun make_room(recovery: *Recovery, pn_space: u8, number: u64) bool
```

makes sure packet `number` can be recorded as sent. false when the pool
refuses. room that is then not used goes back through drop_room

### drop_room

```mach
pub fun drop_room(recovery: *Recovery, pn_space: u8, number: u64)
```

### release

```mach
pub fun release(recovery: *Recovery)
```

gives every block back and forgets what was tracked

### update_rtt

```mach
pub fun update_rtt(recovery: *Recovery, latest_ns: u64, ack_delay_ns: u64, sample_at_ns: u64) bool
```

### current_pto

```mach
pub fun current_pto(recovery: *Recovery, application: bool) u64
```

### initial_pto

```mach
pub fun initial_pto(recovery: *Recovery, application: bool) u64
```

rfc 9000 8.2.4 and rfc 9002 6.2.2: the pto of a path with no rtt sample yet,
from kInitialRtt and without backoff

### timer

```mach
pub fun timer(recovery: *Recovery) Timer
```

### set_handshake_keys

```mach
pub fun set_handshake_keys(recovery: *Recovery, available: bool, now_ns: u64) OperationResult
```

### confirm_handshake

```mach
pub fun confirm_handshake(recovery: *Recovery, now_ns: u64) OperationResult
```

### set_peer_address_validated

```mach
pub fun set_peer_address_validated(recovery: *Recovery, validated: bool, now_ns: u64) OperationResult
```

### set_amplification_blocked

```mach
pub fun set_amplification_blocked(recovery: *Recovery, blocked: bool, now_ns: u64) OperationResult
```

### reset_path

```mach
pub fun reset_path(recovery: *Recovery, now_ns: u64) OperationResult
```

### set_max_ack_delay

```mach
pub fun set_max_ack_delay(recovery: *Recovery, value_ns: u64,
    now_ns: u64) OperationResult
```

### on_untracked_sent

```mach
pub fun on_untracked_sent(recovery: *Recovery, pn_space: u8, number: u64,
    sent_at_ns: u64) OperationResult
```

record a packet that carried nothing recoverable so an acknowledgement
covering its number is accepted; it is never tracked for loss or rtt

### on_packet_sent

```mach
pub fun on_packet_sent(recovery: *Recovery, pn_space: u8, sent: SentPacket) OperationResult
```

### next_event

```mach
pub fun next_event(recovery: *Recovery, event: *Event) bool
```

hands over the next packet recovery settled and forgets it: acknowledged
ones first, then lost ones, each from the oldest. false once none is left.
nothing else can be settled before then

### on_ack_path

```mach
pub fun on_ack_path(recovery: *Recovery, pn_space: u8, ack: *quic.frame.frame.Frame,
    received_at_ns: u64, ack_delay_exponent: u8,
    path_source: u64, path_index: usize,
    path_generation: u64) AckResult
```

applies an ACK frame. the packets it settles come from next_event, and until
they are all taken nothing more is settled

### on_ack

```mach
pub fun on_ack(recovery: *Recovery, pn_space: u8, ack: *quic.frame.frame.Frame,
    received_at_ns: u64, ack_delay_exponent: u8) AckResult
```

### on_timeout_path

```mach
pub fun on_timeout_path(recovery: *Recovery, now_ns: u64, generation: u64,
    path_source: u64, path_index: usize,
    path_generation: u64) TimeoutResult
```

as on_ack_path, the packets a loss timeout settles come from next_event

### on_timeout

```mach
pub fun on_timeout(recovery: *Recovery, now_ns: u64, generation: u64) TimeoutResult
```

### discard_space

```mach
pub fun discard_space(recovery: *Recovery, pn_space: u8, now_ns: u64) DiscardResult
```

drops the Initial or Handshake space with its keys. the packets it tracked
come from next_event

### on_retry

```mach
pub fun on_retry(recovery: *Recovery, now_ns: u64) DiscardResult
```

starts over after a Retry, keeping only the packet numbers used. every
tracked packet comes from next_event

### on_version_change

```mach
pub fun on_version_change(recovery: *Recovery, now_ns: u64) DiscardResult
```

starts over after a version change, as on_retry does, but with every packet
number free again: the connection in the new version counts from zero

### discard_all

```mach
pub fun discard_all(recovery: *Recovery, now_ns: u64) DiscardResult
```

drains every packet-number space during terminal connection teardown

