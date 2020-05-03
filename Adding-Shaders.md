Adding shaders is fairly easy. Guide to be improved in the future. 
# Create Shader
Make a shader! Make sure to take note of the name you give it, eg `WaterfallShader/MyAwesomeShader`

# Export Shader as an Asset Bundle from Unity
Do this via the usual Unity way. Should probably provide a Unity Editor script to do this.

# Rename AssetBundle
You should rename the file generated. should be `myShaderBundleOfDoom-platform.waterfall`, where platform is one of `windows`, `linux`, `macos`. The platform allows control over what shader versions might be loaded on different platfroms

# Add Bundle to Waterfall
Put the bundle in `GameData\Waterfall\Shaders\`. It will be loaded up real nice like when you load KSP

# Use The Shader
Use the shader in an effect by specifying the name you gave it when authoring it in the config appropriately. 