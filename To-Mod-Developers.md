### To Mod developers
> There are four "map" functions are there to map different things to different things. For example, if you want to map ALL inserters, you should map to the TYPE "inserter". If you only want to map to "Fast Inserters", you should map to the PROTOTYPE "fast-inserter". The code section below will match ANY "assembling-machine" (Chemical plants, Assembling Machine 1 2 3 etc) and map to ANY "inserter" (fast, long, stack etc)

> > remote.call("aps", "map_type_to_type", "assembling-machine", "inserter", LOGIC_FUNCTION_GOES_HERE)

> You can register your paste settings at any given point, but, for convinience, an event is fired at the first tick of each game so that you can do some logic there. I've done this since "game" is not available "on_load". I strongly suggest to do your mapping when this event is fired. You can subscribe to it as so:

> > script.on_event(remote.call("aps", "get_register_event"), EVENT_LISTENER_FUNCTION_GOES_HERE )


> Each of the four mapping functions receives arguments to proccess the logic of copy-paste.

> > map_prototype_to_prototype - maps a PROTOTYPE name to a PROTOTYPE name
> > map_prototype_to_type - maps a PROTOTYPE name to a TYPE name
> > map_type_to_prototype - maps a TYPE name to a PROTOTYPE name
> > map_type_to_type - maps a TYPE name to a TYPE name

> > argument 1 - LuaEntity  - source that is copying from (not nil)
> > argument 2 - LuaEntity - destination to paste the settings on (not nil)
> > argument 3 - LuaPlayer - player who triggered the paste
> > argument 4 - float - item stack multiplier set in the options for that player

> > function (from, to, player, multiplier)

> > from - should not be modified
> > to - can be modified
> > player - here just for your convinience
> > multiplier - should be multiplied by the item.stack_size in question


> As an example, the code to subscrite to the event, register a mapping and then using it can be seen below.

> > local am_to_inserter = function (from, to, player, multiplier)
> >   ...
> >   copy paste logic goes here
> >   ...
> > end

> > local function aps_register()
> >   remote.call("aps", "map_type_to_type", "assembling-machine", "inserter", am_to_inserter)
> > end

> > script.on_event(remote.call("aps", "get_register_event"), aps_register )


> As a reminder, [u]if you do not wish to subscrite to my event[/u], know that you should add the mappings whenever a game is loaded OR created, as I do not (and probably can't) store your methods pointers in the global table.

> The code below is here just for reference:

> > remote.add_interface("aps", {
> >    get_register_event,
> >    map_prototype_to_prototype,
> >    map_prototype_to_type,
> >    map_type_to_prototype,
> >    map_type_to_type
> > })