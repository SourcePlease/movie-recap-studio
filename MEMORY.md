# Movie Recap Studio — Project Memory & Status

> **Last Updated:** 2026-11-30  
> **Website Repo:** `https://github.com/trykamran/movie-recap-studio` (`main` branch)  
> **Native App Workspace:** `E:\Projects\Automation & Tools\SceneCutter` (Tauri v2 + React + Rust — Desktop & Mobile)

---

## 1. Architecture Decision
- **Web Studio Removed:** Browser-based video editing (`studio.html`) was removed because native processing on Desktop & Mobile is faster, offline-capable, and avoids browser CORS/memory limits.
- **Website Role (`https://movieexplain.vercel.app`):** Strictly serves as the official Apple-style showcase & download landing page (`website/index.html`) for the Desktop (`.exe` / `.zip`) and Mobile (`.apk`) applications.
- **Core App (`SceneCutter`):** Native Tauri v2 + React + Rust app handling Desktop (Windows/macOS/Linux) and Mobile (Android) with platform-specific FFmpeg, one-time AI API Key onboarding, SRT analysis, script generation, voiceover sync, and timestamp cutting.

---

## 2. Live Website Status
- **Live URL:** `https://movieexplain.vercel.app` (`website/index.html`)
- **Features:** Responsive frosted-glass navbar (3-line mobile menu), Light/Dark theme toggle, 5-step workflow cards, 3 download cards (`.exe`, `.apk`, `.zip`).
