# Jarvis

### A voice-first AI that runs my computer, my agents and itself

Jarvis is my personal AI system. I talk to it; it runs a team of AI agents, manages its own models and servers, helps me build hardware, uses my computer, keeps my day on track and learns from every day it works.

https://github.com/user-attachments/assets/30fbcb51-d81e-4879-9391-41f107bbd968

[What it does](#what-it-does) · [A real session](#a-real-session) · [Architecture](#architecture) · [Design choices](#design-choices-that-matter) · [About the builder](https://github.com/Dzunigaro)

> [!NOTE]
> This is a public case study: demos, UI and architecture. Jarvis is wired into my own machines, network and notes, so the source stays private. Happy to walk through it live: [Upwork](https://www.upwork.com/freelancers/~01ed1ffc65a2adfed6).

## What it does

### 🧑‍✈️ Runs a team of AI agents
- Named agents with real roles: a **lead** that plans and reviews, a **builder** that ships, a **QA** agent that checks the work.
- A **War Room** with group channels and direct messages, so I can follow and steer the work.
- Relays my voice into Claude Code conversations on **separate accounts and profiles** (personal and work stay apart), and reads the answers back.
- A **night queue**: tasks I hand it in the evening run while I sleep, with results waiting in the morning.

### ⚙️ Manages itself
- Switches its own models and changes its own settings by voice, **without restarting**.
- Watches its servers, GPU and services, and can restart a service or hand itself from the server to the laptop (solo mode) when needed.
- Updates its own apps over the private network, and never restarts in the middle of real work.

### 🛠️ Builds hardware with me
- A **Workshop** for hardware projects: parametric CAD models (CadQuery) that rebuild when I change a value, the parts list (BOM), wiring and firmware.
- Walks me through each build step by voice, and an ESP32 robot's eyes mirror Jarvis's state.

### 🖥️ Uses the computer
- Apps and windows: open, switch, snap, volume, media, typing. Common commands run on a **deterministic fast path**, no model involved.
- The browser: picks the right Chrome profile, searches, compares results, recommends one and plays it.
- Reads the screen (UI Automation + OCR + vision) and clicks things by description, with its own on-screen pointer.

### 🧠 Learns and remembers
- A **nightly learning review** of the day's turns: what worked, what didn't, what to change.
- Collects and labels its own wake-word data, to train a custom wake model.
- Writes decisions, commitments and "where we left off" back to my Obsidian vault, and answers from it later.

### 📅 Keeps the day on track
- Calendar, habits, routines, to-dos, timers and alarms (with a dawn screen), by voice or from the HUD.
- A short morning brief when I unlock the PC; proactive nudges with quiet hours and do-not-disturb.

### 🎙️ Voice and HUD
- Wake word, interruptions mid-reply, follow-ups without repeating the wake word, and replies in a cloned voice.
- A React HUD on desktop plus an Android app: the live orb, the conversation, tool calls as they fire, and system telemetry.

## Real turns, from the logs

```text
"Set the volume to 30."
  fast path (no model) -> volume_set -> "Volume 30."                          73 ms

"Can you open Chrome?"
  fast path (no model) -> open_app -> "Opening Chrome."                      246 ms

"Search for Brazilian funk and take a look at which video would fit for focus."
  brain ladder -> open_url -> read the results -> spoken recommendation      ~23 s
```

Predictable commands never touch a model. Anything that needs judgment goes to the brain ladder with tools.

## A real session

Part 1 is a real recording of one session: voice to Chrome, a recommendation, playback, volume, reading the screen and answering from memory (waits sped up 3x). Part 2 goes inside the HUD with demo data: the agent team, self-management, the Workshop and the day view.

https://github.com/user-attachments/assets/3a857bce-29b1-4e33-b1c0-e5584ba37aea

## Architecture

```mermaid
flowchart LR
  subgraph W["Windows laptop (senses and hands)"]
    Mic[Microphone] --> Wake[Wake word + VAD]
    Desktop[Desktop, apps and browser]
    Speaker[Speakers]
  end

  subgraph L["Linux GPU server (always on)"]
    STT[Speech-to-text]
    Router{Fast path?}
    Brain[Brain ladder<br/>Gemini, Claude, Groq]
    Agents[Agent team + night queue]
    Memory[(Obsidian vault + SQLite)]
    TTS[Text-to-speech]
    HUD[React HUD over WebSocket]
  end

  Wake -->|Tailscale| STT
  STT --> Router
  Router -->|predictable| Desktop
  Router -->|needs judgment| Brain
  Brain <--> Memory
  Brain <--> Agents
  Brain -->|tool calls| Desktop
  Desktop -->|UI and screen feedback| Brain
  Router --> TTS
  Brain --> TTS
  TTS --> Speaker
  Brain --> HUD
```

| Machine | Role | What runs there |
|---|---|---|
| **Linux GPU server** | Brain, agents and memory, 24/7 | Model routing, agent team, scheduler, memory, local speech and vision models, the HUD server |
| **Windows laptop** | Senses and hands | Mic and speakers, wake word, UI Automation, Chrome control, screen capture |
| **Phone / tablet** | Window into it | The same HUD, live, over a private Tailscale network |

## Design choices that matter

- **Route before reasoning.** "Turn the volume down" should feel instant, not agentic. Deterministic skills catch common commands before any model is called.
- **A model ladder, not one model.** Each turn tries the cheapest capable model first and falls back automatically. No pay-as-you-go APIs.
- **Agents with roles, not one big agent.** Planning, building and checking are separate jobs with separate agents, and I review before anything merges.
- **Untrusted content can't pull the trigger.** Irreversible actions need explicit confirmation, and text read from a web page or an email can't invoke privileged tools in the same turn.
- **It never pulls the rug out.** Settings change live, and code reloads wait until running work finishes.
- **Memory is retrieval, not a long transcript.** Jarvis works from durable notes and decisions instead of hoping one chat remembers everything.

## Screens

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="media/stills/01.jpg" alt="Jarvis picking a Chrome profile">
      <p align="center"><b>Picking the right Chrome profile</b><br><sub>The HUD logs each tool call while Chrome opens on the right profile.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="media/stills/02.jpg" alt="Jarvis recommending a video">
      <p align="center"><b>Search, compare, recommend</b><br><sub>Instead of dumping links, it picks one, says why, and plays it.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="media/stills/03.jpg" alt="System volume by voice">
      <p align="center"><b>OS control by voice</b><br><sub>Volume, media and windows run on the fast path.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="media/stills/04.jpg" alt="Answering from memory">
      <p align="center"><b>Answering from memory</b><br><sub>Context comes from the Obsidian vault, not the chat history.</sub></p>
    </td>
  </tr>
</table>

## Stack

| Layer | Tools |
|---|---|
| Voice | Pipecat · openWakeWord · Silero VAD · Whisper (Groq + local faster-whisper) · Pocket-TTS |
| Agents and brain | Python 3.12 · Claude, Gemini, Groq · tool use · Claude Code agents |
| Computer use | pywinauto · Windows UI Automation · OCR · vision models |
| Workshop | CadQuery · PlatformIO · ESP32 |
| Product | FastAPI · WebSocket · React · Vite · Android (Capacitor) |
| Data and memory | SQLite · Obsidian |
| Infrastructure | Linux GPU server · Windows node · Tailscale · systemd |

## Build something like this

I build AI agents, voice interfaces, automations and the full-stack products around them.

**[Work with me on Upwork](https://www.upwork.com/freelancers/~01ed1ffc65a2adfed6)**
