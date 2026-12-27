# Victor Kuznetsov

Engineer and builder in the SF Bay Area. Most of my open-source work is around AI media provenance, local models, and small native tools for Mac and iPhone.

Website: [wiltodelta.com](https://wiltodelta.com) · Hosted watermark tools: [raiw.cc](https://raiw.cc) · Models and demos: [Hugging Face](https://huggingface.co/wiltodelta)

## AI media provenance and local models

| Project | What it does | Install / Demo |
| --- | --- | --- |
| [**remove-ai-watermarks**](https://github.com/wiltodelta/remove-ai-watermarks) | Python CLI, library, MCP server, and agent skill to inspect provenance (C2PA, EXIF, XMP, IPTC, TC260) and remove visible/invisible AI marks across images, video, audio, and text | `pip install remove-ai-watermarks` · [raiw.cc](https://raiw.cc) |
| [**raiw-source-classify**](https://github.com/wiltodelta/raiw-source-classify) | 61 MB Apache-2.0 CPU classifier estimating likely AI image generator across 10 provider families with abstention on real photos | `pip install raiw-source-classify` · [HF Space](https://huggingface.co/spaces/wiltodelta/ai-image-detector) · [20-detector leaderboard](https://huggingface.co/spaces/wiltodelta/ai-image-detector-leaderboard) |
| [**ai-text-humanizer**](https://github.com/wiltodelta/ai-text-humanizer) | Apache-2.0 Gemma-4 (12B / 4B) local text rewriter across 9 languages trained to preserve exact numbers and facts | `ollama run wiltodelta/ai-text-humanizer` · [HF Space](https://huggingface.co/spaces/wiltodelta/ai-text-humanizer) · [Leaderboard](https://huggingface.co/spaces/wiltodelta/ai-text-humanizer-leaderboard) |
| [**ComfyUI-remove-ai-watermarks**](https://github.com/wiltodelta/ComfyUI-remove-ai-watermarks) | ComfyUI custom nodes for AI image detection, provenance checks, and watermark removal | [ComfyUI Registry](https://registry.comfy.org/nodes/remove-ai-watermarks) |

## Mac, iPhone, and Home Assistant apps

| Project | Platform | What it does |
| --- | --- | --- |
| [**Translate Like Me**](https://github.com/wiltodelta/translate-like-me) | macOS | Menu-bar translator and local offline dictation (`brew install --cask wiltodelta/tap/translate-like-me`, [App Store](https://apps.apple.com/us/app/id6836458723)) |
| [**Watch Me Sleep**](https://github.com/wiltodelta/watch-me-sleep) | macOS | Sleep timer that pauses playback and sleeps your Mac, with optional eyes-closed detection (`brew install --cask wiltodelta/tap/watch-me-sleep`) |
| [**Rota**](https://github.com/wiltodelta/rota) | macOS | Native menu-bar scheduler and MCP server for running Claude Code, Codex, Antigravity, Pi, and Grok Build routines (`brew install --cask wiltodelta/tap/rota`) |
| [**Foldertone**](https://github.com/wiltodelta/foldertone) / [**Folderframe**](https://github.com/wiltodelta/folderframe) | iOS | Folder-first offline audio and video players on iPhone ([Foldertone](https://apps.apple.com/us/app/id6835675011), [Folderframe](https://apps.apple.com/us/app/id6846177929)) |
| [**SugarTV Card**](https://github.com/wiltodelta/homeassistant-sugartv-card) | Home Assistant | Fullscreen CGM glucose dashboard card in HACS Default |
| [**genealogy-research-skill**](https://github.com/wiltodelta/genealogy-research-skill) | Agent skill + CLI | Archival and genetic genealogy toolkit for ex-USSR, Eastern Europe, and diaspora sources |

Homebrew tap for all macOS apps and CLI: [`wiltodelta/homebrew-tap`](https://github.com/wiltodelta/homebrew-tap).

Find me on [LinkedIn](https://linkedin.com/in/wiltodelta), [X](https://x.com/wiltodelta), and [Threads](https://www.threads.com/@wiltodelta).
