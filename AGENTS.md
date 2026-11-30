# Agent Rules & Guidelines — Movie Recap Studio

## 1. Communication & Language
- **Roman Urdu / English Only:** Reply strictly in Roman Urdu (Latin script) when the user speaks Urdu/Hindi, or English when the user speaks English. Never use Arabic/Urdu or Devanagari script.

## 2. Architecture & Product Scope
- **Native Desktop & Mobile Only (`SceneCutter`):** Do NOT build browser-based Web Studio editors. All video processing, SRT analysis, AI scripting, and voice synchronization happen inside the native Tauri Desktop & Mobile app (`E:\Projects\Automation & Tools\SceneCutter`).
- **Platform-Specific FFmpeg:** On first launch, the app checks/installs the platform-specific FFmpeg binary (Windows/PC vs Android/Mobile).
- **One-Time AI API Key Setup:** On first launch (after FFmpeg check), show a one-time API key modal (OpenRouter / Gemini / OpenAI / Custom URL) so the user never needs external skills or cloud portals.
- **All-In-One In-App Pipeline:** User uploads `.SRT` ➔ AI generates script ➔ User uploads voiceover ➔ App syncs scene durations ➔ Cuts & exports final video locally with FFmpeg.

## 3. Website (`website/index.html`)
- Keep `website/index.html` purely as the clean showcase and download portal for `.exe`, `.apk`, and `.zip` builds.
