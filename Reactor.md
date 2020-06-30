## Overview

`Reactor` is the object that is rerturn by all functions of this package. It implements the `Promise` interface, so it can be used as a promise (`then`, `catch`, `finally`) or with the `async`/`await`.

## Generic parameters
It has two generic parameter:
- `R`: the type of the resolved value when the reactor is fulfilled.
- `C`: the type of the resolved value when the reactor is cancelled.

## Properties
It has the following properties: 
- `message` *(`Promise<Message>`)*: the promise of the message that is sent by the function.
- `value` *(`Promise<R | C>`)*: a promise that is resolved when the reactor is resolved that return the resolved value.

## Methods
It has the same methods as a `Promise` (`then`, `catch`, `finally`) and the following:
- `cancel`: cancel the reactor.

## ResolvedReactor
When the reactor is resolved it return a `ResolvedReactor` with the following properties:
- `message` *(`Message`)*: the message that was sent by the function.
- `status` *(`string`)*: the status of reactor with on of the following values:
  - `fulfilled`: the reactor is fulfilled.
  - `cancelled`: the reactor has been cancelled by the `Reactor#cancel` function.
  - `timeout`: the time set by [`ReactorOptions#duration`](https://github.com/baanloh/d-reactor/wiki/ReactorOptions) is up.
- `value` *(`R | C`)*: the value returned by the function. The type depends on the `status`:
  - `R`: if `status` is `fulfilled`.
  - `C`: if `status` is `cancelled` or `timeout`.