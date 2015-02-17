
Player programs run as TCP servers, accepting bouts with all comers.

Player servers must bind [ZeroMQ](http://zeromq.org/) sockets.

The data format is [Transit](https://github.com/cognitect/transit-format) MessagePack.

## Protocol

All messages are sent as maps with keyword keys including at least `:type`.

### Prelude

1. Runner sends `{:type :invite, :bout-id string}`
  * Player responds with `{:type :join, :bout-id string}`
2. Runner sends `{:type :identify}`
  * Players responds with `{:type :ident, ...}`

### Main loop

* Runner sends `{:type :react, :bout-id string, :data {...}}`
  * Player responds with `{:type :actions, :data {...}}`

### Epilogue

1. Runner sends `{:type :finished, :bout-id string}`
  * Player responds with `{:type :bye}`

