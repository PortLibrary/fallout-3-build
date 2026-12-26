# Fallout 3 for iPhone and iPad · Build your own IPA

Build **Fallout 3** (Xbox 360, 2008) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#Fallout3iOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Fallout 3 on PortLibrary](https://portlibrary.com/port/fallout-3-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/Fallout3iOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Fallout 3 already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 disc of Fallout 3 as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Field | Value |
| --- | --- |
| Release | USA/Europe, single disc |
| Media ID | `66420EB4` |
| Version | 0.0.0.1 |
| Needed for the build | `default.xex` |

Other revisions are refused, because the guide checks the file's SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `Fallout3iOS`. This imports the port and creates a draft release.
3. **Get `default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#Fallout3iOS), tap **Choose ISO from Files** and pick your disc image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box, then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took under three minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your disc image into the app's Documents folder and name it exactly `Fallout 3.iso`, with the space.
3. Open the app. You can skip the intro movie with A.

Use a gamepad or the touch controls. Tap **Layout** to move the buttons. A connected gamepad hides the touch controls.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| iPhone Duo | One session of about 19 minutes at 30 FPS for most of the time, which is the game's cap |
| Story | From birth to the 10th birthday party in Vault 101. Nothing after that has been played |
| Character name | Cannot be typed. The app uses the default, "Player Name" |
| Saves | The autosave is written on the phone. Loading it after a restart was checked on a Mac |
| Touch controls | A generic layout that has not been tuned for this game |

New shaders compile in the background while you play, so an effect can briefly be missing or look wrong the first time. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" in the guide | Choose the full ISO of this game, not an extracted folder or another game |
| "Different game revision" | Compare the media ID of your disc with the table above |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `default.xex` to the `game-input` release with its original name, then run the build again |

## Keep game files private

`default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Fallout 3 and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
