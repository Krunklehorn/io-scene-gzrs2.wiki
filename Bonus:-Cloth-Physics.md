Realspace supports cloth physics on any prop with vertex colors, up to 165 triangles.

Mappers can use this to create things like flags or curtains with extra controls to have them blow in the wind or lay flat across a surface.

1. Add a new plane mesh to the scene and subdivide it 8 times. (Ctrl + E -> Subdivide) A 9x9 grid of quads is 162 triangles.
2. Change it's type to "Prop" and subtype to "Flag".
3. In the "Filename" field, enter: \<name of your map\>_\<name of the object\>
    * For example: TestMap_Test_Flag
    * For flags, this naming convention is strict!
4. Scale, rotate, position, unwrap and texture your flag as you please.
5. Switch to Vertex Paint mode then open the color attribute selector and delete the default color attribute.
6. Add a new color attribute with the following properties...
    * Name: Color
    * Domain: Vertex
    * Data Type: Color
    * Color: Black
7. Color the top row of vertices red to pin them in place. Leave the rest black.
    * If you can't see any vertex color, change the viewport shading mode to "Solid"
8. Switch back to Object mode and make sure your flag mesh is the only object selected.
9. Open the .elu exporter, set the Filter Mode to "Selected" and enable the "Map Prop" switch.
10. Export as "\<name of your map\>_\<name of the object\>.elu" to the same directory as your map.
    * For example: TestMap_Test_Flag.elu
11. Export and test. At this point you should have a basic flag to play with.
    * Map export writes extra properties to "flag.xml" for controlling flag movement.
    * Wind direction and power behave as expected, but "Random" is the only wind type that works properly.
    * Flag objects don't collide with the world, but the limiter can define an axis-aligned field to help that.
    * Flags are more interesting when they brush against window shutters or drape onto the floor. Get creative!

*Pro Tip: Painting with the brush tools may end up smearing the colors causing vertices to change their behavior. Make use of the Vertex Selection Mask and Set Vertex Colors (Ctrl + X) tools for better control.*

*Pro Tip: A single .elu can contain multiple flag meshes, but only the one matching the naming convention will be configurable by flag.xml's extra properties. For best results, always make each flag a unique mesh with a unique name.*

[[<- Prev|Gameplay:-Configuring-Entities]]

![blender_xLw8ccfmhh](https://github.com/user-attachments/assets/3f81a871-0b64-4024-afe1-97d35ae08a49)
![blender_0Q5wufHuj3](https://github.com/user-attachments/assets/141e4f20-5ada-41a5-8b13-1b074d40446e)
![blender_HA4GL6y6u0](https://github.com/user-attachments/assets/af8923ae-5a51-4853-bcd1-15fbea531f37)
![blender_AvhncO4IK5](https://github.com/user-attachments/assets/a661afb0-907b-4a61-ad84-9a50861c05ee)
![_20250603_000245 2025-06-03 00-02-45-948](https://github.com/user-attachments/assets/c5f846f1-8fd3-40e2-a15f-44b2fddb704f)