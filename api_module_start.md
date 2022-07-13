# module.[start](api_module_start) method

`function start();`

## Parent
[BArK.core.game](BArK.core.game)  
[BArK.core.parser](BArK.core.parser)  
[BArK.core.renderer](BArK.core.renderer)  
[BArK.core.ui](BArK.core.ui)  
[BArK.core.writer](BArK.core.writer)  

This method is called to start a module during startup, after all core modules have been initialised
A module developer should *not* call this method.  

All modules should implement a start method. The start method should attach any toolbox [hooks](api_core_ui_hooks) which are required