# Coop Mission Module

Multiplayer safe wrapper for
missions. Automatically handles
synchronization.

Required Event Handlers:
- Start()
- Update(dt)
- CreateObject(h)

## Functions

```lua
function make_coop(team: team) -> coop_mission
```
Makes a coop mission instance with the given team.

## coop_mission class
This class extends the base mission class and adds special methods for multiplayer synchronization.

Inheritance tree: coop_mission : mission, object

### Member Variables
```lua
coop_mission.enemy_team: integer
```
Constant for the default enemy team.

### Member Functions

```lua
function coop_mission:change_state(new_state: any) -> nil
```
Synchronized, host authoritative state change. Returns nil due to being used over the net, we can't return self since it's an enormous table.
Overrides the mission class method.

```lua
function coop_mission:set_spawn_direction(player: integer, direction: vector) -> nil
```
Sets the direction that the player of the given team number will be facing when they spawn.

```lua
function coop_mission:set_life_count(count: integer) -> nil
```
Sets the life count for the current mission

```lua
function coop_mission:set_starting_recyclers(state: boolean) -> nil
```
Sets whether or not players will start with a recycler (on by default).

```lua
function coop_mission:build_single_object(...: any) -> handle
```
Forwards the arguments to BuildObject() and constructs a single synchronized object for the host only. Overrides the mission class method.

```lua
function coop_mission:build_multiple_objects(odfname: string, teamnum: integer, count: integer, position: vector) -> table <integer, handle>
```
Forwards the arguments to BuildObject() and constructs multiple synchronized objects around the given position. Overrides the mission class method.

```lua
function coop_mission:succeed(filename: string) -> nil
```
Synchronized immediate mission success, does not return.

```lua
function coop_mission:fail(filename: string) -> nil
```
Synchronized immediate mission failure, does not return.
