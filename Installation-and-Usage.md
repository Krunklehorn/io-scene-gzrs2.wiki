1. Download the latest release from [the GitHub page](https://github.com/Krunklehorn/io-scene-gzrs2):
    * Do not extract the files!
2. Open Blender and navigate to Edit -> Preferences -> Add-ons -> Install from Disk...
3. Select the .zip file and make sure the plugin is enabled in the list.
4. Unpack your .mrs or .mrf packages to a working directory.
    * Many of the vanilla maps and models share data between packages, I recommend unpacking them all.
    * You must unpack any contained packages in-place; make sure the hierarchy is maintained.
    * Don't mix; use a separate working directory for GunZ 1 and GunZ 2 content.
5. Back in Blender, specify necessary working directories in the plugin's preferences.
    * This greatly speeds up texture searching and helps standardize texture path operations.
    * When working with loose files (not recommended) try using 'Brute' or skip textures entirely with 'Skip'.
    * Valid data subdirectories for .mrs include: 'Interface', 'Maps', 'Model', 'Quest', 'Sfx', 'Shader', 'Sound' and 'System'.
    * Valid data subdirectories for .mrf include: 'Data' and 'EngineRes'.
6. Navigate to File -> Import and choose your format.
    * Warnings and errors are displayed in the [Info area](https://docs.blender.org/manual/en/latest/interface/window_system/areas.html).
    * Logging outputs to the [System console](https://docs.blender.org/manual/en/latest/advanced/command_line/launch/windows.html#:~:text=To%20display%20the,Toggle%20System%20Console), not the Python console.

***Don't update Blender's major version. This plugin will only support the v4.2 branch until further notice.***

![Beta Select](https://github.com/Krunklehorn/io-scene-gzrs2/blob/main/meta/steambetaselect_241122.jpg)

[[<- Prev|https://github.com/Krunklehorn/io-scene-gzrs2/wiki]] [[Next ->|Architecture:-Thinking-Inside-The-Box]]