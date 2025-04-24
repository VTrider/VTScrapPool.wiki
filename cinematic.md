# Cinematic Module

```lua
function try_ready() -> boolean
```
Sets the camera to the ready state if it's not already ready,
also hides the scoreboard in multiplayer.

```lua
function try_finish() -> boolean
```
Sets the camera to a finished state if it's not already,
also shows the scoreboard in multiplayer.