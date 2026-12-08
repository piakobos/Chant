# Schola Cantus

An offline Gregorian chant practice app for Windows and macOS. Follow GABC notation, see your singing pitch, record and replay a take, and practise solfege and musical memory. Includes a searchable library of 9,130 chants.

## Downloads

- [Download for Windows](https://media.githubusercontent.com/media/piakobos/Chant/main/release-assets/Schola%20Cantus%20Windows.zip): extract the complete folder and open `Schola Cantus.exe`. Windows 10/11, 64-bit, with Edge WebView2 Runtime. No Python installation needed.
- [Download for Mac](https://media.githubusercontent.com/media/piakobos/Chant/main/release-assets/Schola%20Cantus%20Mac.zip): extract, copy `Schola Cantus.app` to Applications, then open it. Apple Silicon and Intel runtimes included; macOS 13 or later. No Python installation needed.

The Mac app is unsigned and not notarized. This Mac package was assembled on Windows and has not been launch-tested on a Mac. Read the included Mac instructions for opening it and allowing microphone access.

Audio and imported chants stay on your computer. Export important recordings, traces, and GABC from inside the app. Included notation, library data, and sound assets retain their original licences and attribution; see the bundled `licenses` folder.

## Updating the downloads

The prepared downloads live in `release-assets` and are stored with Git LFS. The direct links above download the complete ZIPs.

The local `Update GitHub Apps.cmd` launcher in the parent Schola Cantus folder commits and pushes the prepared delivery files to [piakobos/Chant](https://github.com/piakobos/Chant). It also updates the existing Scriptorium and Lexicon delivery repositories.

Verification reports, checksums, source provenance, and previous delivery files remain in the master project's `Preserved history` folder. The extracted application folders and personal recordings are outside this repository. See `UPLOAD INSTRUCTIONS.txt`.

GitHub Releases are optional: to publish a tagged release, attach the same two ZIPs from `release-assets` to the new release.
