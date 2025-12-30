## Notes on how to get started
* To get started using the new shader system to create new materials, copy the master copy in the tools folder and put it into your own level files. This way any changes you may make to the shader logic for your own reasons do not affect other copies others are using.
* To create a new material using the new material, rather than right- clicking an open spot in the project window, you instead right click the new shaders and click create > material. Afterwards it is just like filling in the default materials with the right maps.
## How to use the shader
* The shader, for the most part, has a map area for almost all of the possible maps you may get when you download a map pack. The only difference between the two new shaders is this:
   * The "Roughness Shader" handles any textures you're trying to create that use a roughness map. The logic for how to inverse and use a Roughness map inside of the Smoothness URP is handled in the shader. There is no need for anyone to take a Roughness map and try to inverse settings in apps like Photoshop or GIMP
   * Just like with the Roughness shader, the "Smoothness Shader" handles any map packs that use a Smoothness map, as the name implies
### Base Color and tinting
* By default, this is set to white. White is like the "off" setting due to the math logic that unity uses to determine this. Otherwise if you have a base/albedo color map and you want to tint it, then put your map in and then pick a color to tint it with.
* You also do not have to use a map, leaving it empty, and instead just make your own color by using the color picker tool in the shader
### Metallic Map
* If you are using a metallic map, then check the checkbox for "Use Metallic Map". This way the slider for metallic intensity will allow you to change the "shininess" of the metal parts on your texture. 
   * If you do not want to use a metallic map but still want to either make your object matte or shiny, then make sure the "Use Metallic Map" is unchecked and the slider will now allow you to make your desired adjustments
### Emission
* This is something the default Unity shaders do not come with. To use it, pick a color of your glow which be default is set to black, and then use the "Emission Power" slider to change it's glow.
   * If you would like to turn off the glow/emission, put the color back to black and turn down the slider. Just like with the base color, the math logic in Unity determines that black is the off position.
* Something that has already been noted is the dulled intensity. It gets bright, but not super bright. This will be worked on in the future, or sooner if someone needs it before then
### Displacement Map
* The Displacement map feature, for now, is not hooked up and while it may have a spot for you to put in the map, it does not do anything. This should be dealt with in the future
### Tiling and Offset
* This works the same as it does on the default shader/material system