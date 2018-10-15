# These are functions you can use, but shouldn't.

These functions won't have examples.

## player.CreateGMBot( Name )

This function creates a GMBot.

* Name = What name to give the bot?

## Player:BotJump( CMD,ForceJump )

This function makes the bot jump, with a cooldown.

* CMD = CUserCMD, you get this from GMBotsStart
* ForceJump = Removes the cooldown.

This is used by Player:BotCheckJump and Player:Pathfind, you shouldn't have to use this ever.

## Player:Error( msg )

This function just runs Debug, but with a preset color.

## Player:PathfindWithNodes(CMD,Position,Slow)

This function won't work. Do not use.

## Player:PathfindAvoid(CMD)

This is used by Player:Pathfind

* CMD = CUserCMD, you get this from GMBotsStart

## Player:AvoidDirection()

This doesn't do anything.

## Player:RealVisible(target)

This just runs Player:Visible(target), which is a function normally in Garry's Mod.

## Player:PathFind(CMD,Position,Slow)

You may not have noticed, but this one has a capital F, unlike the other one.
You can run this, as there shouldn't be any problems doing so, but this may be removed in the future.

## Entity:IsDoor()

This checks if the entity is a door.
This function is also in DarkRP.

## Entity:IsPhysicsProp()

This checks if the entity is a Physics Prop.

## Entity:IsDoorOpen()

This checks if a door is open.

## Entity:IsDoorOpened()

This just runs Entity:IsDoorOpen()

## Entity:IsProp()

This just runs Entity:IsPhysicsProp()