[quic](../README.md) / [storage](README.md) / **flight**

# quic.storage.flight

records of what is in flight, each under a key of its own

a block of records is one pool chunk, taken when the first record in it is
put and given back when the last one goes, so a table holds what is in flight
and nothing when idle. keys only grow, which is what keeps blocks full: a
block is the run of keys that share it, and a key finds its record without a
search. the owning account bounds how many blocks there are, and a refused
chunk leaves the table as it was

Source: [`src/storage/flight.mach`](../../../../src/storage/flight.mach)

Uses types from [`quic.storage.chunks`](chunks.md), [`quic.storage.ranges`](ranges.md).

| Type | | |
| :--- | :--- | :--- |
| [`Flight`](#flight) | `rec` |  |

| Functions | |
| :--- | :--- |
| [`per_block`](#per_block) | records one block holds |
| [`chunks_for`](#chunks_for) | the chunks that hold `count` records under consecutive keys, the list of blocks included |
| [`shares_block`](#shares_block) | whether records under two keys go in one block |
| [`has_room`](#has_room) | whether a record can be put under `key` without taking a chunk |
| [`make_room`](#make_room) | takes the block `key` falls in when it is not held |
| [`drop_room`](#drop_room) | gives back the block of `key` when no record is in it |
| [`put`](#put) | puts a record under a key no record is under |
| [`find`](#find) | the record under `key`, or nil |
| [`remove`](#remove) | forgets the record under `key`, and its block once that was the last in it |
| [`next`](#next) | the lowest key in use that is at least `key`, or NONE |
| [`clear`](#clear) | forgets every record and gives every block back |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `u64` | `0xffffffffffffffff` | no key a table can hold |

## Types

### Flight

```mach
pub rec Flight[T] {
    blocks: quic.storage.chunks.Chunks;
    live:   usize;
}
```

## Functions

### per_block

```mach
pub fun per_block[T]() usize
```

records one block holds

### chunks_for

```mach
pub fun chunks_for[T](count: usize) usize
```

the chunks that hold `count` records under consecutive keys, the list of
blocks included

### shares_block

```mach
pub fun shares_block[T](a: u64, b: u64) bool
```

whether records under two keys go in one block

### has_room

```mach
pub fun has_room[T](flight: *Flight[T], key: u64) bool
```

whether a record can be put under `key` without taking a chunk

### make_room

```mach
pub fun make_room[T](flight: *Flight[T], from: *quic.storage.ranges.Source, key: u64) bool
```

takes the block `key` falls in when it is not held. false when the pool
refuses, with nothing changed. a block taken for a record that is then not
put goes back through drop_room

### drop_room

```mach
pub fun drop_room[T](flight: *Flight[T], from: *quic.storage.ranges.Source, key: u64)
```

gives back the block of `key` when no record is in it

### put

```mach
pub fun put[T](flight: *Flight[T], key: u64, value: T) *T
```

puts a record under a key no record is under. the caller has made room. the
address holds until the record is removed

### find

```mach
pub fun find[T](flight: *Flight[T], key: u64) *T
```

the record under `key`, or nil

### remove

```mach
pub fun remove[T](flight: *Flight[T], from: *quic.storage.ranges.Source, key: u64) bool
```

forgets the record under `key`, and its block once that was the last in it

### next

```mach
pub fun next[T](flight: *Flight[T], key: u64) u64
```

the lowest key in use that is at least `key`, or NONE

### clear

```mach
pub fun clear[T](flight: *Flight[T], from: *quic.storage.ranges.Source)
```

forgets every record and gives every block back

