# Mojo-FFmpeg

### Experimental Pojav Legacy launcher modification with Mojo FFmpeg integration

Mojo-FFmpeg is an independent community project that combines a Mojo
FFmpeg Android plugin build with a modified Pojav Legacy launcher build.

The project is intended to make the launcher recognize the FFmpeg plugin
under the Android package ID `git.mojo.ffmpeg` and to support testing
FFmpeg-based video rendering workflows, including Replay Mod rendering,
on Android.

> **Project status: Experimental.** A successful APK build does not
> guarantee that FFmpeg detection or Replay Mod rendering will work on
> every device. Runtime testing is required.

## Project overview

This repository contains build automation and project files for two
related Android components:

1.  **Mojo FFmpeg Plugin** --- an Android plugin package using the
    package ID `git.mojo.ffmpeg`, with native FFmpeg libraries included
    for supported Android ABIs.
2.  **Modified Pojav Legacy Launcher** --- a separately built launcher
    based on a specific PojavLauncher source revision, with Android
    package visibility adjusted so the launcher can discover the Mojo
    FFmpeg plugin.

## Main changes

-   Uses `git.mojo.ffmpeg` as the Mojo FFmpeg plugin package ID.
-   Adds the plugin package to the launcher's Android package-visibility
    declarations.
-   Checks that the selected launcher source contains the expected
    FFmpeg plugin lookup ID before applying the build patch.
-   Builds Android debug APKs through GitHub Actions.
-   Produces downloadable build artifacts for testing.

## Supported native library folders

The plugin project includes native-library folders for these Android
ABIs:

-   `arm64-v8a`
-   `armeabi-v7a`
-   `x86`
-   `x86_64`

The presence of libraries for an ABI does not by itself guarantee
compatibility with every device or Android version.

## Build workflows

GitHub Actions is used to automate the builds.

  --------------------------------------------------------------------------------
  Workflow                                     Purpose
  -------------------------------------------- -----------------------------------
  `.github/workflows/build-debug.yml`          Builds the Mojo FFmpeg plugin debug
                                               APK.

  `.github/workflows/build-firefly-mojo.yml`   Builds the modified Pojav Legacy
                                               launcher APK.
  --------------------------------------------------------------------------------

After a workflow completes, open its run in **GitHub → Actions** and
look under **Artifacts** to download the generated ZIP archive.

Artifact names used by the workflows include:

-   `mojo-ffmpeg-plugin-debug`
-   `pojav-legacy-mojo-ffmpeg-debug`

The launcher workflow checks out the PojavLauncher source at revision:

`917a02655d8e9e6a33ea2093f41767d883107711`

## Installation and testing

For a test installation:

1.  Download the Mojo FFmpeg plugin artifact and extract the APK.
2.  Download the modified Pojav Legacy launcher artifact and extract the
    APK.
3.  Install the plugin and the modified launcher.
4.  Open the modified launcher and test whether it detects the plugin.
5.  Test Replay Mod rendering with a short recording.

Back up Minecraft worlds, launcher settings, mods, and replay recordings
before testing. The modified launcher may use a different Android
application ID and therefore may not automatically share data with an
existing launcher installation.

## What is not guaranteed

This project is experimental. The following still require verification
on the target device:

-   Successful plugin discovery by the launcher.
-   Successful loading of the native FFmpeg libraries.
-   Correct FFmpeg path configuration in the Minecraft runtime.
-   Successful Replay Mod video rendering and output-file creation.
-   Compatibility across different Android versions, devices, and CPU
    architectures.

A green GitHub Actions build only confirms that the configured build
steps completed; it does not prove that runtime rendering works.

## Credits and third-party software

This project builds on or references work from the following projects:

-   [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher)
-   [Replay Mod](https://www.replaymod.com/)

FFmpeg and any bundled native libraries remain subject to their
respective licenses. Original project names, trademarks, code, and
assets remain the property of their respective owners. Check the
applicable upstream licenses before redistributing builds or binaries.

This is an independent community modification. It is not an official
PojavLauncher or Replay Mod release and is not endorsed by their
original developers.

## Disclaimer

Provided for testing and educational purposes. Use at your own risk and
keep backups of your data. Report reproducible issues with your device
model, Android version, launcher build, plugin build, and relevant logs.
