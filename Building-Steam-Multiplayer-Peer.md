
# Resources

The following can be used to track how the project is built in Github. This information can be helpful to identify which Steamworks version and libraries were used, build commands, or to track down changes in the build process, etc:
- https://github.com/expressobits/steam-multiplayer-peer/blob/main/.github/workflows/builds.yml
- https://github.com/expressobits/steam-multiplayer-peer/actions

Understanding the `gdextension` file:
- https://docs.godotengine.org/en/stable/tutorials/scripting/gdextension/gdextension_file.html

# Prerequisites 

Open up the associated "Compiling for XYZ" Godot docs page where XYZ represents which operating system you work on. Most of what you need is listed there
- macOS: https://docs.godotengine.org/en/stable/contributing/development/compiling/compiling_for_macos.html
- Windows: https://docs.godotengine.org/en/stable/contributing/development/compiling/compiling_for_windows.html
- Linux: https://docs.godotengine.org/en/stable/contributing/development/compiling/compiling_for_linuxbsd.html

---

**MacOS Summary:**

- Python 3.8+
    - This should come standard on your mac
- SCons 4.0+
    - Use Homebrew (or however you install apps) to install this:
    - `brew install scons`
- Xcode (macOS)
    - You can download this from the App Store. This wasn't used directly, but it may come with some "developer tools" that the build process requires.  
- Vulkan
    - The "Compiling" instructions above want you to use a script to install this, however, it was not pulled down as part of the `godot-cpp` submodule. To access this script, download `godotengine` either through a clone or with these instructions:
        - https://docs.godotengine.org/en/stable/contributing/development/compiling/getting_source.html#downloading-the-godot-source-code
    - Once you have it downloaded/cloned, from the top level of the `godotengine` folder, run the following script:
        - `misc/scripts/install_vulkan_sdk_macos.sh` 

**Windows Summary:**
- TODO

**Linux Summary:**
- TODO

**Shared prereqs:** 
- Steamworks SDK
    - Download the SDK, can stick with the latest or the one used in the Github build. This will be used below.
    - https://partner.steamgames.com/downloads/list
- Clone `steam-multiplayer-peer`
    - Make sure the submodule `godot-cpp` was pulled down as part of the clone. If this folder is empty, you need to figure out how to pull down the linked submodule, or it will not build correctly.

# Build Instructions

- Copy `steamworks/public` and `steamworks/redistributable_bin` to `<extension_top_level>/steam-multiplayer-peer/sdk`
    - Just copy/paste those two folders into the `sdk` folder. They are used during compilation.
    - Yes, there's a nested `steam-multiplayer-peer` folder inside this extension, that's where the `sdk` folder is.
- Build the extension. In a terminal window, go to the top level of the project and run:
    - `scons target=template_debug platform=macos arch=universal precision=single`
     
- Build Notes:
    - The built artifact will be placed in the `bin` directory under its respective operating system.
    - There are various targets/platforms/arch that can be set based on what you're trying to build for. 
    - For local testing on a mac, the above command works fine.
    - On macOS, this will generate a "library" artifact like this:
        - `libsteam-multiplayer-peer.macos.template_debug.universal.dylib`
    - Windows and Linux will have their respective artifacts: `.dll` and `.so`

The build process generates the extension's "library". This is what you download from the AssetLib directory when you install the plugin through the Godot Editor. Here we build it ourselves.

# Usage

Make sure you have the extension already installed in your project, you can do this from the AssetLib directory. Once you have built the extension's "library" above, to test your changes in a Godot project, copy the build artifact over to the plugin's respective OS folder. Consider creating a back up of the library you are testing, to make it easier when you want to revert back.

Put the artifact here: `<TOP_LEVEL_PROJECT>/addons/steam-multiplayer-peer/<respective_os_folder>`

These changes seem to take effect immediately the next time you run the project.









