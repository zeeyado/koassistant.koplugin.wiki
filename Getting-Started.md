# Getting Started

Get KOAssistant working in about 5 minutes.

## 1. Install

Download `koassistant.koplugin.zip` from the latest [Release](https://github.com/zeeyado/koassistant.koplugin/releases/latest) (under Assets).

Extract it to your KOReader plugins folder:

| Platform | Path |
|----------|------|
| Kobo | `/mnt/onboard/.adds/koreader/plugins/` |
| Kindle | `koreader/plugins/` (the koreader folder at the USB drive root, i.e. `/mnt/us/koreader/plugins/`) |
| Android | `/sdcard/koreader/plugins/` |
| macOS | `~/Library/Application Support/koreader/plugins/` |
| Linux | `~/.config/koreader/plugins/` |

Make sure the folder is named exactly `koassistant.koplugin` (no `-main` suffix). The structure should be `koreader/plugins/koassistant.koplugin/main.lua`.

> After this one-time install, KOAssistant updates itself — you'll see release notes with an "Update Now" button when new versions are available.

You can also install via the [App Store plugin](https://github.com/omer-faruq/appstore.koplugin) if you prefer.

## 2. Get an API Key

You need an API key from at least one AI provider. Some options:

| Provider | Free tier? | Where to get a key |
|----------|-----------|-------------------|
| Gemini | Yes (Flash models) | [aistudio.google.com](https://aistudio.google.com/) |
| Groq | Yes | [console.groq.com](https://console.groq.com/) |
| Ollama | Free (local) | [ollama.com](https://ollama.com/) — runs on your computer |
| Anthropic | No (pay per use) | [console.anthropic.com](https://console.anthropic.com/) |
| OpenAI | No (pay per use) | [platform.openai.com](https://platform.openai.com/) |
| OpenAI Subscription | Uses your ChatGPT plan, no key | Connect from **API Keys & Auth → OpenAI Subscription** |

There are 29 built-in providers total — see the [README](https://github.com/zeeyado/koassistant.koplugin#supported-providers--settings) for the full list.

## 3. Add Your Key and Restart

1. Restart KOReader after installing the plugin
2. Go to **Tools → Page 2 → KOAssistant → API Keys & Auth**
3. Tap a provider and paste your key
4. The Setup Wizard will walk you through language, emoji, and gesture setup

## 4. Try It Out

**Highlight something** in a book → in the highlight popup, tap a KOAssistant action like **Explain (KOA)** or **Translate (KOA)**.

That's it — you're up and running.

## What Next?

- **Set up gestures** for quick access — the Setup Wizard offers to do this, or see [[Getting Started#quick-access]] below
- **Configure privacy settings** if you want features that use your highlights, annotations, or book text — see the [Privacy & Data section of the README](https://github.com/zeeyado/koassistant.koplugin#privacy--data)
- **Explore X-Ray** to generate a browsable reference guide for your book — see [[Using X-Ray]]

## Quick Access

For the best experience, set up the two quick-access panels:

1. **In the file browser**: gear → Taps and gestures → Gesture manager → pick a gesture (e.g., tap bottom-right corner) → select **KOAssistant: Quick Settings**
2. **In reader mode** (open any book): same path, pick the **same gesture** → select **KOAssistant: Quick Actions**

KOAssistant also has its own **Settings → Menus & Buttons → Gestures → Shortcuts** screen, which lists every KOAssistant action with whatever gesture it currently has and lets you assign or clear them from one place. Changes there apply immediately, no restart.

Now the same tap gives you a settings panel in the file browser and an actions panel while reading.

> **Tip:** The Setup Wizard offers to set this up automatically. If you skipped it, you can re-run it from Settings → Backup & Reset → Re-run Setup Wizard.
