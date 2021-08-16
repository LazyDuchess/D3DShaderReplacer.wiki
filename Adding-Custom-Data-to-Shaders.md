If you need to load an external texture or variable into your custom shader, you can create a ".data" file in shader_replace with the alias/ID of your custom shader as the filename.

Syntax is as follows:

Custom constant:

`c15 = time` - Sets constant 15 to (System Time, 0, 0, 0)

`c15.z = time` - Sets constant 15 to (0, 0, System Time, 0)

`c13 = 20.0, 15.0, 0.0` - Sets constant 13 to (20, 15, 0, 0)

Custom textures:

`s13 = shader_textures\skin_ramp.png` - Loads the texture "shader_textures\skin_ramp.png" relative to the game directory as Sampler 13 into the shader.