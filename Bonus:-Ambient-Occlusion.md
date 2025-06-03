The "Ambient Occlusion" bake type gives quick, decent results and doesn't require fiddling with lights.

Although unrealistic, it's always a nice touch. Advanced users should consider baking it using the "Emit" pass for extra control.

1. Create two new images, same settings as your diffuse lightmap. One for AO and another for mixing.
2. Link the AO lightmap in the world tab.
3. When baking, set the bake type to "Ambient Occlusion" and crank up the samples to 1024. AO bakes are fast.
4. When compositing, add the AO to it's own image node and combine them with a "Mix" node set to "Soft Light".
5. Plug the diffuse lightmap into the top mix socket and the AO lightmap into the bottom one, then plug the mix output into the denoiser.
6. Save, overwrite and reload the viewer image into your mixing lightmap.
7. Link the mixing lightmap in the world tab.
8. Export and test.

*Pro Tip: Lightmap color is multiplicative, but lightmaps can do more than just shading. Try breaking up repetitious surfaces by adding dirt, rust, puddles or even graffiti. Mappers are encouraged to try their best and make GunZ look beautiful. Who knows, maybe the community will host a contest sometime.*

[[<- Prev|Lightmap Baking:-Denoise-and-Export]]

![blender_xwmNl0H7zw](https://github.com/user-attachments/assets/e9873be6-3aa3-47de-8d85-bf188d566aeb)
![_20250603_040133 2025-06-03 04-01-33-188](https://github.com/user-attachments/assets/fd02fb65-f108-4658-a9eb-4b64477a3e98)
![_20250228_232846 2025-02-28 23-28-46-000](https://github.com/user-attachments/assets/3902524b-29b5-47d2-ba57-3d71a4b7c29f)
