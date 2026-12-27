<div align="center">
<!-- Replace the src below with your own icon when you have one -->
<img src="https://raw.githubusercontent.com/fleurdeur/Quire/refs/heads/main/quire-icon.png" width="140" height="140" alt="Quire icon" style="border-radius: 22%">

# Quire

<a href="README.md">
  <img src="https://img.shields.io/badge/%20English-6366f1?style=for-the-badge&labelColor=1e1e2e" alt="English" />
</a>

**A native, privacy-first reader for Medium and Substack.**  
*Kotlin, Compose Multiplatform, and Rust. No WebView.*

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

- **Follow** writers, tags, publications, and Substack addresses—or pick interests, languages, and regions.
- **Read** inside the app, with bold, italics, links, lists, quotes, code, and pictures.
- **Peek** by holding a story. **Save**, share, search, sort, and filter.
- **Open links**: share a story link to Quire. On Android, you can also allow it under *App info → Open by default*.
- **Offline**: stories you have are kept on the device. Saved ones stay even if you unfollow.
- **Customize**: theme, color, list style, pictures, text size, line spacing, justify, serif.
- **Alerts** for new stories, if you turn them on.

---

## ⚠️ Limits

> [!WARNING]
> **Member-only and paid posts** show only what the site gives a signed-out reader. Quire does **not** bypass paywalls or bot checks.

> [!IMPORTANT]
> **Some sites block apps.** **Open site** shows the page in your browser’s in-app tab, where you can pass a check or sign in yourself. Quire cannot read that tab, and pages viewed there are **not** saved offline.

- Feeds list **recent posts only**. There is no search across all of Medium or Substack.
- Background refresh is about **hourly on Android**. iOS chooses its own timing.
- **Spanish and Hindi** cover only some labels.
- Updating from a build signed with a **different key** means uninstalling first, which **erases your data**.

---

## 👤 Accounts

Quire needs **no account**. To read what your memberships include, use **Settings → Accounts** to sign in to Medium and Substack in your browser tab, then use **Open site** on a story. Signing in does **not** change what Quire downloads or saves.

---

## 🔗 Friend Links

If a writer or a Friend of Medium sends you a **Friend Link**, share it to Quire. Quire keeps the link’s access token when it fetches the story.

---

## 🔒 Privacy

- **No account, ads, analytics, or Quire server.**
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
