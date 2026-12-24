Mojo FFmpeg Plugin - GitHub Actions build bundle

Package ID: git.mojo.ffmpeg
Visible label: Mojo FFmpeg Plugin
Version name: 1.1-mojo
Compile/target SDK: 34

The native .so libraries are prebuilt libraries copied from the user-supplied FFmpeg_plugin.apk for these Android ABIs: arm64-v8a, armeabi-v7a, x86, x86_64. This build does not rebuild FFmpeg and does not require Android NDK.

GitHub Actions build:
1. Upload/extract this project into the root of the Mojo-FFmpeg repository.
2. Ensure the default branch is main or master.
3. The workflow .github/workflows/build-debug.yml runs on push; it can also be started from the Actions tab using Run workflow.
4. Download the artifact named mojo-ffmpeg-plugin-debug from a completed run.

Important compatibility note:
The supplied Firefly/Pojav Legacy source expects package ID git.mojo.ffmpeg in LibraryPlugin.ID_FFMPEG_PLUGIN, but its AndroidManifest.xml currently lists net.kdt.pojavlaunch.ffmpeg under <queries>. Android 11+ package visibility can prevent it discovering git.mojo.ffmpeg until the launcher is rebuilt with <package android:name="git.mojo.ffmpeg"/> added under <queries>. The plugin APK alone does not modify the launcher's manifest.

The APK will be signed with an automatically generated GitHub debug key. Since the application ID is different from the old plugin, it can be installed side-by-side for testing. Do not uninstall the original plugin or the launcher until the entire integration is verified.
