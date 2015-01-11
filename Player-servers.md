
Player programs run as TCP servers, accepting bouts with all comers.

Player servers must use [ZeroMQ](http://zeromq.org/) and open sockets of type `REP`.

The data format is [Transit](https://github.com/cognitect/transit-format).

## Hatto protocol

All messages are sent as maps with keyword keys including at least `:type`.

Communicating with the runner:

```
_runner_ {:type :invite, :bout-id string}
_player_ {:type :join, :bout-id string}
_runner_ {:type :identify}
_player_ {:type :ident, ...}
_runner_ {:type :react, :data {...}}
_player_ {:type :actions, :data {...}}
...
_runner_ {:type :finished}
_player_ {:type :bye}
```
