# Getting started

It's a child's play!

If the whole purpose of the resource is to add stuff to the menu, append this to your `__resource.lua`:
```
dependency 'menu'
```
or simply attach 'menu' to your `dependencies` list.

Otherwise, try calling any of the methods that contain a callback. If the menu resource is installed, the callback will be called.

That's it! You can now start adding stuff to the menu.

You should create your menu items in the `menu:setup` event. Here's an example (on the client-side):
```lua
AddEventHandler("menu:setup", function()
    TriggerEvent("menu:registerModuleMenu", "Hello", function(id)
        TriggerEvent("menu:addModuleSubMenu", id, "World", function(id)
		TriggerEvent("menu:addModuleItem", id, "Goodbye :(", nil, false, false)
	end, false)
    end, false)
end
```