<div align="center">

# Mojo Pojav

**Pojav Legacy with built-in FFmpeg**

[![Build](https://github.com/Ali3808h/Mojo-FFmpeg/actions/workflows/build-bundled-ffmpeg.yml/badge.svg?branch=feature/internal-plugin-manager)](https://github.com/Ali3808h/Mojo-FFmpeg/actions/workflows/build-bundled-ffmpeg.yml)
![Release](https://img.shields.io/github/v/release/Ali3808h/Mojo-FFmpeg)
![Downloads](https://img.shields.io/github/downloads/Ali3808h/Mojo-FFmpeg/total)
![Status](https://img.shields.io/badge/status-experimental-orange)

**[English](#english)** | **[العربية](#العربية)**

</div>

> [!IMPORTANT]
> This is **not** an official PojavLauncher release. It is an independent modification of [TeamPojavLauncher/PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher).
>
> هاي **مو** نسخة رسمية من PojavLauncher، وإنما تعديل مستقل.

---

## English

### Table of Contents

- [Introduction](#introduction)
- [Getting Mojo Pojav](#getting-mojo-pojav)
- [If rendering fails](#if-rendering-fails)
- [Building](#building)
- [Roadmap](#roadmap)
- [License and credits](#license-and-credits)

### Introduction

- A Minecraft: Java Edition launcher for Android with **FFmpeg built in**.
- Replay Mod needs FFmpeg to turn a recording into a video. No separate plugin app is needed here.
- The bundled copy is used first. The external `git.mojo.ffmpeg` plugin is the fallback.
- Fixed the "FFmpeg not found" dialog that appeared when FFmpeg *was* found.

### Getting Mojo Pojav

1. **Back up** your worlds and replay recordings.
2. Download `PojavLegacy-MojoFFmpeg-debug.apk` from the [latest release](https://github.com/Ali3808h/Mojo-FFmpeg/releases/latest) and install it.
3. Start a Minecraft instance with Replay Mod and render your video.

> [!WARNING]
> If Android refuses to install it over an existing launcher, do not uninstall the old one before saving your data.

### If rendering fails

- Make sure you opened **this** launcher, not your old one.
- The finished video is usually in the `replay_videos` folder of your game directory.
- Try a short clip at a lower resolution first.
- [Open an issue](https://github.com/Ali3808h/Mojo-FFmpeg/issues) with your phone model, Android version, Minecraft version and the launcher log (**Share logs** button).

### Building

Built with GitHub Actions using [`build-bundled-ffmpeg.yml`](.github/workflows/build-bundled-ffmpeg.yml).

| Part | Location |
|---|---|
| Launcher source | [PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher) at `917a02655d8e9e6a33ea2093f41767d883107711` |
| Our changes | [`patches/bundled-ffmpeg.patch`](patches/bundled-ffmpeg.patch) |
| Native libraries | `app/src/main/jniLibs/` |
| Standalone FFmpeg plugin | [`build-debug.yml`](.github/workflows/build-debug.yml) |

### Roadmap

- [x] Bundle FFmpeg inside the launcher
- [x] Replay Mod rendering (tested on one arm64 device)
- [ ] Test armeabi-v7a, x86 and x86_64
- [ ] Extensions screen
- [ ] Plugin manager
- [ ] Mesa / Zink management

### License and credits

- [PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher): GNU LGPLv3
- [MojoLauncher](https://github.com/MojoLauncher): the project PojavLauncher says it is based on
- [FFmpeg](https://ffmpeg.org/legal.html): LGPL or GPL, depending on how it was built
- [Replay Mod](https://www.replaymod.com/): used with this launcher, not included

Each component remains under its own license. Use at your own risk.

---

<div dir="rtl">

## العربية

### الفهرس

- [المقدمة](#المقدمة)
- [شلون تحصلها](#شلون-تحصلها)
- [إذا فشل التصدير](#إذا-فشل-التصدير)
- [البناء](#البناء)
- [الخطة](#الخطة)
- [الرخص والحقوق](#الرخص-والحقوق)

### المقدمة

- لانچر Minecraft: Java Edition لأندرويد مدمج بيه **FFmpeg**.
- مود Replay Mod يحتاج FFmpeg حتى يحول التسجيل إلى فيديو. هنا ما تحتاج تطبيق إضافة منفصل.
- يستخدم النسخة المدمجة أولاً، وإذا ماكو يرجع للإضافة الخارجية `git.mojo.ffmpeg`.
- صححنا رسالة "ماكو FFmpeg" اللي كانت تطلع وهو *موجود*.

### شلون تحصلها

1. **خذ نسخة احتياطية** من عوالمك ومقاطع الريبلي.
2. نزّل `PojavLegacy-MojoFFmpeg-debug.apk` من [آخر إصدار](https://github.com/Ali3808h/Mojo-FFmpeg/releases/latest) وثبّته.
3. شغّل نسخة Minecraft بيها Replay Mod وصدّر الفيديو.

> [!WARNING]
> إذا رفض أندرويد يثبت النسخة فوگ القديمة، لا تحذف القديمة قبل ما تحفظ بياناتك.

### إذا فشل التصدير

- تأكد أنك فاتح **هاي النسخة** من اللانچر، مو القديمة.
- الفيديو الجاهز عادةً يكون بمجلد `replay_videos` داخل مجلد اللعبة.
- جرب أول مرة مقطع قصير بدقة أقل.
- [افتح Issue](https://github.com/Ali3808h/Mojo-FFmpeg/issues) واكتب نوع تلفونك وإصدار أندرويد وإصدار Minecraft، وأرفق سجل اللانچر (زر **مشاركة السجلات**).

### البناء

ينبني بـ GitHub Actions عن طريق [`build-bundled-ffmpeg.yml`](.github/workflows/build-bundled-ffmpeg.yml).

| الجزء | المكان |
|---|---|
| سورس اللانچر | [PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher) عند `917a02655d8e9e6a33ea2093f41767d883107711` |
| تعديلاتنا | [`patches/bundled-ffmpeg.patch`](patches/bundled-ffmpeg.patch) |
| المكتبات الأصلية | `app/src/main/jniLibs/` |
| إضافة FFmpeg المنفصلة | [`build-debug.yml`](.github/workflows/build-debug.yml) |

### الخطة

- [x] دمج FFmpeg داخل اللانچر
- [x] تصدير Replay Mod (مجرب على جهاز arm64 واحد)
- [ ] تجربة armeabi-v7a و x86 و x86_64
- [ ] صفحة الإضافات
- [ ] مدير الإضافات
- [ ] إدارة Mesa / Zink

### الرخص والحقوق

- [PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher): رخصة GNU LGPLv3
- [MojoLauncher](https://github.com/MojoLauncher): المشروع اللي يگول PojavLauncher أنه مبني عليه
- [FFmpeg](https://ffmpeg.org/legal.html): رخصة LGPL أو GPL حسب طريقة بنائه
- [Replay Mod](https://www.replaymod.com/): يشتغل ويه اللانچر وما مضمن بيه

كل مشروع يبقى تحت رخصته. استخدمه على مسؤوليتك.

</div>
