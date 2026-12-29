# Death Stranding 2 VR · Player

**English** · [Português](README.pt-BR.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Releases](https://github.com/petonexus/ds2-vr-releases/releases) · [Install](#install-and-play) · [Controls](#controls) · [FPS](#fps-in-vr) · [Known issues](#known-issues) · [Remove or update](#remove-or-update)

A free, unofficial VR mod for *Death Stranding 2: On the Beach* on Steam for Windows. Walk in first person, handle cargo with tracked controllers and open the map in VR.

**R47 · Alpha 2** adds a [counter in the headset](#fps-in-vr) and a [full view of scene choices](#reading-a-choice). The new Player can [remove recognized earlier builds](#remove-or-update), including Alpha 1. The first hour on an earlier R47 build covered a delivery, combat, the map and a manual save. Headset testing for Alpha 2 and a full campaign run are still pending.

> [!IMPORTANT]
> **Back up your regular saves before you play.** Some scenes can crop choice text, even in Window mode. If you see only the D-pad, [try the full picture](#reading-a-choice). Wait until you can read the options before choosing.

## Get the Player

1. Open [Releases](https://github.com/petonexus/ds2-vr-releases/releases). Check the **Pre-release** notes for your game version. This guide covers Alpha 2. If you have Alpha 1, follow its `README.txt`. Only download a build when its Player ZIP is listed.
2. For Alpha 2, under **Assets**, choose **`DS2-VR-R47-c9efc51.zip`**, the Player ZIP containing `DS2 VR Player.exe`. The ZIP ending in `-Source.zip` contains matching mod source. GitHub’s automatic **Source code** downloads here contain only release documentation.
3. Download `SHA256SUMS.txt` under **Assets** and compare the full SHA-256 on the line for your Player ZIP. In PowerShell, replace `PLAYER.zip` with the exact name of the downloaded file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLAYER.zip'
```

The alpha executable and DLL are unsigned. If the hash differs or Windows blocks a file, stop and report the warning. Keep your system protections enabled.

## Tested setup

| Component | First headset session · R47 `aa9eb66` |
| --- | --- |
| Game | Steam for Windows, `1.10.89.0`, Direct3D 12 |
| PC | Windows 11 Pro, Core i5-13400F, 64 GB RAM |
| Graphics | GeForce RTX 4080 SUPER, 16 GB VRAM |
| Headset | Meta Quest 3, Virtual Desktop OpenXR (VDXR), 90 Hz |
| Controllers | Two tracked controllers using the Touch profile |
| Image | Native Framegen, mostly Balanced, up to 1792 × 2016 per eye |

This is a reference setup. **No minimum GPU or VRAM has been established.** We still need independent results for the RTX 5070, cards with less memory, Radeon hardware and other headset configurations. Radeon support is experimental. Intel graphics are unsupported in this alpha.

## Install and play

1. **Protect your progress.** Close the game. Check the Steam account and wait for sync. Copy the entire `Documents\DEATH STRANDING 2 - ON THE BEACH` folder to a safe location. The Player uses your normal saves. It also backs up local saves on install and before each launch through **Play now**. It cannot verify your Steam Cloud account or sync status.
2. **Extract outside the game folder.** Read `README.txt`. Use a fresh folder for each build. If you use a Radeon, first run the regular game without the mod to create its graphics settings. If another mod provides `version.dll`, stop before installing.
3. **Open `DS2 VR Player.exe`.** Check the folder containing `DS2.exe`. If **Previous version** appears, [remove that build](#remove-or-update) first. Click **Install** and wait for **Installed**. If a backup fails or saved progress is missing, stop and check your account and files. The Player runs without Python.
4. **Connect the headset.** Select its OpenXR runtime. Start with external frame generation off, including OFXR. On GeForce, try **Native Framegen**, **Balanced**, **80%** scale and **Window** for scenes. With less VRAM, start at **Light** (up to 1280 × 1440 per eye). On Radeon, use the AMD FSR settings shown in the Player.
5. **Match refresh rates.** Choose 90 Hz in the headset app and Player if available. At 90 Hz with 3× generation, the target is 30 real stereo pairs/s. Actual performance varies. Save your settings, click **Play now** once and wait for shaders.
6. **Start with a short test.** Use **Continue** with an existing save in an open area. Face forward and select **Settings → Recenter** with the right trigger. Wait for confirmation, then press B. Walk, turn slowly and check both eyes. Stop if you feel uncomfortable.

On first launch, the Player uses Brazilian Portuguese if the Windows display language is Portuguese. It uses English for all other languages and if detection fails. Choose **English** or **Português (BR)** at the top of the Player or in **Settings → Comfort → Language** in VR. Your saved preference takes priority.

## Controls

> **If a menu ignores the stick**, let the left stick return to center. Hold your left hand beside your left ear without squeezing Grip. Move the same stick like a D-pad (↑ ↓ ← →). In menus the right stick works beside your right ear too. Center the stick before lowering your hand.

| Action | How |
| --- | --- |
| Open the VR panel on foot | Tap Menu on the left controller. Hold it for the game menu. |
| Open the VR panel from a game menu | Hold Menu for one second. During a cutscene the game handles Menu. Some sequences cannot pause. |
| Navigate a terminal | Keep the left hand down and use the left stick. The map preview stays still. |
| Pan the interactive map | Move the left stick. Raise your hand to your ear for directional options. |
| Climb a rope or ladder with the stick | Under **Settings → Comfort**, turn off **Ropes and ladders by hand**. **Two hands on ledges** only affects pulling yourself up over an edge. |
| Find a gesture | Open **How to play** in the Player and search by control or action. |

### Reading a choice

In Alpha 2, a live scene can switch to the full, flat picture when the mod detects cropped options. If only the directional icon is visible, face forward and keep the stick centered. Hold either hand beside the ear on that side without Grip. Wait a moment for the whole picture. Raising the hand alone sends no direction.

Once the text is readable, move the stick on that side. Let it return to center, then lower your hand. The previous view should return a few seconds after the labels disappear. If the text stays hidden, leave the choice unconfirmed and report the scene mode, which eye was affected and whether turning your head helped. Avoid spoilers.

## FPS in VR

In Alpha 2, enable **Picture → Show FPS in VR** in Player or **Settings → Frame stats → Show FPS in VR** in the headset. It starts off. Close the panel and wait about a second. The counter follows your head at the top right during first-person play. It hides in menus and starts a new reading when you return.

| Reading | What it measures each second |
| --- | --- |
| Original | New stereo pairs from the game. Both eyes together count as one pair. |
| Generated | New frames made by Native Framegen and submitted successfully. A repeated frame adds nothing here. |
| Submitted | Stereo frames sent to OpenXR, including repeats. |

The **Hz** label is the reported refresh rate. Read the three columns separately. A generated frame can already use the latest original, so adding the first two counts can overstate the rate. With OFXR, **Generated** shows `--`. Press **F6** to check the external layer. Record an unavailable reading as `--` and a measured zero as `0`.

## Known issues

| Symptom | What to try or report |
| --- | --- |
| Missing choice text | Try the [full picture](#reading-a-choice) in Alpha 2. In Alpha 1, the gesture only sends directions. Some labels may remain hidden. |
| Scene edges clip, credits repeat, light moves with your head or the camera briefly dips below the set | Record the scene mode and direction of view. Try Window between scenes. |
| A leg looks misplaced | Recenter. Check **Settings → Comfort → Camera height** and start at 0 cm. |
| Stutter, rain artifacts or flickering hands | Try Balanced. **Performance** is an experimental image profile. **Light** lowers the output resolution independently. |
| Water looks darker in one eye | Note which eye and whether nearby ground also differs. This can happen in Balanced. |
| Hard to stow cargo or pick something up | Describe the hand, the prompt and how far you had to reach. Stop if that movement is uncomfortable. |
| The game or VR stays open after exit | Note which stayed open and how long you waited. Wait for both to close before removing or updating the mod. Two extra simulator runs had a delayed exit. This still needs a check in the real game. |

## Remove or update

Exit through the game menu. Wait for the game and VR to close. Extract the new ZIP outside the game and open `DS2 VR Player.exe`. Check the folder and the build shown on **Home**.

| Player status | What to do |
| --- | --- |
| **Previous version** | Click **Remove** and confirm the folder and build. To update, click **Install** after removal. You can do both in the new Player without the old launcher. |
| **Installed** | This package already matches. Click **Remove** and confirm if you want to uninstall it. |
| **Another DLL** | Stop. Leave the file in place and check which mod installed it. An unlisted build may require its original Player. |
| **Not installed** | Click **Install** for a new installation. If you just removed the mod, you can stop here. |

The Player removes only a verified `version.dll`. It checks the size and SHA-256 of earlier builds again at confirmation, including manual installs. If the file changes or removal is pending, click **Check again**. Never overwrite an unidentified DLL.

After uninstalling, check the regular game and your progress through Steam. Keep `%LOCALAPPDATA%\ds2vr` with your backups and settings. Removing the mod does not roll back saves. Back up saves yourself before manual installs or direct Steam launches.

## Share a test result

[Share a compatibility result](https://github.com/petonexus/ds2-vr/issues/new?template=compatibility.md) even if the test went well. For a specific issue, [report a bug](https://github.com/petonexus/ds2-vr/issues/new?template=bug_report.md). Write GitHub reports in English. If you cannot access the code repository, reply in the test invitation thread.

For a 15-minute GPU test, compare **Light** and **Medium** on the same route, changing only the output limit. Skip the second pass if the first is uncomfortable.

- Include the Player version, game build, desktop or laptop GPU, VRAM, driver, headset, connection, runtime and actual Hz.
- Check the active mode, profile and scale in **Settings → Frame stats**. Close the panel and note [Original, Generated and Submitted](#fps-in-vr) on each pass. Include how turning felt. For OFXR, report the **F6** input and output separately.
- Tell us whether installation, loading a save, playing, exiting and removal worked. For a problem, include the smallest sequence that reproduces it.

When available, choose **Settings → Report → Mark problem now**. Save the report before launching again. Review it locally. Detailed recording is optional and can include hand motion. Keep spoilers, personal paths, accounts, saves, captures, logs and support ZIPs out of public posts. See [privacy and sensitive reports](SECURITY.md).

## About

By Marco ([petonexus](https://github.com/petonexus)). [Project overview](https://github.com/petonexus/ds2-vr) · [Mod source at c9efc51](https://github.com/petonexus/ds2-vr/commit/c9efc5118cd32af2513774ae2776270e43d152a7) · [Game license agreement](https://store.steampowered.com/eula/3280350_eula_0)

You need your own copy of the game. No game files are included. See `LICENSE.txt`, `THIRD_PARTY.md` and `NOTICES.txt` in the Player ZIP. This independent fan project has no affiliation with Kojima Productions, Sony Interactive Entertainment or Nixxes.
