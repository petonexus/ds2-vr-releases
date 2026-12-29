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

## Stage without publishing

1. Review the English and Portuguese guides, release template and support links. Keep the repository free of binary commits.
2. Confirm the destination and visibility. Create a **draft** marked **Pre-release** for an alpha. Fill in the [notes](RELEASE-TEMPLATE.md) using the actual build. Do not create a public release while testing.
3. Attach the Player ZIP, matching source ZIP and checksum file. Download the draft assets through an authenticated session, compare all bytes and recheck both hashes. Confirm the release remains a draft.
4. Record what passed, what was tested on an earlier build and what remains unverified. Do not reuse a previous build’s results as evidence of the new one.

## Publish after review

Confirm distribution permissions, the final release audience and Marco’s approval before publishing or changing visibility. Review the history and repository access, including any workflows. Verify the intended default branch and release tag protections.

After publication, check the Player link, source link and downloaded hashes as a member of the intended audience. Update availability on the site and in announcements only after the links work. If an archive needs replacing, publish a separately identified revision with updated checksums and explain the change.
