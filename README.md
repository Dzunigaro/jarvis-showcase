# Jarvis: Local Autonomous Desktop Agent

A voice-first AI assistant that lives on my Windows PC. I talk, it acts: it controls the desktop, drives the browser, reads the screen, keeps my day on track and remembers what matters.

[![Jarvis teaser](media/poster.jpg)](media/teaser.mp4)

**[Watch the 20 s teaser](media/teaser.mp4)** · **[Watch the full walkthrough (2 min)](media/walkthrough.mp4)**

> This repo is a showcase. The source code is private for now. Happy to walk you through it live: [hire me on Upwork](https://www.upwork.com/freelancers/~01ed1ffc65a2adfed6).

---

## What it does

| | |
|---|---|
| **Voice** | Wake word ("Jarvis"), real-time speech-to-text, natural spoken replies in a cloned voice. Barge-in and follow-up turns without repeating the wake word. |
| **Desktop control** | Opens apps, switches and snaps windows, volume, media, clipboard, typing. Common commands run on a no-LLM fast path in well under a second. |
| **Browser agent** | Picks the right Chrome profile, searches, compares results, recommends one and plays it. Reuses the current tab when it makes sense. |
| **Screen vision** | "What's on my screen?" Reads the page through UI Automation + OCR + a vision model, and can click on things by description. |
| **Day tracking** | Calendar, habits, routines, to-dos and timers, by voice or from the HUD. Morning brief on unlock. |
| **Memory** | Works on top of my Obsidian vault: notes, project status, decisions, commitments. |
| **Agents** | Hands coding tasks to AI coding agents and reports back when the work is ready for review. |
| **HUD** | A React dashboard (desktop + phone) with a live orb, conversation log, tool calls and system telemetry. |

## Screens

| | |
|---|---|
| ![Picking a Chrome profile](media/stills/01.jpg) | ![Recommending a video](media/stills/02.jpg) |
| ![System volume by voice](media/stills/03.jpg) | ![Answering from memory](media/stills/04.jpg) |

## How it works

```mermaid
flowchart LR
  Mic[Mic] --> Wake[Wake word + VAD]
  Wake --> STT[Speech-to-text]
  STT --> Fast{Fast path?}
  Fast -- yes --> Skills[Desktop skills]
  Fast -- no --> Brain[Brain ladder: Gemini, Claude, Groq]
  Brain --> Tools[Tools: desktop, browser, vision, vault, calendar, agents]
  Tools --> Skills
  Skills --> TTS[Text-to-speech]
  Brain --> TTS
  TTS --> Speaker[Speaker]
  Brain --> HUD[HUD: desktop + phone]
```

- **Split architecture:** a headless Linux server (GPU) runs the brain, scheduler, memory and local models 24/7. The Windows laptop is a thin node that owns the mic, speakers and desktop control. They talk over a private Tailscale network.
- **Brain ladder:** each turn tries the cheapest capable model first and falls back automatically. No pay-as-you-go APIs.
- **Fast path:** deterministic regex skills handle common commands before any model is called.
- **Safety:** irreversible actions need explicit confirmation; content from the web or email can't trigger privileged tools in the same turn.

## Stack

Python 3.12 · Pipecat · openWakeWord · Silero VAD · Whisper (Groq + local faster-whisper) · Pocket-TTS · pywinauto / UI Automation · FastAPI + WebSocket · React + Vite · SQLite · Tailscale · Obsidian

---

Built by **Daniel Zuniga**, Full-Stack AI Developer · [GitHub](https://github.com/Dzunigaro) · [Upwork](https://www.upwork.com/freelancers/~01ed1ffc65a2adfed6)
