Realspace uses the nearest dynamic light source to light player models at runtime. Realspace's light system is empirical, while Blender's is physically based.

To get around this, the plugin has a translation layer for approximating light data and keeping the result synchronized between both engines.

1. Add a light to the scene and set it's type to "Dynamic". Only point lights are supported at runtime.
2. Switch your viewport shading mode to "Display Render Preview".
    * If your geometry appears black, navigate to the world tab and run "Toggle Lightmap Mix" or try re-applying your presets.
3. Use the fly controls (Shift + ~) to move the view inside your map's boundary.
4. Set the light's color as you please.
5. Instead of modifying the light's power directly, tweak the Realspace panel settings and use the "Recalculate Lights & Fog" button.
    * The values listed under "Render" are global. They affect all lights in the scene.
6. Keep the light's "Intensity" field at 1 and configure the "Attenuation End" field (measured in meters) until the light is bright enough.
7. Export and test. Notice that the world itself has no shading, only the player character is lit. We will handle this later.

[[<- Prev|Visuals:-Configuring-Materials]] [[Next ->|Gameplay:-Configuring-Entities]]