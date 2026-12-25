# 🎬 Mojo Pojav

**English** | [العربية](README.ar.md)

### [⬇️ Download the latest APK](https://github.com/Ali3808h/Mojo-FFmpeg/releases/latest)

---

A modified **Pojav Legacy** launcher with **FFmpeg built in**, so you can render Replay Mod videos directly on your phone.

### How to use

1. **Back up** your worlds and replay recordings.
2. Download `PojavLegacy-MojoFFmpeg-debug.apk` from the [latest release](https://github.com/Ali3808h/Mojo-FFmpeg/releases/latest) and install it.
3. Start a Minecraft instance with Replay Mod and render your video.

> [!WARNING]
> If Android refuses to install it over an existing launcher, do not uninstall the old one before saving your data.

---

## ✨ What changed

- 📦 FFmpeg libraries are bundled inside the launcher
- 🔁 Falls back to the external `git.mojo.ffmpeg` plugin if the bundled copy is missing
- 🐛 Fixed the "FFmpeg not found" dialog that appeared when FFmpeg *was* found

## 📊 Status

| Feature | State |
|---|---|
| Replay Mod rendering (tested on one arm64 device) | ✅ Works |
| armeabi-v7a, x86, x86_64 | ⚠️ Included, untested |
| Extensions screen and plugin manager | 🚧 Planned |
| Mesa / Zink management | 🚧 Planned |

## 🔧 Build

Built with GitHub Actions using [`build-bundled-ffmpeg.yml`](.github/workflows/build-bundled-ffmpeg.yml).

| Part | Location |
|---|---|
| Launcher source | [PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher) at `917a02655d8e9e6a33ea2093f41767d883107711` |
| Our changes | [`patches/bundled-ffmpeg.patch`](patches/bundled-ffmpeg.patch) |
| Native libraries | `app/src/main/jniLibs/` |
| Standalone FFmpeg plugin | [`build-debug.yml`](.github/workflows/build-debug.yml) |

## 📜 Credits and licenses

Thanks to [PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher), [FFmpeg](https://ffmpeg.org/) and [Replay Mod](https://www.replaymod.com/). Each remains under its own license.

This is an independent community modification, not an official release of any of these projects. Use at your own risk.
