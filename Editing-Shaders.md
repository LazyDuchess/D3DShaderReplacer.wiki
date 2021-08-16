After opening the game in Extract mode, you can copy the extracted shaders that you wish to modify from the "shaders_extract" folder into the "shaders_replace" folder. It's recommended that you extract shaders in Assembly mode, as Bytecode can't be modified without decompilation.

Using the debug functionality of the program, you can take notes of the IDs of each shader and write them down in an "aliases.cfg" file inside of shader_replace.

Example of the format of the file:
```
SimBodyOutdoors2 = 1796
SimBodyOutdoors = 1792
```

This tells the program that the names SimBodyOutdoors2 and SimBodyOutdoors correspond to the shaders 1796 and 1792 respectively. So you can name the files for your custom shaders this way rather than having a mess of numbers in your shader_replace directory.