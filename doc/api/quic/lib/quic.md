[quic](../README.md) / [lib](README.md) / **quic**

# quic.lib.quic

Source: [`src/lib/quic.mach`](../../../../src/lib/quic.mach)

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `VERSION` | `str` | `$mach.project.version` |  |

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `packet` | `module` | [`quic.packet.packet`](../packet/packet.md) |  |
| `frame` | `module` | [`quic.frame.frame`](../frame/frame.md) |  |
| `varint` | `module` | [`quic.wire.varint`](../wire/varint.md) |  |
| `transport_parameters` | `module` | [`quic.transport_parameters`](../transport_parameters.md) |  |
| `protection` | `module` | [`quic.crypto.protection`](../crypto/protection.md) | rfc 9001 and rfc 9369 packet protection over caller-owned storage |
| `vectors` | `module` | [`quic.crypto.vectors`](../crypto/vectors.md) | official vectors and adversarial packet-protection lifecycle tests |
| `recovery` | `module` | [`quic.recovery.recovery`](../recovery/recovery.md) |  |
| `ack` | `module` | [`quic.recovery.ack`](../recovery/ack.md) |  |
| `controller` | `module` | [`quic.congestion.controller`](../congestion/controller.md) |  |
| `pacer` | `module` | [`quic.congestion.pacer`](../congestion/pacer.md) |  |
| `stream` | `module` | [`quic.stream.stream`](../stream/stream.md) |  |
| `datagram` | `module` | [`quic.stream.datagram`](../stream/datagram.md) |  |
| `path` | `module` | [`quic.path.path`](../path/path.md) |  |
| `admission` | `module` | [`quic.connection.admission`](../connection/admission.md) | server connection admission charged before expensive allocation |
| `cid` | `module` | [`quic.connection.cid`](../connection/cid.md) | bounded connection id lifecycle |
| `token` | `module` | [`quic.connection.token`](../connection/token.md) | authenticated address and retry tokens with owned replay protection |
| `handshake` | `module` | [`quic.connection.handshake`](../connection/handshake.md) | production-shaped tls handshake adapter for quic crypto streams |
| `handshake_simulated` | `module` | [`quic.connection.handshake_simulated`](../connection/handshake_simulated.md) |  |
| `tls_client` | `module` | [`quic.connection.tls_client`](../connection/tls_client.md) | typed mach-tls client binding for quic handshake ownership |
| `tls_server` | `module` | [`quic.connection.tls_server`](../connection/tls_server.md) | typed mach-tls server binding driven against a real mach-tls client |
| `listener` | `module` | [`quic.connection.listener`](../connection/listener.md) | stateless server preflight and pre-allocation admission |
| `negotiation` | `module` | [`quic.connection.negotiation`](../connection/negotiation.md) | client version negotiation and Retry restart lifecycle |
| `core` | `module` | [`quic.connection.core`](../connection/core.md) | serialized QUIC connection engine with split public and secret state |
| `core_simulated` | `module` | [`quic.connection.core_simulated`](../connection/core_simulated.md) |  |
| `transport` | `module` | [`quic.transport`](../transport.md) | bounded public quic connection driver |
| `simulated` | `module` | [`quic.transport.simulated`](../transport/simulated.md) |  |

