# Preparing a Player release

Read the [distribution instructions](AGENTS.md) before preparing an update. For source changes, follow the [development workflow](https://github.com/petonexus/ds2-vr/blob/main/docs/DEVELOPMENT.md).

This repository hosts the Player guide and release assets. The mod is built from [ds2-vr](https://github.com/petonexus/ds2-vr). A tag here identifies the distribution documentation. The full source revision in the notes identifies the code used to build the binaries.

## Build and review

1. Use a clean, committed checkout of the source repository. Follow its [Windows build guide](https://github.com/petonexus/ds2-vr/blob/main/docs/BUILD.md). Record the full commit, supported game build and test results.
2. Build the Player and its DLL together. Run the project checks. Package with `python tools/vrdev.py package <existing-output-folder>` from the source checkout. Use a new directory outside the repository.
3. Check the ZIP contents against the expected seven files. Include the executable, `Manual/version.dll`, both guides, `LICENSE.txt`, `NOTICES.txt` and `THIRD_PARTY.md`. Verify the embedded DLL matches the manual DLL. Run the extracted Player with `--verify-package` and require exit code 0.
4. Archive the complete corresponding mod source from that same commit, including build scripts and notices. Ensure the intended recipients can access it. Exclude game files, saves, logs, captures, development settings, keys, personal paths and private replays from both archives.
5. Check installation, startup, loading a save, exit, removal and the regular game after removal. Separate synthetic checks from simulator results and physical headset sessions. Record any remaining checks and their effect on readiness.
6. Compute SHA-256 for both final archives. Generate `SHA256SUMS.txt` using the exact filenames. If either archive changes, repeat the affected checks and update every hash.

## Check the upgrade path

Before building a successor, follow [Recognizing an earlier Player](https://github.com/petonexus/ds2-vr/blob/c9efc5118cd32af2513774ae2776270e43d152a7/docs/BUILD.md#recognizing-an-earlier-player) in the source repository. Verify the prior download and record its manual DLL size, SHA-256 and build label. A rebuild of the same commit can produce different bytes.

Test a copy of each supported previous DLL in an isolated game folder. Confirm that the new Player identifies it, cancels safely and offers **Remove** before **Install**. Replace the file between display and confirmation and confirm it stays in place. Repeat with an unknown DLL of the same size. Check that the backups, saves and profile survive removal and that the current package still installs and uninstalls.

## Write short release notes

Use English only. Start with the Player ZIP and supported game build. List up to three changes players will notice. Link to the English guide at the distribution commit and the matching source commit. The release title already identifies the version.

Keep the introduction, setup, removal instructions, troubleshooting and translations in the guides. Keep hash values in `SHA256SUMS.txt` and detailed test results in the review record.

## Stage without publishing

1. Review all five Player guides, the language links, the release template and support links. Check the interface labels against the packaged English and Portuguese instructions. Keep the repository free of binary commits.
2. Confirm the destination and visibility. Create a **draft** marked **Pre-release** for an alpha. Fill in the [notes](RELEASE-TEMPLATE.md) using the actual build. Do not create a public release while testing.
3. Attach the Player ZIP, matching source ZIP and checksum file. Download the draft assets through an authenticated session, compare all bytes and recheck both hashes. Confirm the release remains a draft.
4. Record what passed, what was tested on an earlier build and what remains unverified. Do not reuse a previous build’s results as evidence of the new one.

## Publish after review

Confirm distribution permissions, the final release audience and Marco’s approval before publishing or changing visibility. Review the history and repository access, including any workflows. Verify the intended default branch and release tag protections.

After publication, check the Player link, source link and downloaded hashes as a member of the intended audience. Update availability on the site and in announcements only after the links work. If an archive needs replacing, publish a separately identified revision with updated checksums and explain the change.
