# Getting started

Create your menu items in the `menu:setup` event. Here's an example (on the client-side):
```lua
AddEventHandler("menu:setup", function()
    TriggerEvent("menu:registerModuleMenu", "Hello", function(id)
        TriggerEvent("menu:addModuleSubMenu", id, "World", function(id)
		TriggerEvent("menu:addModuleItem", id, "Goodbye :(", nil, false, false)
	end, false)
    end, false)
end)
```

That's it!