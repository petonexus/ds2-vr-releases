# Preparing a player release

1. Start a GitHub draft. Use the version on the actual package. Keep it private while the build is being tested.
2. Check the archive against its file list. Leave out game assets, game binaries, saves, captures, dumps, development settings, credentials and personal paths.
3. Include the applicable licenses, third-party notices and corresponding source for the exact shipped code. Verify the source is accessible to the recipients. The standalone core library alone does not cover the full mod.
4. Test installation, startup, play and removal using the packaged files. Distinguish headset results from simulator and offline checks.
5. Fill in the [release notes](RELEASE-TEMPLATE.md), attach the reviewed archive to the draft and verify the downloaded copy against its SHA-256.
6. Check visibility and obtain Marco's approval before publishing. Update the player README and website only after the release and download work for the intended audience.
