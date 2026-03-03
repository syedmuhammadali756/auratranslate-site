# AuraTranslate AI — The First Roman Urdu Aware Translator 🇵🇰✨

**AuraTranslate AI** is a privacy-first browser extension designed specifically for the bilingual needs of South Asia. Unlike generic translators, AuraTranslate understands **Roman Urdu** (Urdu written in English script) and translates it into natural, professional English — and vice versa. Isse "kia scene hai" ka matlab pata hai.

> **📥 [Download ZIP (Manual Install)](https://syedmuhammadali756.github.io/auratranslate-site/AuraTranslate-v1.2.zip)** | **🌐 [Visit Website](https://syedmuhammadali756.github.io/auratranslate-site/)**
> *Note: Chrome security requires you to Unzip > Load Unpacked.*

## 🚀 Key Features

*   **Roman Urdu Native**: Trained to understand slang, shortcuts, and informal typing (e.g., "mujhe kal jana hai").
*   **4 Interactive Tones**:
    *   😎 **Casual**: For friends & social media.
    *   💼 **Boss**: Professional corporate English.
    *   🧒 **Junior**: Respectful & polite for elders.
    *   🧬 **Mix**: Natural bilingual code-switching.
*   **Privacy First**: No data collection. No history stored on servers. Your chats stay on your device.
*   **In-Place Translation**: Floating button appears in WhatsApp Web, Gmail, LinkedIn, etc. No copy-pasting required.

## 🛠️ How It Works

1.  **Type** in Roman Urdu or English in any text field (WhatsApp, Messenger, Email).
2.  **Click** the floating Aura icon.
3.  **Select** your desired tone.
4.  **Instant Translation** replaces your text or appends to it.

## 🔒 Privacy & Security

We take privacy seriously.
*   **Zero Persistence**: Translations are processed in real-time and immediately discarded.
*   **Local Storage**: History and settings are stored locally in your browser (`chrome.storage.local`).
*   **No Tracking**: No analytics, no user accounts, no email signups.


## 🚢 Deploy (Main Branch)

Agar aap chahte hain ke site **main branch par jaa kar auto-deploy** ho, ye setup use karein:

1. GitHub repo settings me jaa kar **Pages** ko "GitHub Actions" par set karein.
2. Is repo me workflow file `.github/workflows/deploy-pages.yml` already add ki gayi hai.
3. `main` par push hote hi website auto deploy ho jayegi.

### Recommended release flow

```bash
# 1) apni working branch se changes push karo
git push origin work

# 2) PR merge karo main me
# (GitHub UI se)

# 3) deploy status check
# GitHub -> Actions -> "Deploy static site to GitHub Pages"
```

Agar custom domain use karni ho to repo root me `CNAME` file add karein.

### PR me preview kaise dekhein

Agar PR me aapko live site par change nazar nahi aa raha, to ye expected ho sakta hai — live GitHub Pages sirf `main` se deploy hoti hai.

PR ke liye:
- GitHub Actions me `Site CI + GitHub Pages Deploy` run open karein.
- `site-preview` artifact download karke updated files verify karein.
- Merge ke baad `main` auto-deploy workflow live site update kar dega.


## 👨‍💻 Developer

Built with ❤️ by **Dr Web Jr.** specifically to bridge the language gap for millions of users.

---
*© 2026 AuraTranslate AI. All rights reserved.*
