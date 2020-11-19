# Create an executable application
First step install ocra gem.  

## To create an exe of editor with robert.ico
- open a command line on root of project
- `ocra editor.rb --icon robert.ico --windows`
- the argument `--windows` force to show only the window of application

## Resolve Errors
if you have an error with `mini_portal2` gem,  
you have to remove yours gems, because mini_portal2 has many versions.
mini_portal2 is linked some gem. you have to uninstall your gems with the command:  
`gem uninstall --all`  
After uninstall, reinstall `gosu`, `ocra`, `fxruby` and retry the intallation.

if you have un error with `libssp-0.dll`, add the next flag on your command:  
`--dll ruby_builtin_dlls/libssp-0.dll`