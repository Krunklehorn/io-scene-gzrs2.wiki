1. Create a new image with no alpha channel. Give it square, power-of-two dimensions. 1024x1024 is fine.
2. Navigate to World->Realspace and assign the new image to the "Lightmap" field.
3. Navigate to the world tab then run both "Recalculate Lights & Fog" and "Prepare for Bake".
    * If you make changes to the scene, always come back to recalculate and prepare before you start baking again.
4. Navigate to Render->Bake and make sure your bake mesh is selected. Hit that Bake button and wait.
    * On a good GPU, a 1024x1024 bake at 16 samples should finish within a few seconds.
    * If this simple bake is super slow, search the internet about enabling "GPU Compute" to verify your graphics card is being utilized.
5. Wait until the bake is finished, then navigate to the world tab and toggle "Lightmap Mix" to check the result.
    * If everything looks super bright, first try toggling "Lightmap Mod4" before tweaking any lights.
    * After making some changes, be sure to hit "Recalculate Lights & Fog" and "Prepare for Bake" before re-baking.
    * Keep sample count low for now, we denoise manually and you can always rebake later.
    * For a final bake, anything above 1024 samples is probably overkill.
6. Save your image to the same directory as your .blend project. **This is NOT your lightmap yet, only the image data.**

[[<- Prev|Lightmap Baking:-Preparation]] [[Next ->|Lightmap Baking:-Denoise and Export]]