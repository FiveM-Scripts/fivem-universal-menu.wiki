# Getting started

It's a child's play!

In your __resource.lua, either append
`dependency 'menu'`
or simply attach 'menu' to your `dependencies` list.

That's it! You can now start adding stuff to the menu.

Here's an example on how to do it server-sided:
```lua
TriggerClientEvent("menu:registerModuleMenu", -1, "Hello", function(id)

	TriggerClientEvent("menu:addModuleSubMenu", -1, id, "World", function(id2)

		TriggerClientEvent("menu:addModuleItem", -1, id2, "Goodbye :(", nil, function(id3) end, function(id3, onoff) end)

	end, function(id2) end)

end, function(id) end)
```

Note that you have to do this on the spot. Run this either once a player connects or at some other appropriate time.