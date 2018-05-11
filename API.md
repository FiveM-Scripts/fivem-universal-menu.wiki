## menu:registerModuleMenu
Adds a new menu to the root

### Accepts:
* name - Name of the menu
* cbdone - Callback once the menu was created
* cbclicked - Callback once the menu was opened

### Callbacks:
### cbdone
* id - Unique ID of the created menu or **nil** if any of the passed args are nil
### cbclicked
* id - Unique ID of the created menu

## menu:addModuleSubMenu
Adds a new sub-menu to a existing menu

### Accepts:
* parent - Menu to add the sub-menu to
* name - Name of the menu
* cbdone - Callback once the menu was created
* cbclicked - Callback once the menu was opened

### Callbacks:
### cbdone
* id - Unique ID of the created menu or **nil** if any of the passed args are nil
### cbclicked
* id - Unique ID of the created menu