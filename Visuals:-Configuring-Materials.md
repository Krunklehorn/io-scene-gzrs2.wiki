Each world mesh can only have one material. You must separate (P) and join (Ctrl + J) geometry to swap it's material.

During development it may be convenient to join all meshes into one. This is fine, just make sure they're separated by material before exporting.

1. Add a second, smaller box to the scene.
2. Assign a new material and change it's preset to "Textured".
3. Open the shader node editor and find the image texture node connected to the 'A' socket of the "Lightmap Mix" group.
4. Open your image to this node and take note of it's name and path.
    * If your geometry appears black, navigate to the world tab and run "Toggle Lightmap Mix" or try re-applying the preset.
5. Unwrap your geometry as you please. The first channel is for textures.
6. Copy your images to the output directory of your map.
    * Use the override controls in the Material->Realspace panel to specify a sub-directory if desired.
7. Export and test.

[[<- Prev|Architecture:-Paying-Attention-To-Details]] [[Next ->|Visuals:-Configuring-Lights]]

![blender_FKWg5goKTH](https://github.com/user-attachments/assets/020ad2c3-1fe8-4472-85da-94f1250f5533)
![_20250517_184716 2025-05-17 18-47-16-157](https://github.com/user-attachments/assets/1ef45cf6-34e5-4cca-bb96-1aa773cea722)
