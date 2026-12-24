[quic](../README.md) / [stream](README.md) / **queue**

# quic.stream.queue

queues of streams, linked through the streams' own records

a stream joins a queue when it comes to owe something, and leaves it when it
no longer does, so whoever serves the queue visits no other stream. each
queue is first in, first out, and a stream may be in any number of them

T is the table's record. a queue keeps its `links: [n]Links` and its
`queued: u8`, a bit for each queue it is in. `which` numbers a queue in both
the caller's array of queues and a record's array of links

Source: [`src/stream/queue.mach`](../../../../src/stream/queue.mach)

Uses types from [`quic.stream.table`](table.md).

| Type | | |
| :--- | :--- | :--- |
| [`Queue`](#queue) | `rec` |  |
| [`Links`](#links) | `rec` |  |

| Functions | |
| :--- | :--- |
| [`contains`](#contains) | |
| [`first`](#first) | the stream at the head, or table.NONE |
| [`after`](#after) | the stream behind the one at `index`, which is queued, or table.NONE |
| [`push`](#push) | puts the stream at `index` last |
| [`remove`](#remove) | takes the stream at `index` out, wherever in the queue it is |

---

## Types

### Queue

```mach
pub rec Queue {
    head: quic.stream.table.Link;
    tail: quic.stream.table.Link;
}
```

### Links

```mach
pub rec Links {
    previous: quic.stream.table.Link;
    next:     quic.stream.table.Link;
}
```

## Functions

### contains

```mach
pub fun contains[T](record: *T, which: usize) bool
```

### first

```mach
pub fun first(queues: *Queue, which: usize) usize
```

the stream at the head, or table.NONE

### after

```mach
pub fun after[T](records: *quic.stream.table.Table[T], which: usize, index: usize) usize
```

the stream behind the one at `index`, which is queued, or table.NONE

### push

```mach
pub fun push[T](records: *quic.stream.table.Table[T], queues: *Queue, which: usize, index: usize)
```

puts the stream at `index` last. one already queued keeps its place

### remove

```mach
pub fun remove[T](records: *quic.stream.table.Table[T], queues: *Queue, which: usize, index: usize)
```

takes the stream at `index` out, wherever in the queue it is

