# module.[start](api_module_start) method

`function start();`

## Parent
[BArK.core.game](api_core_game)  
[BArK.core.parser](api_core_parser)  
[BArK.core.renderer](api_core_renderer)  
[BArK.core.ui](api_core_ui)  
[BArK.core.writer](api_core_writer)  
All optional modules

##

This method is called to start a module during startup, after all core modules have been initialised
A module developer should *not* call this method.  

All modules should implement a start method. The start method should attach any toolbox [hooks](api_core_ui_hooks) which are required