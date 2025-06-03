Realspace's collision system requires a closed surface with no overlaps, holes or concave polygons.

World geometry can contribute to the collision pass, but for outdoor scenes or any map with a window, we usually have an open landscape that is largely inaccessible to the player. Calculating collision for all of that stuff would be wasteful.

Instead of managing two versions of our map, one visual and one physical, we can separate what pieces are exposed to the outside and turn them into collision geometry.

1. Select the ceiling and separate it (P) to it's own mesh.
2. Set this new mesh's type to "Collision" and delete all its materials.
3. Back in the original mesh, select the edges of the opening and extrude them (E) higher, then seal (F) them, and separate (P) them to a new mesh.
4. Give the new mesh a new material with a different "Diffuse" color.
    * Gotcha: At this time, material colors don't affect Blender's viewport. This will be addressed in a future update.
5. Keep the new mesh's type as "World" but disable the "Collision" switch.
6. Export and test. You should be able to run up the wall, but not pass beyond an invisible ceiling.

*Pro Tip: Re-import the resulting .col file and look at the mesh labeled "_Solid". See how it cuts off beyond the fake ceiling? All that space up there can be filled with whatever you want. The same can be done for windows, walkways and other openings. If you separate external geometry but keep openings sealed by collision, you can surround your maps with trees, buildings, mountains etc. without a collision performance penalty. This is the basic technique used by MAIET for skyboxes and other distant objects in all outdoor maps.*

[[<- Prev|Architecture:-Thinking-Inside-The-Box]] [[Next ->|Architecture:-Paying-Attention-To-Details]]

![blender_SM5qQcQJek](https://github.com/user-attachments/assets/073a9ced-069c-4f91-9594-a6b93bde5330)
![_20250517_183439 2025-05-17 18-34-39-601](https://github.com/user-attachments/assets/e48613c1-0827-4d6f-b352-ae9a77487ad4)
