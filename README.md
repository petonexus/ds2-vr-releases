# Death Stranding 2 VR · Player

[Português do Brasil](README.pt-BR.md) · [Releases](https://github.com/petonexus/ds2-vr-releases/releases) · [Controls](#controls) · [Known issues](#known-issues) · [Remove or update](#remove-or-update)

A free, unofficial VR mod for *Death Stranding 2: On the Beach* on Steam for Windows. Walk in first person, handle cargo with tracked controllers and open the map in VR.

**Compatibility alpha.** A first headset session covered roughly an hour, including a delivery, combat, the map and a manual save. The full campaign and the minimum GPU requirements are still unverified.

> [!IMPORTANT]
> **Back up your regular saves before you play.** Some scenes can show just a directional icon with the choice text cut off, even in Window mode. Avoid confirming an option you cannot read.

## Get the Player

1. Open [Releases](https://github.com/petonexus/ds2-vr-releases/releases). Check the **Pre-release** notes for your game version. If no Player ZIP is listed, there is no build available for you to download yet.
2. Under **Assets**, choose the named **Player ZIP** containing `DS2 VR Player.exe`. The ZIP ending in `-Source.zip` contains matching mod source. GitHub’s automatic **Source code** downloads here contain only release documentation.
3. Compare the complete SHA-256 with the value in the release notes. In PowerShell, replace `PLAYER.zip` with the exact name of the downloaded file.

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

This is a reference setup. **No minimum GPU or VRAM has been established.** We still need independent results for the RTX 5070, cards with less memory, Radeon hardware and other headset configurations. Radeon support is experimental. Intel graphics are unsupported in this alpha. See each release for the checks performed on that exact build.

## Install and play

1. **Protect your progress.** Close the game. Check the Steam account and wait for sync. Copy the entire `Documents\DEATH STRANDING 2 - ON THE BEACH` folder to a safe location. The Player uses your normal saves. It also backs up local saves on install and before each launch through **Play now**. It cannot verify your Steam Cloud account or sync status.
2. **Extract outside the game folder.** Read `README.txt`. Keep the extracted folder for later removal. If you use a Radeon, first run the regular game without the mod to create its graphics settings. If you already use a mod that provides `version.dll`, stop before installing.
3. **Open `DS2 VR Player.exe`.** Check the folder containing `DS2.exe`. Click **Install** and wait for **Installed**. If a backup fails or saved progress is missing, stop and check your account and files. The Player needs no Python installation.
4. **Connect the headset.** Select its OpenXR runtime. Start with external frame generation off, including OFXR. On GeForce, try **Native Framegen**, **Balanced**, **80%** scale and **Window** for scenes. With less VRAM, start at **Light** (up to 1280 × 1440 per eye). On Radeon, use the AMD FSR settings shown in the Player.
5. **Match refresh rates.** Choose 90 Hz in the headset app and Player if available. At 90 Hz with 3× generation, the target is 30 real stereo pairs/s. Actual performance varies. Save your settings, click **Play now** once and wait for shaders.
6. **Start with a short test.** Use **Continue** with an existing save in an open area. Face forward and select **Settings → Recenter** with the right trigger. Wait for confirmation, then press B. Walk, turn slowly and check both eyes. Stop if you feel uncomfortable.

On first launch, the Player uses Brazilian Portuguese if the Windows display language is Portuguese. It uses English for all other languages and if detection fails. Choose **English** or **Português (BR)** at the top of the Player or in **Settings → Comfort → Language** in VR. Your saved preference takes priority.

## Controls

> **Menu not responding to the stick?** Let the left stick return to center. Hold your left hand beside your left ear and move the same stick. It now acts as the D-pad (↑ ↓ ← →). No Grip needed. In menus you can also use the right stick beside your right ear. Center the stick before lowering your hand.

| Action | How |
| --- | --- |
| Open the VR panel on foot | Tap Menu on the left controller. Hold it for the game menu. |
| Open the VR panel from a game menu | Hold Menu for one second. During a cutscene the game handles Menu. Some sequences cannot pause. |
| Navigate a terminal | Keep the left hand down and use the left stick. The map preview stays still. |
| Pan the interactive map | Move the left stick. Raise your hand to your ear for directional options. |
| Find a gesture | Open **How to play** in the Player and search by control or action. |

## Known issues

| Symptom | What to try or report |
| --- | --- |
| Missing choice text | The D-pad gesture sends directions. It cannot reveal hidden text. Tell us if looking straight ahead changes the crop. No reliable workaround yet. |
| Scene edges clip, credits repeat, light moves with your head or the camera briefly dips below the set | Record the scene mode and direction of view. Try Window between scenes. |
| A leg looks misplaced | Recenter. Check **Settings → Comfort → Camera height** and start at 0 cm. |
| Stutter, rain artifacts or flickering hands | Try Balanced. **Performance** is an experimental image profile. **Light** lowers the output resolution independently. |
| Water looks darker in one eye | Note which eye and whether nearby ground also differs. This can happen in Balanced. |
| Hard to stow cargo or pick something up | Describe the hand, the prompt and how far you had to reach. Stop if that movement is uncomfortable. |

## Remove or update

Exit through the game menu and wait for the game to close. Click **Remove** in the same Player used to install. Verify the regular game and your progress through Steam. Keep `%LOCALAPPDATA%\ds2vr` with your backups and settings. Removing the mod does not roll back saves.

For an update, remove the previous build first and extract the new one to a separate folder. For manual installs, use the DLL hash and removal steps in that exact release. Never replace or remove an unidentified DLL. Manual installs and direct Steam launches require your own save backups.

## Share a test result

[Share a compatibility result](https://github.com/petonexus/ds2-vr/issues/new?template=compatibility.md) even if the test went well. For a specific issue, [report a bug](https://github.com/petonexus/ds2-vr/issues/new?template=bug_report.md). Write GitHub reports in English. If you cannot access the code repository, reply in the test invitation thread.

For a 15-minute GPU test, compare **Light** and **Medium** on the same route, changing only the output limit. Skip the second pass if the first is uncomfortable.

- Include the Player version, game build, desktop or laptop GPU, VRAM, driver, headset, connection, runtime and actual Hz.
- In **Settings → Frame stats**, check the active mode, profile, scale and real pairs/s. Describe how turning felt with the panel closed.
- Tell us whether installation, loading a save, playing, exiting and removal worked. For a problem, include the smallest sequence that reproduces it.

When available, choose **Settings → Report → Mark problem now**. Save the report before launching again. Review it locally. Detailed recording is optional and can include hand motion. Keep spoilers, personal paths, accounts, saves, captures, logs and support ZIPs out of public posts. See [privacy and sensitive reports](SECURITY.md).

## About

By Marco ([petonexus](https://github.com/petonexus)). [Mod source](https://github.com/petonexus/ds2-vr) · [Game license agreement](https://store.steampowered.com/eula/3280350_eula_0)

You need your own copy of the game. No game files are included. See `LICENSE.txt`, `THIRD_PARTY.md` and `NOTICES.txt` in the Player ZIP. This independent fan project has no affiliation with Kojima Productions, Sony Interactive Entertainment or Nixxes.
