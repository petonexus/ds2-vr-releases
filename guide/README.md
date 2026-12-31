# Death Stranding 2 VR · Player

**English** · [Português](README.pt-BR.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[← Quick start](../README.md)

[Releases](https://github.com/petonexus/ds2-vr-releases/releases) · [Install](#install-and-play) · [Ultra Performance](#ultra-performance) · [PICO](#pico) · [Controls](#controls) · [FPS](#fps-in-vr) · [Known issues](#known-issues) · [Remove or update](#remove-or-update)

A free, unofficial VR mod for *Death Stranding 2: On the Beach* on Steam for Windows. Walk in first person, handle cargo with tracked controllers and open the map in VR.

**[▶ Watch the VR trailer on YouTube](https://youtu.be/k7Zs30qusLo)**

**Our focus is immersive first-person VR.** Our [goal for 1.0](https://github.com/petonexus/ds2-vr/blob/main/docs/ROADMAP.md) is for you to play the entire campaign comfortably with just two VR controllers, using gestures, buttons and thumbsticks.

Dedicated **gamepad** support would need to come from the community. To contribute, [propose a control scheme](https://github.com/petonexus/ds2-vr/issues/new?template=proposal.md) and [submit a pull request for review](https://github.com/petonexus/ds2-vr/blob/main/CONTRIBUTING.md#gamepad-support).

**[Alpha 5](https://github.com/petonexus/ds2-vr-releases/releases/tag/r48-alpha.5)** · [Reload](#physical-reload) · [PICO](#pico) · [Settings → Comfort → Arm reach for balance](#balance) · [Full vehicle visor](#vehicle-visor)

Alpha 5 adds illustrated steps in **How to play**. In **Comfort**, preview a profile and apply only the changes you want. Physical headset testing is still pending.

In Alpha 5, **Problems** shows the last recorded startup step. The Quest 3 report with an RTX 5070 Ti remains open. [#2](https://github.com/petonexus/ds2-vr/issues/2)

Alpha 3.1 brings the full 13-action controller remapper from Alpha 2.6 together with PICO, arm calibration for balance and the full vehicle visor. Custom layouts still need testing in a real headset.

**Alpha 2.5** lets you [swap Menu with a stick click](#change-the-menu-button). The left controller’s Menu button stays the default.

**Alpha 2.4** reuses textures and releases old image views gradually without changing your resolution or effects. The FPS counter is smaller and closer to the center. A repeated frame alone can no longer trigger or prolong automatic framing of dialogue choices. Stutters near BT swarms and on elevated roads are still under investigation. Try two new [ladder placement modes](#placing-a-ladder) in VR. **Immersive** stays on by default.

The mod now handles VR controller compatibility automatically. To change just the Menu button, open **Controls → Menu button**.

**Alpha 2.2** introduced an interactive [equipment wheel tutorial](#equipment-wheel-and-weapons). Look at your left wrist to learn how to choose an item and switch weapons.

**Alpha 2** introduced a [counter in the headset](#fps-in-vr) and a [full view of scene choices](#reading-a-choice). The Player can [remove recognized earlier builds](#remove-or-update), including Alpha 1. The first hour on an earlier R47 build covered a delivery, combat, the map and a manual save. We’ve run two short [Alpha 2 headset tests](#tested-setup). The full campaign remains untested.

> [!IMPORTANT]
> **Back up your regular saves before you play.** Some scenes can crop choice text, even in Window mode. If you see only the D-pad, [try the full picture](#reading-a-choice). Wait until you can read the options before choosing.

> [!WARNING]
> **VRAM in Alpha 2** · We recommend **16 GB or more** for the best experience. Even on a 16 GB card, you may see flicker, visual glitches or stuttering.
>
> - **12 GB to under 16 GB** — Start with [Ultra Performance](#ultra-performance) and **Low** graphics.
> - **10 GB to under 12 GB** — Experimental only. Try the same settings.
> - **Under 10 GB** — Untested and currently discouraged.
>
> With **everything on Low** at 72 Hz, VRAM use across the entire RTX 4080 SUPER 16 GB **averaged 8.07 GiB** and **peaked at 8.31 GiB**. That doesn’t establish that an 8 GB card can run the game. If play feels smooth, [raise one setting at a time](#fine-tune-the-picture).
>
> [Share your results](#share-a-test-result) even if everything worked. Reports from 10 GB and 12 GB cards are especially helpful.

## Get the Player

1. Open [Releases](https://github.com/petonexus/ds2-vr-releases/releases/tag/r48-alpha.5). Check the **Pre-release** notes for your game version. This guide covers **Alpha 5**. If you have Alpha 1, follow its `README.txt`. Only download a build when its Player ZIP is listed.
2. For Alpha 5, under **Assets**, choose **`DS2-VR-R48-e0a9a9e.zip`**, the Player ZIP containing `DS2 VR Player.exe`. The ZIP ending in `-Source.zip` contains matching mod source. GitHub’s automatic **Source code** downloads here contain only release documentation.
3. Download `SHA256SUMS.txt` under **Assets** and compare the full SHA-256 on the line for your Player ZIP. In PowerShell, replace `PLAYER.zip` with the exact name of the downloaded file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLAYER.zip'
```

The alpha executable and DLL are unsigned. If the hash differs or Windows blocks a file, stop and report the warning. Keep your system protections enabled.

## Tested setup

**Alpha 3 tests (before Alpha 3.1)** · Tests at 80% used an RTX 4080 SUPER and a simulated headset. The FSR tests simulated Radeon selection on that GeForce. Physical Radeon hardware and the new gestures in a real headset still need testing. A pause before stereo can still occur.

| Component | First headset session · R47 `aa9eb66` |
| --- | --- |
| Game | Steam for Windows, `1.10.89.0`, Direct3D 12 |
| PC | Windows 11 Pro, Core i5-13400F, 64 GB RAM |
| Graphics | GeForce RTX 4080 SUPER, 16 GB VRAM |
| Headset | Meta Quest 3, Virtual Desktop OpenXR (VDXR), 90 Hz |
| Controllers | Two tracked controllers using the Touch profile |
| Image | Native Framegen, mostly Balanced, up to 1792 × 2016 per eye |

**Alpha 2 at 72 Hz.** In two short runs on the RTX 4080 SUPER 16 GB, we used **Ultra Performance**, **Light** output and **80%** scale. We also selected the experimental **Performance** image mode manually. The GeForce default is **Balanced**.

These figures include all samples taken during VR gameplay and cover the **entire GPU**.

| VR graphics | Average VRAM | Peak VRAM |
| --- | ---: | ---: |
| All eight groups on Low | 8.07 GiB | 8.31 GiB |
| Four on Medium, four on Low | 8.71 GiB | 8.93 GiB |

In the second run, we raised only textures and filtering, clouds and volumetric lighting, terrain and level of detail to **Medium**. More demanding scenes may use more VRAM.

**No minimum GPU or VRAM has been established.** We still need tests on cards with less memory, including the RTX 5070, and on other headsets. Radeon support is experimental. Intel graphics are unsupported in this alpha.

## Install and play

> **Updating from Alpha 2 through Alpha 4?** [Remove the previous version](#remove-or-update) with the Alpha 5 Player before installing.

> After a successful install or launch, Player keeps the three newest complete backups. It also keeps an older copy if it is the last one with a profile’s saves. Player permanently deletes the other old backups. Move a copy elsewhere to keep it. (`%LOCALAPPDATA%\ds2vr\backups`)

1. **Protect your progress.** Close the game. Check the Steam account and wait for sync. Copy the entire `Documents\DEATH STRANDING 2 - ON THE BEACH` folder to a safe location. The Player uses your normal saves. It also backs up local saves on install and before each launch through **Play now**. It cannot verify your Steam Cloud account or sync status.
2. **Extract outside the game folder.** Read `README.txt`. Use a fresh folder for each build. If you use a Radeon, first run the regular game without the mod to create its graphics settings. If another mod provides `version.dll`, stop before installing.
3. **Open `DS2 VR Player.exe`.** Check the folder containing `DS2.exe`. If **Previous version** appears, [remove that build](#remove-or-update) first. Click **Install** and wait for **Installed**. If a backup fails or saved progress is missing, stop and check your account and files. The Player runs without Python.
4. **Connect the headset.** Select its OpenXR runtime and turn off external frame generation, including OFXR. To reduce VRAM use, try [Ultra Performance](#ultra-performance). Otherwise, start with **Native Framegen**, **Balanced** on GeForce or AMD FSR on Radeon, **80%** scale and **Window** for scenes.
5. **Choose the refresh rate in the headset app.** If supported, try 72 Hz with Ultra Performance or 90 Hz for the standard setup. Match the preference in the Player. Click **Save settings** if shown, then **Play now** once and wait for shaders.
6. **Start with a short test.** Use **Continue** with an existing save in an open area. Face forward and select **Settings → Recenter** with the right trigger. Wait for confirmation, then press B. Walk, turn slowly and check both eyes. Stop if you feel uncomfortable.

On first launch, the Player uses Brazilian Portuguese if the Windows display language is Portuguese. It uses English for all other languages and if detection fails. Choose **English** or **Português (BR)** at the top of the Player or in **Settings → Comfort → Language** in VR. Your saved preference takes priority.

In **Comfort**, compare **Immersive** and **Comfort** with your current edits. Pick the changes you want, then choose **Apply selection** and **Save settings**. You can preview a profile while the game is running.

## Ultra Performance

With the game closed, open **Picture → Ultra Performance**. Any supported card can use this profile. If you have no saved profile and the Player detects up to 12 GB of dedicated VRAM, it selects Ultra Performance automatically. This includes experimental Radeon support. Playability on a 12 GB card still needs testing.

The starting settings are **Light** (up to 1280 × 1440 per eye), **80%** scale, **Native Framegen** and **Balanced** on GeForce or AMD FSR on Radeon. Game graphics start at **Low** for VR. The mod leaves your regular game's saved graphics unchanged.

### PICO

If PICO already gives you stereo, keep it in the game menu. Choose the VR scale in Player. With PICO Quality active, dynamic resolution off and the game's frame generation off, the mod asks the game to disable PICO upscaling when setting the VR resolution. The menu may still list PICO for antialiasing.

Check the active scale under **Settings → Frame stats** in VR. If the game keeps smaller textures, GeForce with DLSS may temporarily limit the scale to 60%. Your saved choice stays the same. On Radeon, experimental FSR needs full-size input. If the game keeps rendering at a reduced resolution, the picture stays flat.

With the game closed, choose **Picture → Intermediate** to try a mix of quality settings. This preset uses 100% scale on GeForce and 80% on Radeon. Set your headset to 90 Hz for a target of 30 stereo pairs per second.

### Fine-tune the picture

1. Open **Advanced · in-game VR graphics** and set **Overall quality → Low** for all eight groups. Click **Save settings** and try a familiar route. Check the picture as you walk and turn your head.
2. If play feels smooth, close the game and raise **only Textures and filtering** to **Medium**. Overall quality now shows **Custom**. Save, restart the game and repeat the same route.
3. If the picture looks better and play still feels comfortable, raise **one more group at a time**. Repeat the test after each change. If you notice stuttering or visual glitches, undo the last change, save and test again.

You can also adjust clouds and volumetric lighting, terrain, shadows, level of detail, reflections, ambient occlusion and translucency. **Overall quality** sets all groups to **Low**, **Medium** or **High** at once. Ray tracing stays off at every level. To start over, click **Restore Ultra Performance** and then **Save settings**.

**Shadows** also controls shadow resolution and screen-space shadows. **Translucency** uses half resolution on Low and Medium, full resolution on High. Turning Ultra Performance off keeps the eight saved choices for later.

### Refresh rate and frame generation

In **Picture → Advanced · refresh rate and multiplier**, **Desired rate** is a preference. Change the actual rate in your headset app. **OpenXR now** shows the rate reported during play. **Last Player reading** is from a previous session. The **80%** scale is independent of Hz.

| OpenXR rate | Standard target | Ultra Performance target |
| --- | --- | --- |
| 72 Hz | 36 pairs/s × 2 | 24 pairs/s × 3 |
| 80 Hz | ≈26.7 pairs/s × 3 | 20 pairs/s × 4 |
| 90 Hz | 30 pairs/s × 3 | 30 pairs/s × 3 |
| 120 Hz | 30 pairs/s × 4 | 30 pairs/s × 4 |

Ultra Performance starts with a 72 Hz preference and enables **Economy** for both 72 and 80 Hz. Only the setting for the actual OpenXR rate applies. These Native Framegen targets are estimates. Economy is experimental and can increase latency. If turning feels delayed, turn it off for that rate, save and reopen the game.

## Controls

> **Main menu** · If the VR Guide is open, press **B** to close it. Keep your left hand down, move the left stick up or down and press **A** on the right controller to confirm.

> If the menu does not respond after closing the Guide, check your profile under **Controls** and restart the game. You can still use an Xbox controller. There is no gamepad-only mode.

> **If a menu calls for the D-pad**, let the left stick return to center. Hold your left hand beside your left ear without squeezing Grip. Move the same stick like a D-pad (↑ ↓ ← →). In menus the right stick works beside your right ear too. Center the stick before lowering your hand.

The VR panel cancels a click if the controller disconnects. Release the trigger before trying again.

| Action | How |
| --- | --- |
| Open the VR panel on foot | Tap your chosen Menu button. Hold it for the game menu. |
| Open the VR panel from a game menu | Hold Menu for one second. During a cutscene the game handles Menu. Some sequences cannot pause. |
| Navigate a terminal | Keep the left hand down and use the left stick. The map preview stays still. |
| Pan the interactive map | Move the left stick. Raise your hand to your ear for directional options. |
| Climb a rope or ladder with the stick | Under **Settings → Comfort**, turn off **Ropes and ladders by hand**. **Two hands on ledges** only affects pulling yourself up over an edge. |
| Find a gesture | Open **How to play** in the Player and search by control or action. |

### Customize controls

1. Close the game. In Player, open **Controls**. Choose **Meta Quest** (default) for Touch or Touch emulation. With Index controllers, even on a Pimax headset, try **Valve Index** (experimental). Press the left trackpad firmly to open the panel.
2. Find an action and choose an input of the same type. The layout changes to **Custom**. If another action uses that input, the two swap. On a stock Quest layout, assigning **Right B** to **Confirm / pick up** moves **Back / cancel** to **Right A**. Stick clicks and movement are separate. Review the changes, click **Save settings** and restart the game. Each profile keeps its own layout.

Before saving, you can use **Undo** to reverse the last change. To restore the defaults on your PC, choose **Reset profile** and **Save settings**. **Export JSON** and **Import JSON** let you share one DS2 VR layout at a time.

If a button fails, close the game and check **Controls**. Player flags inputs unavailable in the last OpenXR session with both controllers. It may suggest a replacement for Menu, Confirm or Back. The system may still reserve a button. PS VR2 Sense has no dedicated preset.

### Change the Menu button

Use this shortcut for the standard Quest layout. For a custom layout, change Menu in [Controls](#customize-controls). Custom mappings take priority over `menu_button`.

In Player, go to **Controls → Menu button**. Keep **Left Menu** or choose the left stick click (**L3**) or the right stick click (**R3**). Click **Save settings** and restart the game. The guide and button prompts follow your selection.

Choosing L3 moves sprint to the original Menu button. Choosing R3 moves jump there. To take a vehicle apart, press and hold the original Menu button and the other stick together. If your headset reserves Menu, that shortcut is unavailable. You can still swing both arms to sprint and raise them to jump.

Player saves `menu_button` in `%LOCALAPPDATA%\ds2vr\fit.json` (`0` for Menu, `1` for L3, `2` for R3). If OpenXR doesn’t report the chosen click, switch back to **Left Menu** in Player.

<a name="balance"></a>

### Arm reach for balance

In VR, open **Settings → Comfort → Arm reach for balance** and select **Measure**. Face forward, release both grips and triggers, and spread your arms comfortably to the sides for one second. The mod measures each side separately.

To steady yourself, spread both arms with your hands open while moving or when the balance warning appears. Each arm needs to reach 60% of its measurement (at least 36 cm). You can then bend your elbows and hold at 50% (at least 31 cm). Without calibration the thresholds are 45 cm and 38 cm per arm.

<a name="vehicle-visor"></a>

### Full vehicle visor

In a vehicle, hold the left Grip next to your left ear. Look at a target and tap X when you can place a marker. To get off, release the Grip or lower your hand, then release X and press it again. Turn off **Full vehicle visor** for the compact compass.

To steer with your body, enable **Comfort → Advanced → Board and vehicles → Lean to steer the board**. It starts off. Lean your head and torso together for a gentle turn. The left stick takes priority. Center both the stick and your body before leaning again.

### Placing a ladder

**Settings → Experimental → Ladder placement**

**Immersive** keeps the original hand gestures and triggers. Choose **Stabilized** to aim with your right controller without tilting the ladder as you roll your wrist, or **Head aiming** to aim with the dot in the center of your view.

In either alternative, hold the left trigger to preview and pull the right trigger to place. Release the left trigger to cancel. Press **X** during the preview to change length when available. You can switch modes in VR. Your choice is saved and leaves climbing and anchors unchanged.

### Equipment wheel and weapons

On foot, close the VR Guide with **B** if it’s still open. The tutorial starts during a quiet moment. Raising your hand to your ear activates the D-pad. For the wheel, use your **left wrist**.

1. Release both Grips and triggers. Look at your left wrist as if checking a watch.
2. Start with the **right stick** centered. Tilt it up for **Weapons**, down for **Tools** or right for **Actions**. If the right arrow shows **Page**, open **Weapons**, center the stick and tap **A** to cycle tabs.
3. Let the stick return to center. Keep looking at your wrist. Point with your right hand or tilt the right stick toward an item. When it lights up, squeeze **right Grip** or tap **Y** to select it. Lower your wrist to cancel.
4. With the wheel closed, hold **left Grip** and tap **Y** to switch weapons. Tap **Y** alone to draw or holster.

To skip or replay the tutorial, tap your chosen **Menu** button and open **Guide → Wheel tutorial**. Choose **Skip** or **Replay**. If it’s off, select **Settings → Comfort → Tutorial → Until learned**. In the Player, search for `wheel` under **How to play**.

<a name="physical-reload"></a>
**Reload**

In **Comfort → Advanced → Combat and reloading → Reload**, choose **Automatic**, **Assisted manual** or **Physical manual**.

In either manual mode, press **B** to eject a detachable magazine early. Hold the left Grip at your hip to pick up a fresh magazine. For assisted insertion, bring the magazine close to the gun. For physical insertion, push it up until it clicks, then release Grip. On a shotgun, aim behind the trigger hand. Work the bolt on long guns.

If the magazine does not click into place, lower it and try again or switch to **Assisted manual**.

### Reading a choice

In Alpha 2, a live scene can switch to the full, flat picture when the mod detects cropped options. If only the directional icon is visible, face forward and keep the stick centered. Hold either hand beside the ear on that side without Grip. Wait a moment for the whole picture. Raising the hand alone sends no direction.

Once the text is readable, move the stick on that side. Let it return to center, then lower your hand. The previous view should return a few seconds after the labels disappear. If the text stays hidden, leave the choice unconfirmed and report the scene mode, which eye was affected and whether turning your head helped. Avoid spoilers.

## FPS in VR

In Alpha 5, enable **Picture → Show FPS in VR** in Player or **Settings → Frame stats → Show FPS in VR** in the headset. It starts off. Close the panel and wait about a second. In first person, the counter follows your head and sits above and to the right of the aiming point. It hides in menus and starts a new reading when you return.

| Reading | What it measures each second |
| --- | --- |
| Original | New stereo pairs from the game. Both eyes together count as one pair. |
| Generated | New frames made by Native Framegen and submitted successfully. A repeated frame adds nothing here. |
| Submitted | Stereo frames sent to OpenXR, including repeats. |

The **Hz** label shows the refresh rate reported by OpenXR. Read the three columns separately. A generated frame can already use the latest original, so adding the first two counts can overstate the rate. With OFXR, **Generated** shows `--`. Press **F6** to check the external layer. Record an unavailable reading as `--` and a measured zero as `0`.

**Peak** shows the longest gap OpenXR predicted between new stereo pairs over the last five readings. A single 125 ms gap can reveal a brief hitch even after the average recovers.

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

> [!IMPORTANT]
> The Alpha 5 Player recognizes the public Alpha 4 DLL (`013277d`). For **Previous version**, choose **Remove**, wait for **Not installed**, then choose **Install**. Never overwrite an unknown DLL.

Before updating, close the game, VR and all Players. Back up your saves and copy `%LOCALAPPDATA%\ds2vr\fit.json` to a separate folder if it exists. The Alpha 5 Player preserves valid Alpha 2.6 controller maps and applies them. A complete valid custom map takes priority over the simple Menu button choice. It cannot restore a layout already lost before this update.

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

In **Problems → Startup details**, review the text before selecting **Copy diagnosis**. The last recorded step cannot confirm depth in the headset.

When available, choose **Settings → Report → Mark problem now**. Save the report before launching again. Review it locally. Detailed recording is optional and can include hand motion. Keep spoilers, personal paths, accounts, saves, captures, logs and support ZIPs out of public posts. See [privacy and sensitive reports](../SECURITY.md).

## About

[**Petonexus**](https://github.com/petonexus) · [Project overview](https://github.com/petonexus/ds2-vr) · [Mod source for Alpha 5](https://github.com/petonexus/ds2-vr-releases/releases/download/r48-alpha.5/DS2-VR-R48-e0a9a9e-Source.zip) (`e0a9a9eb999abd03856b8e8d72f4e0e53c32e72d`) · [Game license agreement](https://store.steampowered.com/eula/3280350_eula_0)

You need your own copy of the game. No game files are included. See `LICENSE.txt`, `THIRD_PARTY.md` and `NOTICES.txt` in the Player ZIP. This independent fan project has no affiliation with Kojima Productions, Sony Interactive Entertainment or Nixxes.
