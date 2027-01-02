<div align="center">
<!-- Replace the src below with your own icon when you have one -->
<img src="https://raw.githubusercontent.com/fleurdeur/Quire/refs/heads/main/quire-icon.png" width="140" height="140" alt="Quire icon" style="border-radius: 22%">

# Quire

<a href="README.md">
  <img src="https://img.shields.io/badge/%20English-6366f1?style=for-the-badge&labelColor=1e1e2e" alt="English" />
</a>

**A native, privacy-first reader for Medium and Substack.**  
*Kotlin, Compose Multiplatform, and Rust.*

<br />

<a href="#-what-it-does"><b>What it does</b></a> •
<a href="#-limits"><b>Limits</b></a> •
<a href="#-accounts"><b>Accounts</b></a> •
<a href="#-privacy"><b>Privacy</b></a> •
<a href="#-build"><b>Build</b></a> •
<a href="#-licenses"><b>Licenses</b></a>

<br />

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white&labelColor=1e1e2e" alt="Kotlin" />
<img src="https://img.shields.io/badge/Compose%20Multiplatform-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white&labelColor=1e1e2e" alt="Compose Multiplatform" />
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white&labelColor=1e1e2e" alt="Rust" />
<img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge&labelColor=1e1e2e" alt="License: MIT" />
<img src="https://img.shields.io/badge/Platform-Android%20%7C%20iOS-3ddc84?style=for-the-badge&logo=android&logoColor=white&labelColor=1e1e2e" alt="Platform" />

</div>

> [!NOTE]
> Quire is **not affiliated with or endorsed by Medium or Substack.**

---

## ✨ What it does

- **Read** Medium and Substack with full formatting, save for offline, highlight, add notes and export to Word.
- **Discover** with search suggestions, a learning “For you” feed, regions and interests.
- **Books**: import EPUB or download free Project Gutenberg books.
- **Music**: Audius, live radio, previews of popular songs and your own files, with lock-screen controls.
- **Photos**: Pinterest search, favorites, downloads and wallpaper.
- **Extras**: spider summaries, reading stats, Wrapped, backup and safe mode.
- **Customize**: themes (including glass and Rebel), feed designs, tabs and motion.

Importing files, downloads and background music are Android only.

---

## ⚠️ Limits

- Paid and member-only posts show only what your account can read.
- Photos and some Substack features rely on unofficial access and may stop working.
- Popular songs are 30-second previews.
- Comments use GitHub Issues and show your GitHub name.
- An app signed with a different key must be uninstalled first, which erases its data.

---

## 👤 Accounts

Quire needs **no account**. To read what your memberships include, use **Settings → Accounts** to sign in to Medium and Substack in your browser tab, then use **Open site** on a story. Signing in does **not** change what Quire downloads or saves.

---

## 🔗 Friend Links

If a writer or a Friend of Medium sends you a **Friend Link**, share it to Quire. Quire keeps the link’s access token when it fetches the story.

---

## 🔒 Privacy

- **No ads, analytics, or Quire server.** Signing in is optional.
- Searches are sent to the services used (Medium, Substack, Pinterest, Bing, Apple, Audius, Radio Browser, Gutendex). The app checks GitHub for updates.
- The app connects to the sites you follow or open, and to the hosts of their pictures. Those can see your **IP address**. Turn **Pictures** off to stop picture loading in the list.
- Feeds and pages are fetched over **HTTPS only**.
- Follows, saved stories, and reading places stay **on the device**. Android cloud backup is **off**.
- **Settings → Erase my data** removes follows, saved stories, and cached content.
- Permissions: **internet**, and **notifications** if you turn alerts on. Background work may add its own standard permissions.

---

## 🛠 Build

On GitHub, the [workflow](.github/workflows/build.yml) builds the APK. To check the code first, run `cargo test` in `core`.

Locally you need **JDK 17**, the **Android SDK and NDK**, **Rust**, **cargo-ndk**, and **Gradle 8.14.3**:

```bash
(cd core && cargo ndk -t arm64-v8a -t armeabi-v7a -t x86_64 -o ../app/src/androidMain/jniLibs build --release)
sh scripts/icons.sh
gradle :app:assembleRelease
```

> [!NOTE]
> **iOS** needs macOS. See [`.github/workflows/build.yml`](.github/workflows/build.yml); its IPA is **unsigned**.

---

## 📁 Code

| Path | Purpose |
|---|---|
| `core/` | Rust fetching and parsing |
| `app/src/commonMain/` | Shared screens and storage logic. `FeedView.kt` is the reusable feed view |
| `app/src/androidMain/`, `app/src/iosMain/`, `iosApp/` | Platform code |

---

## 📄 Licenses

Quire’s code is **MIT** (see [`LICENSE`](LICENSE)). Third-party parts keep their own licenses:

| Part | License |
|---|---|
| Kotlin, kotlinx, Compose Multiplatform, AndroidX, Coil, Ktor, Okio | Apache-2.0 |
| ureq, roxmltree, serde_json, chrono, jni | MIT or Apache-2.0 |
| scraper | ISC |
| selectors, cssparser (used by scraper) | MPL-2.0 |
| rustls, ring and certificate roots (used by ureq) | Various permissive and MPL/CDLA terms |
| Material Symbols | Apache-2.0 |
| DM Serif Display | SIL Open Font License 1.1 |

> [!NOTE]
> This lists the main parts, not every transitive dependency. **Stories and pictures belong to their authors.**

---

<div align="center">
<sub>Built with ❤️ using Kotlin, Compose Multiplatform, and Rust.</sub>
</div>
