Adding new effect models is quite simple. 

# Create Model
Author your model in your 3D software of choice.

# Export to KSP
Export the model to KSP by going though Unity via PartTools, or by using the community developed exporter for Blender. Place it in GameData where it's easy to reference, I like `GameData/MyModName/FX`

# Use the Model
Use the model in an effect by specifying the `path` when authoring an `EFFECT`'s `MODEL` block appropriately. 