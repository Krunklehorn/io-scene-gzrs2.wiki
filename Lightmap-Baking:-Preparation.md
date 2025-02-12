Lights in Realspace don't affect world geometry. We have to bake a lightmap to give depth to the world.

1. Add a second UV channel to all your world meshes and unwrap them as you please.
    * Blender's default "Lightmap Pack" works fine but it disconnects all faces and is very wasteful.
    * Manually adding seams, unwrapping and packing a lightmap is guaranteed to add hair to your chest. This is an artform, treat it like one.
    * Beware 3rd party lightmap plugins that mess with the shader node configuration.
2. Organize your project data into collections: one for meshes, one for empties, one for lights and one more labeled "Bake".
3. Duplicate ALL of your meshes, join them (Ctrl + J) into one, put the result in your "Bake" collection and set it's type to "None".
4. Toggle the "Disable In Renders" switch OFF on your source mesh collection.
5. Navigate to the Output->Output panel and set the following fields...
    * File Format: PNG
    * Color: RGB
    * Color Depth: 16
    * Color Management->Follow Scene
6. Navigate to the Render->Sampling->Render panel and set the following fields...
    * Noise Threshold: Disabled
    * Render Samples: 16
7. Navigate to the Render->Color Management panel and set the "View Transform" field to "Standard".
8. Navigate to the Render->Bake panel and set the following fields...
    * Bake Type: Diffuse
    * Direct: Enabled
    * Indirect: Enabled
    * Color: Disabled
    * Selected to Active: Disabled
    * Target: Image Textures
    * Clear Image: Enabled
    * Margin Type: Adjacent Faces
    * Margin Size: 128 or higher

[[<- Prev|Mapping:-Configuring-Entities]] [[Next ->|Lightmap Baking:-Diffuse]]