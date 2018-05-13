# Getting started

It's a child's play!

If the whole purpose of the resource is to add stuff to the menu, append this to your `__resource.lua`:
```
dependency 'menu'
```
or simply attach 'menu' to your `dependencies` list.

Otherwise, try calling any of the methods that contain a callback. If the menu resource is installed, the callback will be called.

That's it! You can now start adding stuff to the menu.

Here's an example on how to do it server-sided:
```lua
TriggerClientEvent("menu:registerModuleMenu", -1, "Hello", function(id)

	TriggerClientEvent("menu:addModuleSubMenu", -1, id, "World", function(id2)

		TriggerClientEvent("menu:addModuleItem", -1, id2, "Goodbye :(", nil, nil, nil)

	end, nil)

end, nil)
```

Note that you have to do this on the spot. Run this either once a player connects or at some other appropriate time.