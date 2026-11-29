<div align="center">

# Manifold Garden VR

**Step inside Manifold Garden in PC VR.**<br>
Look around with your headset, walk with the stick, grab God Cubes with your hand, and shift gravity with a squeeze of
the grip.

[![Latest release](https://img.shields.io/github/v/release/Tualin14/ManifoldGardenVR?style=for-the-badge&label=download&color=8a5a2b)](https://github.com/Tualin14/ManifoldGardenVR/releases/latest)
[![License](https://img.shields.io/badge/license-AGPL--3.0-5b6b7a?style=for-the-badge)](LICENSE)

**English** · [简体中文](README.zh-CN.md)

</div>

---

An unofficial, fan-made VR mod. **You need your own copy of Manifold Garden on Steam.**

- 🥽 **Full VR view:** head tracking and stereo rendering, with recentering at any time.
- 🎮 **Motion controllers:** move, run, snap or smooth turn, and shift gravity.
- ✋ **Hand interaction:** point with the right-hand ray to pick up, drop, rotate, and use objects.
- 📋 **VR menus:** point and click, with turning and vibration settings plus a built-in controls diagram.
- 📳 **Haptics:** vibration when you pick up and rotate objects, with adjustable strength.

> [!WARNING]
> **Comfort first.** Gravity shifts, continuous movement, smooth turning, and some of the game's spatial effects and
> sequences can cause motion sickness, nausea, or eye strain. Start with short sessions and use snap turning (the
> default). **If you feel unwell, stop right away, take off the headset, and rest.**
>
> Please also follow your headset maker's safety guidance, such as the
> [Meta Quest health and safety warnings](https://www.meta.com/legal/quest/health-and-safety-warnings/).

## 📦 What you need

| | |
|---|---|
| **Game** | Manifold Garden, Steam edition, on Windows (64-bit) |
| **Headset** | A PC VR setup. Tested on **Quest 3 + Virtual Desktop (VDXR)**; other headsets and runtimes may work but have not been tested |
| **Controllers** | Quest Touch–style controllers (the controls below use Quest button names) |
| **First launch** | An internet connection, so the mod loader can finish its one-time setup |

## 🚀 Install in 4 steps

1. **Download** `MGVR-x.x.x-Windows-x64.zip` from the [latest release](https://github.com/Tualin14/ManifoldGardenVR/releases/latest).
   > The **Source code** archives on that page are for developers and won't work as an install.
2. **Open the game folder.** Quit the game and back up your saves. In Steam, right-click
   **Manifold Garden → Manage → Browse local files**. This opens the folder containing `ManifoldGarden.exe`.
3. **Copy everything** from the ZIP into that folder. When Windows asks, choose to merge folders and replace files.
4. **Add the launch option.** In Steam, right-click **Manifold Garden → Properties → Launch Options** and enter:

   ```text
   --vr
   ```

That's it. Connect your headset, enter PC VR mode (for example, start Virtual Desktop), and launch the game from Steam.

> [!NOTE]
> **The first launch takes a while.** The bundled mod loader (MelonLoader) downloads and generates the files it needs
> just once. Wait for it to finish. If Windows asks for .NET, install the
> [.NET 6 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/6.0).

## 🎮 Playing

- **Getting into VR:** VR starts automatically at the main menu. Put on your headset, face forward, and hold still for
  a moment while it lines up your view.
- **View off-center or at the wrong height?** Hold **Y** for about 1 second to recenter. Leave both sticks centered
  and let go of the other buttons first.
- **Playing on a monitor again:** remove `--vr` from the launch options and restart the game.

### Controls

<p align="center">
  <img src=".github/readme/controls.en.png" alt="Quest controller layout for Manifold Garden VR" width="820">
</p>

| Button | What it does |
|---|---|
| **Left stick** | Move |
| **Left grip** (side button) | Run |
| **Right stick** left / right | Turn |
| **Right trigger** (index finger) | Pick up, drop, or interact with what the right-hand ray points at |
| **Right grip** (side button) | Shift gravity |
| **A / B** | Rotate the held object clockwise / counterclockwise |
| **X** | Open the menu / return to the game |
| **Y** (hold ~1 s) | Recenter your view and the menu |

Your head controls where you look. The left trigger and stick clicks do nothing, and the controller's system and menu
buttons belong to your headset or streaming app.

**Menus:** point the right-hand ray at a button, then press and release the right trigger to click. Hold the trigger
to drag a slider. Click **Back** to go back a page.

**"Hold to continue" sequences:** after you place a God Cube, some sequences ask you to hold a button. **Hold the
right trigger.** A progress bar and countdown show how long is left; letting go stops the progress.

### VR settings

Open **Settings → VR Settings** in the game. Changes apply and save immediately.

| Setting | Options | Default |
|---|---|---|
| Turning | Snap / Smooth | Snap |
| Snap angle | 15° – 90° | 45° |
| Smooth turn speed | 30 – 240 °/s | 90 °/s |
| Vibration | On / Off | On |
| Vibration strength | 25% – 100% | 100% |

Vibration also needs the game's own vibration setting turned on. The controls diagram appears below the settings.
The mod's menus are in Simplified Chinese when the game is set to Simplified Chinese, and English for every other
language.

### Test Levels

Open the pause menu with **X** and choose **Test Levels** to jump to any level. Press **X** or click **Back** to return.

> [!CAUTION]
> Jumping between levels can leave the game in an unexpected state or affect your progress, especially around the
> endings. Back up your saves first, or use a separate save.

## ❓ Troubleshooting & FAQ

<details>
<summary><b>The first launch looks stuck</b></summary>

<br>MelonLoader is setting itself up, which needs the internet and can take several minutes. Let it finish. Later
launches are much faster.
</details>

<details>
<summary><b>The game opens on my monitor, not in the headset</b></summary>

<br>Make sure the launch options contain exactly `--vr`, and that your headset is connected and in PC VR mode
**before** you launch the game.
</details>

<details>
<summary><b>The view is tilted, off to the side, or at the wrong height</b></summary>

<br>Center both sticks, release the other buttons, then hold **Y** for about 1 second.
</details>

<details>
<summary><b>No vibration</b></summary>

<br>Check that vibration is on in both the game's own settings and **Settings → VR Settings**.
</details>

<details>
<summary><b>How do I update to a new version?</b></summary>

<br>Quit the game, then copy the new ZIP over the old files the same way you installed it. Your settings in
`UserData/` and your saves are kept.
</details>

<details>
<summary><b>How do I reset the VR settings?</b></summary>

<br>With the game closed, delete `UserData/MGVR.json` in the game folder. The defaults come back on the next launch.
</details>

<details>
<summary><b>How do I uninstall?</b></summary>

<br>To play normally, just remove `--vr`. To remove the mod completely, quit the game and delete these from the game
folder:

- `version.dll`, `MGVR.Native.dll`, `openvr_api.dll`
- the `MelonLoader`, `MGVR-Info`, `Mods`, `UserLibs`, and `UserData` folders (if you use other MelonLoader mods, delete
  only `Mods/MGVR.dll`, `UserLibs/Valve.OpenVR.dll`, and `UserData/MGVR.json` and keep MelonLoader)
- `ManifoldGarden_Data/Plugins/x86_64/UnityOpenXR.dll`, `ManifoldGarden_Data/Plugins/x86_64/openxr_loader.dll`, and
  `ManifoldGarden_Data/UnitySubsystems/UnityOpenXR/`

Then, in Steam, run **Properties → Installed Files → Verify integrity of game files**.
</details>

## 🐞 Known issues & reporting bugs

- **Test Levels** can cause unexpected game behavior or progress issues, especially around endings and other special
  sequences.
- Only Quest 3 + Virtual Desktop (VDXR) on Windows has been tested so far.

Found a problem? [Open an issue](https://github.com/Tualin14/ManifoldGardenVR/issues) and include:

- the mod version, your headset, and your VR runtime or streaming app
- the level you were in and the steps to reproduce the problem
- the log file `MelonLoader/Latest.log` from the game folder, if you can

## 🛠️ For developers: building from source

<details>
<summary>Show build instructions</summary>

<br>**Requirements:** Windows x64, the .NET SDK (with `net6.0` support), Visual Studio C++ Build Tools (v145 toolset
and a Windows SDK), and the Steam edition of the game with MelonLoader 0.7.3 installed and launched once, so that it
generates `MelonLoader/Il2CppAssemblies/`.

1. Copy `Build.Local.props.example` to `Build.Local.props` and set `GameRoot` to the folder containing
   `ManifoldGarden.exe`, keeping the trailing backslash. Alternatively, set the `MGVR_GAME_DIR` environment variable.
2. From the repository root, run `.\Scripts\Build.ps1`. It builds the mod but does not deploy anything to the game.

Build outputs are written to `Artifacts/Build/`:

| Built file | Game folder location |
|---|---|
| `MGVR/Release/net6.0/MGVR.dll` | `Mods/` |
| `Valve.OpenVR/Release/net6.0/Valve.OpenVR.dll` | `UserLibs/` |
| `Native/Release/MGVR.Native.dll` | Game root |

`ThirdParty/OpenVR/openvr_api.dll` also goes in the game root. The Unity OpenXR runtime files in `ManifoldGarden_Data/`
are not part of the source tree, so install the release ZIP once, then replace the files above with your builds.

Normal builds use the prebuilt Chinese menu font in `Mod/Assets/`. Only after changing the Chinese text in
`Mod/Assets/MenuText.json`, rebuild it with `python Scripts/build-menu-font.py <font file>`. The pinned source font is
listed in `Mod/Assets/MenuFont.source.json`, and the dependencies are in `Scripts/requirements-menu-font.txt`.
</details>

## 📄 License

Manifold Garden VR is licensed under [AGPL-3.0](LICENSE). It bundles [MelonLoader](https://github.com/LavaGang/MelonLoader),
the [OpenVR SDK](https://github.com/ValveSoftware/openvr), Unity OpenXR, and a subset of Noto Sans CJK SC, each under
its own license. Full notices are in [`ThirdParty/`](ThirdParty/README.md) and in the release package's `MGVR-Info/`
folder.

This is a fan project. It is not affiliated with or endorsed by William Chyr Studio, the makers of Manifold Garden.
