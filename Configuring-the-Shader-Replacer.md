To configure the program you need to create a "D3DShaderReplacer.cfg" text file in the same directory as the executable of the game you're using it on.
The default contents of this file look like this:

```
#If True the Ctrl and Shift buttons will debug shaders, End button will reload all replaced shaders.
Debug = False

#If True, show message boxes asking for mode, debug, etc.
Prompt = False

#If True, show the console window.
CMD = False

#Modes are Extract, Replace and Nothing.
Mode = Replace

#Assembly or Bytecode. For Extract mode.
Format = Assembly

#If True, enable passing custom data to shaders. Might be necessary for some shaders.
ExtraData = True
```

This is fine if all you're doing is using shader mods and are not interested in debugging or making ones yourself.

* The "Debug" setting, if set to true, as the comment states will allow you to cycle through shaders with the Shift and Control keys. You can hold these keys to cycle through shaders quicker, and the selected shader will "pink flash" so you can easily see which one it is.
* The "Prompt" setting if set to true will prompt you to configure the program everytime you launch the game.
* "CMD" will open a console if enabled, this is useful if you're using the debug features so you can see what's going on and what shader you're currently debugging.
* Replace mode is the default, and will replace the shaders with modded ones from the "shader_replace" folder. Extract mode will extract the game's shaders as they're loaded into the "shader_extract" folder, so that you can modify them.
* Format defines the format in which the Extract mode will extract shaders in. Should probably be Assembly if you're planning on editing these.
* ExtraData allows the usage of custom data such as textures in pixel shaders.