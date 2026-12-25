# 🎬 Mojo Pojav

**[English](#english)** | **[العربية](#العربية)**

### [⬇️ Download the latest APK / تحميل آخر إصدار](https://github.com/Ali3808h/Mojo-FFmpeg/releases/latest)

---

## English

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

[⬆️ Back to top](#-mojo-pojav) | [العربية](#العربية)

---

<div dir="rtl">

## العربية

نسخة معدلة من **Pojav Legacy** مدمج بيها **FFmpeg**، حتى تصدّر فيديوهات Replay Mod من تلفونك مباشرة.

### طريقة الاستخدام

1. **خذ نسخة احتياطية** من عوالمك ومقاطع الريبلي.
2. نزّل `PojavLegacy-MojoFFmpeg-debug.apk` من [آخر إصدار](https://github.com/Ali3808h/Mojo-FFmpeg/releases/latest) وثبّته.
3. شغّل نسخة Minecraft بيها Replay Mod وصدّر الفيديو.

> [!WARNING]
> إذا رفض أندرويد يثبت النسخة فوگ القديمة، لا تحذف القديمة قبل ما تحفظ بياناتك.

---

## ✨ شنو تغير

- 📦 مكتبات FFmpeg مدمجة داخل اللانچر
- 🔁 إذا النسخة المدمجة ماكو، يرجع للإضافة الخارجية `git.mojo.ffmpeg`
- 🐛 تصحيح رسالة "ماكو FFmpeg" اللي كانت تطلع وهو *موجود*

## 📊 الحالة

| الميزة | الوضع |
|---|---|
| تصدير Replay Mod (مجرب على جهاز arm64 واحد) | ✅ يشتغل |
| armeabi-v7a و x86 و x86_64 | ⚠️ مضمنة بس ما مجربة |
| صفحة الإضافات ومدير الإضافات | 🚧 بالخطة |
| إدارة Mesa / Zink | 🚧 بالخطة |

## 🔧 البناء

ينبني بـ GitHub Actions عن طريق [`build-bundled-ffmpeg.yml`](.github/workflows/build-bundled-ffmpeg.yml).

| الجزء | المكان |
|---|---|
| سورس اللانچر | [PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher) عند `917a02655d8e9e6a33ea2093f41767d883107711` |
| تعديلاتنا | [`patches/bundled-ffmpeg.patch`](patches/bundled-ffmpeg.patch) |
| المكتبات الأصلية | `app/src/main/jniLibs/` |
| إضافة FFmpeg المنفصلة | [`build-debug.yml`](.github/workflows/build-debug.yml) |

## 📜 الحقوق والرخص

شكراً لمشاريع [PojavLauncher](https://github.com/TeamPojavLauncher/PojavLauncher) و [FFmpeg](https://ffmpeg.org/) و [Replay Mod](https://www.replaymod.com/). كل مشروع يبقى تحت رخصته.

هذا تعديل مجتمعي مستقل، مو إصدار رسمي من أي واحد من هاي المشاريع. استخدمه على مسؤوليتك.

[⬆️ للأعلى](#-mojo-pojav) | [English](#english)

</div>
