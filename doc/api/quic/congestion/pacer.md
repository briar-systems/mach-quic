[quic](../README.md) / [congestion](README.md) / **pacer**

# quic.congestion.pacer

Source: [`src/congestion/pacer.mach`](../../../../src/congestion/pacer.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Config`](#config) | `rec` |  |
| [`State`](#state) | `rec` |  |
| [`Readiness`](#readiness) | `rec` | when the rate lets a packet leave |
| [`OperationResult`](#operationresult) | `rec` |  |

| Functions | |
| :--- | :--- |
| [`default_config`](#default_config), [`init`](#init) | |
| [`sync`](#sync) | moves the budget up to `now_ns` and takes the window and round trip it grows by from then on |
| [`reconfigure`](#reconfigure) | |
| [`readiness`](#readiness-1) | when a packet of `packet_bytes` may leave under `congestion_window` and `smoothed_rtt_ns` |
| [`on_packet_sent`](#on_packet_sent) | spends the budget on a packet that leaves now |
| [`reset`](#reset) | |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `ERROR_NONE` | `u8` | `0` |  |
| `ERROR_STATE` | `u8` | `1` |  |
| `ERROR_CONFIG` | `u8` | `2` |  |
| `ERROR_TIME` | `u8` | `3` |  |
| `ERROR_PACKET` | `u8` | `4` |  |
| `ERROR_OVERFLOW` | `u8` | `5` |  |

## Types

### Config

```mach
pub rec Config {
    max_datagram_size: u64;
    maximum_burst:     u64;
    gain_numerator:    u32;
    gain_denominator:  u32;
    # how long the pacing rate may be sent ahead of time. 0 holds every burst to
    # maximum_burst
    quantum_ns: u64;
}
```

### State

```mach
pub rec State {
    config:            Config;
    congestion_window: u64;
    smoothed_rtt_ns:   u64;
    last_update_ns:    u64;
    # bytes per nanosecond, and the most that leaves back to back
    rate:   f64;
    burst:  f64;
    budget: f64;
    valid:  bool;
}
```

### Readiness

```mach
pub rec Readiness {
    ok:          bool;
    error:       u8;
    ready:       bool;
    ready_at_ns: u64;
}
```

when the rate lets a packet leave

| Field | Type | |
| :--- | :--- | :--- |
| `ok` | `bool` | false with `error` set when the question makes no sense |
| `ready` | `bool` | whether it may leave now |
| `ready_at_ns` | `u64` | the instant it may leave, now when it is ready |

### OperationResult

```mach
pub rec OperationResult {
    ok:    bool;
    error: u8;
}
```

## Functions

### default_config

```mach
pub fun default_config(max_datagram_size: u64, initial_window: u64) Config
```

### init

```mach
pub fun init(config: Config, congestion_window: u64, smoothed_rtt_ns: u64, now_ns: u64) State
```

### sync

```mach
pub fun sync(state: *State, now_ns: u64, congestion_window: u64, smoothed_rtt_ns: u64) OperationResult
```

moves the budget up to `now_ns` and takes the window and round trip it grows
by from then on. a state it refuses is left as it was

### reconfigure

```mach
pub fun reconfigure(state: *State, config: Config, now_ns: u64,
    congestion_window: u64, smoothed_rtt_ns: u64) OperationResult
```

### readiness

```mach
pub fun readiness(state: *State, now_ns: u64, congestion_window: u64, smoothed_rtt_ns: u64,
    packet_bytes: u64) Readiness
```

when a packet of `packet_bytes` may leave under `congestion_window` and
`smoothed_rtt_ns`. it changes nothing: on_packet_sent spends the budget

### on_packet_sent

```mach
pub fun on_packet_sent(state: *State, now_ns: u64, congestion_window: u64, smoothed_rtt_ns: u64,
    packet_bytes: u64) OperationResult
```

spends the budget on a packet that leaves now. one larger than what is left
takes all of it

### reset

```mach
pub fun reset(state: *State, congestion_window: u64, smoothed_rtt_ns: u64, now_ns: u64) OperationResult
```

