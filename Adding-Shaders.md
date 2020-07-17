Adding shaders is fairly easy and modular. 
# Create Shader
Make a shader! Make sure to take note of the name you give it, eg `Waterfall/MyAwesomeShader`

# Export Shader as an Asset Bundle from Unity
Do this via the usual Unity way - tag it as an asset in a new bundle, and build the bundle. I won't get into this as the method is nothing special.

# Rename AssetBundle
You should rename the file generated. The target name should be `myShaderBundleOfDoom-platform.waterfall`, where `platform` is one of `windows`, `linux`, `macos`. The platform allows control over what shader versions might be loaded on different platforms, if you need to compile different versions.

# Add Bundle to Waterfall
Put the bundle in `GameData\Waterfall\Shaders\`. It will be loaded up when KSP starts. 

# Use The Shader
Use the shader in an effect by specifying the name you gave it when authoring the `MATERIAL` block of a `MODEL` node appropriately. 