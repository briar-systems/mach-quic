[quic](../README.md) / [stream](README.md) / **table**

# quic.stream.table

the streams a connection has open, each found by the index of its record and
by its stream ID

records lie in runs. a run is one pool chunk, or a part of an array the
caller lent. it is taken only when every record in the runs held is in use,
and given back when the last one in it goes, so a table holds what is open
and not what it could hold. a record never moves while it is in use

the directory says where each run is and which of its records are in use, and
it chains the records of a stream ID's bucket. it lies in the table itself up
to INLINE_RUNS runs, and in one pool chunk past them

T is the record. the table reads its `id: u64` and keeps its `chain: Link`

Source: [`src/stream/table.mach`](../../../../src/stream/table.mach)

Uses types from [`quic.storage.ranges`](../storage/ranges.md), [`quic.storage.source`](../storage/source.md).

| Type | | |
| :--- | :--- | :--- |
| [`Link`](#link) | `def` | an index as records store it: 0 is no record, so a zeroed link is none |
| [`Directory`](#directory) | `uni` |  |
| [`Table`](#table) | `rec` | lent:     the caller's records, or nil to take runs from the pool capacity: records there may be in use at once count:    records in use room:     records free in the runs held spilled:  which of the two the directory is held:     the runs held, a bit each open:     those of them with a record free |

| Functions | |
| :--- | :--- |
| [`link_to`](#link_to), [`linked`](#linked) | |
| [`make`](#make) | an empty table, which holds no chunk |
| [`per_run`](#per_run) | records one run holds |
| [`chunks_for`](#chunks_for) | the most chunks a table made for `capacity` records takes from the pool |
| [`at`](#at) | the record in use at `index`, or nil |
| [`find`](#find) | the index of the stream with `id`, or NONE |
| [`next`](#next) | the first record in use at `index` or after it, or NONE |
| [`reserve`](#reserve) | holds the runs for `count` more records, each of which is then claimed |
| [`claim`](#claim) | puts a record at the lowest index free and answers it |
| [`drop`](#drop) | frees the record in use at `index`, and gives its run back once that is empty |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MAX_RECORDS` | `usize` | `1024` | the most records a table can be made for |
| `NONE` | `usize` | `0xffffffffffffffff` | no record |

## Types

### Link

```mach
pub def Link: u16
```

an index as records store it: 0 is no record, so a zeroed link is none

### Directory

```mach
pub uni Directory {
    small: Small;
    spill: quic.storage.source.Chunk;
}
```

### Table

```mach
pub rec Table[T] {
    lent:      *T;
    capacity:  usize;
    count:     usize;
    room:      usize;
    directory: Directory;
    spilled:   bool;
    held:      [WORDS]u64;
    open:      [WORDS]u64;
}
```

lent:     the caller's records, or nil to take runs from the pool
capacity: records there may be in use at once
count:    records in use
room:     records free in the runs held
spilled:  which of the two the directory is
held:     the runs held, a bit each
open:     those of them with a record free

## Functions

### link_to

```mach
pub fun link_to(index: usize) Link
```

### linked

```mach
pub fun linked(link: Link) usize
```

### make

```mach
pub fun make[T](lent: *T, capacity: usize) Table[T]
```

an empty table, which holds no chunk

| Parameter | |
| :--- | :--- |
| `lent` | `capacity` records the table keeps to itself, or nil |
| `capacity` | at most MAX_RECORDS |

### per_run

```mach
pub fun per_run[T]() usize
```

records one run holds. a pool chunk keeps its own identity behind them

### chunks_for

```mach
pub fun chunks_for[T](capacity: usize) usize
```

the most chunks a table made for `capacity` records takes from the pool

### at

```mach
pub fun at[T](table: *Table[T], index: usize) *T
```

the record in use at `index`, or nil

### find

```mach
pub fun find[T](table: *Table[T], id: u64) usize
```

the index of the stream with `id`, or NONE

### next

```mach
pub fun next[T](table: *Table[T], index: usize) usize
```

the first record in use at `index` or after it, or NONE

### reserve

```mach
pub fun reserve[T](table: *Table[T], from: *quic.storage.ranges.Source, count: usize) bool
```

holds the runs for `count` more records, each of which is then claimed. false
when that is past the capacity or the pool refuses a chunk, with none taken

### claim

```mach
pub fun claim[T](table: *Table[T], record: T) usize
```

puts a record at the lowest index free and answers it. the caller has
reserved it

### drop

```mach
pub fun drop[T](table: *Table[T], from: *quic.storage.ranges.Source, index: usize)
```

frees the record in use at `index`, and gives its run back once that is empty

