[quic](../README.md) / [connection](README.md) / **credentials_simulated**

# quic.connection.credentials_simulated

the ed25519 test chain shared by every binding that needs a real mach-tls peer

Source: [`src/connection/credentials_simulated.mach`](../../../../src/connection/credentials_simulated.mach)

| Functions | |
| :--- | :--- |
| [`test_clock`](#test_clock) | one clock every test engine reads, frozen inside the test chain's validity |
| [`deterministic_entropy`](#deterministic_entropy) | |
| [`load_credentials`](#load_credentials) | an ed25519 chain for api.example.com valid from 2026-08-28 to 2027-08-28 |
| [`anchor`](#anchor) | the root the leaf chains to, for a client trust store |
| [`issue`](#issue) | writes a certificate for api.example.com, good for a server and a client, with `padding` bytes in an extension nobody knows |
| [`issuer`](#issuer) | the root what issue writes chains to |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `VERIFICATION_TIME` | `i64` | `1800000000` |  |
| `ROOT_LENGTH` | `usize` | `341` |  |
| `LEAF_LENGTH` | `usize` | `393` |  |

## Functions

### test_clock

```mach
pub fun test_clock() *tls.clock.Source
```

one clock every test engine reads, frozen inside the test chain's validity

### deterministic_entropy

```mach
#[constant_time("soft")]
pub fun deterministic_entropy(context: ptr, secret_context: *^u8,
    destination: *^u8, length: usize) i64
```

### load_credentials

```mach
pub fun load_credentials(identity: *tls.cert.credentials.Identity,
    chain_storage: *pki.cert.Certificate,
    key: *crypto.encoding.keys.PrivateKey, owner: *crypto.secret.Allocator) bool
```

an ed25519 chain for api.example.com valid from 2026-08-28 to 2027-08-28

### anchor

```mach
pub fun anchor() pki.cert.Certificate
```

the root the leaf chains to, for a client trust store

### issue

```mach
pub fun issue(serial: u8, padding: usize, output: crypto.contracts.Buffer) usize
```

writes a certificate for api.example.com, good for a server and a client,
with `padding` bytes in an extension nobody knows. it has the key that
load_credentials gives, and issuer() signed it

| Parameter | |
| :--- | :--- |
| `serial` | tells one certificate from another |
| `padding` | 0 for no such extension |
| `output` | takes the certificate |
| **returns** | its length, 0 when it did not fit |

### issuer

```mach
pub fun issuer() pki.cert.Certificate
```

the root what issue writes chains to

