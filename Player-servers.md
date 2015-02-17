
Player programs run as TCP servers, accepting bouts with all comers.

Player servers must bind [ZeroMQ](http://zeromq.org/) sockets.

The data format is [Transit](https://github.com/cognitect/transit-format) MessagePack.

## Protocol

All messages are sent as maps with keyword keys including at least `:type`.

Session with the runner:

_runner_ `{:type :invite, :bout-id string}`  
**player** `{:type :join, :bout-id string}`  
_runner_ `{:type :identify}`  
**player** `{:type :ident, ...}`  
loop:  
_runner_ `{:type :react, :bout-id string, :data {...}}`  
**player** `{:type :actions, :data {...}}`  
...  
_runner_ `{:type :finished, :bout-id string}`  
**player** `{:type :bye}`  

