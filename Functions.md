# Functions

Here is a list of bot functions you can use.

## Player:Pathfind( CMD, Position, Walk )

This function will pathfind for you!


* CMD = User CMD, which is the second parameter you get from the GMBotsStart hook.
* Position = Vector to pathfind too.
* Walk = Walk when you're close to the Position.

### Example

```
if ply.Enemy then
    ply:Pathfind(cmd,ply.Enemy:GetPos(),true)
end
```