# Mission Module

Simple state machine for
singleplayer missions

Required Event Handlers:
- Start()
- Update(dt)
- CreateObject(h)

## Functions

```lua
function get_current_mission() -> mission | nil
```
Gets the current mission instance if it exists.

```lua
function make_mission() -> mission
```
Creates or gets the mission instance.

## mission class

This class is the base for coop_mission and contains the basic state machine methods. The setup methods like state and event listener definitions should be used loose in the script, that is pre-Start(), since most things get initialized in Start() under the hood, so they need to be defined beforehand.

Inheritance Tree: mission : object

### Member Functions

```lua
function mission:define_state(id: any, update?: fun(state, dt), enter_callback?: fun(state), exit_callback?: fun(state, dt) -> self
```
Defines a new mission state. The update function is called in update and will receive the current state as its first parameter and delta time as its second. The enter_callback function is called once when the state is entered. The exit_callback function is called once when the state is exited.
These can also be left blank or passed nil if don't wish to use them.

```lua
function mission:change_state(new_state: any) -> nil
```
Changes the state of the mission.

```lua
function mission:set_initial_state(state_id: any) -> nil
```
Sets the initial state of the mission that will be applied automatically in Start().

```lua
function mission:define_event_listener(state: any, what: string, func: fun(...: any)) -> nil
```
Defines a per-state event listener for any stock event handler. CreateObject(h) for example. The `state` parameter is the id of the state you wish to attach the listener to. `what` is the exact string name of the stock event handler. `fun` is the function you wish to execute on trigger the event, it's signature should match the event handler exactly, so `function(h) end` for a CreateObject(h) listener, or `function(id, name, team) end` for a CreatePlayer(id, name, team) listener.

```lua
function mission:define_global_listener(what: string, func: fun(...: any)) -> nil
```
Defines a global event listener. Use this SPARINGLY because it can quickly devolve
to voodoo code. If you find yourself storing condition variables to activate/deactivate
global listeners that's a sign to refactor the mission script.

```lua
function mission:build_single_object(...: any) -> handle
```
Forwards the arguments to BuildObject() and constructs a single object.

```lua
function mission:build_multiple_objects(odfname: string, teamnum: integer, count: integer, position: vector) -> table <integer, handle>
```
Forwards the arguments to BuildObject() and constructs multiple objects around the given position.

```lua
function mission:succeed(filename: string) -> nil
```
Immediate mission success, does not return.

```lua
function mission:fail(filename: string) -> nil
```
Immediate mission failure, does not return.

