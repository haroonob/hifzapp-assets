# Hifz — Quran Memorization Companion

A cross-platform (Android & iPhone) Quran **memorization** app built with Flutter.
Track your hifz, schedule revision with spaced repetition, read the Quran in an
authentic page-accurate Mushaf, and test your memory with recite-along modes —
all stored **on your device**, no account required.

<p align="center">
  <img src="media/demo.gif" alt="Hifz app walkthrough" width="300"/>
</p>

> This repository hosts the app's **release APKs**, **screenshots/demo**, and the
> on-demand **Mushaf data packs** (see [`taj/`](taj/)) that the app downloads at runtime.

---

## ✨ Features

- **Two authentic Mushaf page layouts** (selectable, download on demand):
  - **King Fahd 15-line (Madinah)** — Uthmani, per-page QCF glyph fonts.
  - **Taj Indo-Pak 16-line** — Indo-Pak Nastaʿleeq, with surah headers & ruku-aware layout.
- **Nazra & Hifz on the same Mushaf page** — one switch on the page: **Nazra**
  shows the text to read along; **Hifz** hides the ayahs in place while keeping the
  exact page layout — tap any line (or recite) to reveal it. Memorize by the page, as in a real Mushaf.
- **Three recite modes** — **Test** (hidden words, reveal to check), **Hifz**
  (recite from memory, reveals as you go), **Nazra** (read along with mistake tracking).
- **Voice recite-along** — follows your recitation word-by-word (Tarteel-style).
- **Spaced-repetition revision** — Sabaq / Sabqi / Manzil with a Leitner schedule.
- **Cross-surah sessions** — pick a range (from ayah → to ayah) and memorize in one flow.
- **Progress, streaks & stats** — daily goals, 7-day activity, weak-ayah review list.
- **Downloadable scripts & reciters** — Uthmani / Indo-Pak fonts and multiple reciters, fetched on demand to keep the install small.
- **Audio playback** — multiple renowned reciters with per-ayah karaoke highlight.
- **100% on-device storage** — your progress never leaves your phone. No login.

---

## 📱 Download (Android)

| Device | APK |
|--------|-----|
| Most phones (64-bit, arm64) | [hifzapp-v1.0.0-arm64-v8a.apk](https://github.com/haroonob/hifzapp-assets/raw/main/app/hifzapp-v1.0.0-arm64-v8a.apk) |
| Older 32-bit phones (armeabi-v7a) | [hifzapp-v1.0.0-armeabi-v7a.apk](https://github.com/haroonob/hifzapp-assets/raw/main/app/hifzapp-v1.0.0-armeabi-v7a.apk) |

On your phone, open the link, allow "install from unknown sources", and install.

---

## 📸 Screenshots

| Dashboard | Surah list | Reader |
|:--:|:--:|:--:|
| ![](media/screenshots/01-dashboard.png) | ![](media/screenshots/02-surah-list.png) | ![](media/screenshots/03-reader.png) |

| King Fahd 15-line | Taj Indo-Pak 16-line | Memorize modes |
|:--:|:--:|:--:|
| ![](media/screenshots/04-mushaf-kingfahd.png) | ![](media/screenshots/05-mushaf-taj.png) | ![](media/screenshots/08-memorize-modes.png) |

| Hifz mode — ayahs hidden | Hifz mode — tap to reveal | Stats |
|:--:|:--:|:--:|
| ![](media/screenshots/06-hifz-hidden.png) | ![](media/screenshots/07-hifz-revealed.png) | ![](media/screenshots/09-stats.png) |

---

## 🛠️ Built with

Flutter · Dart · Provider · just_audio · speech_to_text · fl_chart ·
flutter_local_notifications · sqflite · shared_preferences.

**Quran data & scripts:** [alquran.cloud](https://alquran.cloud) and
[quran.com API](https://api.quran.com) (text, audio, QCF layout & fonts),
[Quranic Universal Library (QUL)](https://qul.tarteel.ai) (Taj Indo-Pak 16-line
layout & Nastaʿleeq script). All Quran text is used for worship and study.

---

## 🔒 Privacy

All memorization progress, stats and settings are stored **only on your device**.
The app has no account system and collects no personal data. Quran text, audio and
Mushaf data are fetched from public sources and cached locally.

---

## 📄 License

Open-source and free, under the [MIT License](LICENSE). Bundled Quran text, audio,
fonts and Mushaf layout data are third-party content and retain their own terms —
see the LICENSE file.

<p align="center"><sub>Powered by <a href="https://codenexr.com/">Codenexr</a></sub></p>
