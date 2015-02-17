
Player programs run as TCP servers, accepting bouts with all comers.

Player servers must bind [ZeroMQ](http://zeromq.org/) sockets.

The data format is [Transit](https://github.com/cognitect/transit-format) MessagePack.

## Protocol

All messages are sent as maps with keyword keys including at least `:type`.

### Prelude

* Runner sends `{:type :invite, :bout-id string}`
  * Player responds with `{:type :join, :bout-id string}`
* Runner sends `{:type :identify}`
  * Player responds with `{:type :ident, :data {...}}`

The ident data must include keys `:creature-type`, `:name`, `:version`.

### Main loop

* Runner sends `{:type :react, :bout-id string, :data {...}}`
  * Player responds with `{:type :actions, :data {...}}`

The data sent by the runner is not the full scene perception. For efficiency, only changed values are sent. Specifically, considering the data as a tree of nested maps, keys are omitted when their values remain constant. When a key-value is to be removed, it is included with a `nil` value.

### Epilogue

1. Runner sends `{:type :finished, :bout-id string, :winner id}`
  * Player responds with `{:type :bye}`

The winner id is `nil` if there was no winner, such as in a `sumo` game when the time limit is reached.
