# Net Module

Handles networked and asynchronous
operations

Required Event Handlers:
- Receive(from, type, ...)

## Variables

```lua
host_id: integer = 1
```
Constant for the net ID of the host.

```lua
all_players: integer = 0
```
Constant for the Send() function to send to all players.

## Functions

```lua
function set_function(name: string, func: function) -> nil
```
Registers a function with the given string name to be called remotely using async functions.

```lua
function get_function(name: string) -> function
```
Retrieves the corresponding function pair from its string name.
Falls back to globals if not found:
(NOT RECOMMENDED TO USE GLOBALS OTHER THAN STOCK FUNCTIONS).

```lua
function is_singleplayer_or_solo() -> boolean
```
Returns true if the game being played is singleplayer or a solo strat/mpi.

```lua
function async(who: integer, func_string: string, ...: any) -> future | table <integer, future>
```
Dispatches an asynchrounous call with the variadic parameters to the given player (or all players),
returns a future that may contain a result, or a table of futures (one for each player)
if you sent the request to all players (nil or 0 or net.all_players).

```lua
function async_callback(who: integer, callback: function, func_string: string, ...: any) -> nil
```
Automatically fetches the result of the asynchrounous call
when it's available by passing it as a parameter to the callback.
If there are multiple results (i.e. you sent a request to all players)
they will all be sent to the same callback.

```lua
function remove_sync_object(h: handle) -> nil
```
Removes a synchronized object without showing explosions in multiplayer.

```lua
function wait_for_all_clients(callback: function, ...: any) -> nil
```
Waits for all clients to acknowledge the signal before
executing the callback. (Barrier sync).
