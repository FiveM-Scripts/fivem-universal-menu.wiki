# API

## Notes

* All callbacks are optional. Pass nil to disable a callback.

## API Reference

## menu:registerModuleMenu
Adds a new menu to the root

### Accepts:
* name - Name of the menu
* cbdone - Callback once the menu was created
* cbclicked - Callback once the menu was opened

### Callbacks:
### cbdone
* id - Unique ID of the created menu **or** nil if any of the passed args are nil (except callbacks)
### cbclicked
* id - Unique ID of the created menu

## menu:addModuleSubMenu
Adds a new sub-menu to a existing menu

### Accepts:
* parent - Menu to add the sub-menu to
* name - Name of the sub-menu
* cbdone - Callback once the sub-menu was created
* cbclicked - Callback once the sub-menu was opened

### Callbacks:
### cbdone
* id - Unique ID of the created menu **or** nil if any of the passed args are nil (except callbacks) **or** parent is invalid
### cbclicked
* id - Unique ID of the created menu

## menu:addModuleItem
Adds a new item to a existing menu

### Accepts:
* menu- Menu to add the item to
* name - Name of the item
* onoff - (Optional) Append ON/OFF switch to the item, either true or false for start state, nil to disable
* cbdone - Callback once the item was created
* cbclicked - Callback once the item was selected

### Callbacks:
### cbdone
* id - Unique ID of the created menu **or** nil if any of the passed args are nil (except callbacks) **or** parent is invalid
### cbclicked
* id - Unique ID of the created menu
* datastate - Either "ON" or "OFF" if onoff ~= nil, otherwise nil

## menu:blockInput
Blocks all input to the trainer

### Accepts:
* state - Block input, either true or false
* cb - Callback once done