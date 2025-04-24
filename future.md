# Future Module

A future represents the result of
an asynchrounous operation.

Required Event Handlers:
- Update(dt)

## Functions

```lua
function make_future() -> future
```
Constructs an empty future object.

## future class

This class represents a future to be used over the network. It contains methods that make asynchronous programming much easier, and allows functions to return immediately and have their result be filled at an indeterminate point in the time.

Inheritance Tree: future : object

### Member Functions

```lua
function future:get() -> any | nil
```
Returns the result of the future (if it exists).

```lua
function future:peek() -> boolean
```
Check to see if the future has been completed.

```lua
function future:resolve(result: any) -> nil
```
Fills the result of the future and marks it as completed.

```lua
function future:wait(callback: function) -> nil
```
Assigns a callback to the future that will automatically get
called when the future resolves.

```lua
function future:wait_all(future_table: table <integer, future>, callback: function) -> nil
```
Waits for all futures in a table to be completed before passing a table
of results to the callback.