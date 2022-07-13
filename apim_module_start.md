# module.[start](apim_module_start) method

`function start()`

## Parent
[BArK.core.game](apio_core_game)  
[BArK.core.parser](apio_core_parser)  
[BArK.core.renderer](apio_core_renderer)  
[BArK.core.ui](apio_core_ui)  
[BArK.core.writer](apio_core_writer)  
All optional modules

##

This method is called to start a module during startup, after all core modules have been initialised
A module developer should *not* call this method.  

All modules should implement a start method. The start method should attach any toolbox [hooks](apio_core_ui_hooks) which are required