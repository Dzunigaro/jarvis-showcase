# Jarvis

### A voice-first, local autonomous desktop agent

Jarvis turns spoken intent into visible work on my computer. It controls the desktop, drives the browser, reads the screen, keeps track of my day, pulls context from long-term memory and hands coding tasks to AI agents.

https://github.com/user-attachments/assets/16b4cf62-1638-421b-9e94-96fca62ffc0b

[Full walkthrough](#full-walkthrough) · [Architecture](#architecture) · [Design choices](#design-choices-that-matter) · [About the builder](https://github.com/Dzunigaro)

> [!NOTE]
> This is a public case study: demos, UI and architecture. Jarvis is wired into my own machines, network and notes, so the source stays private. Happy to walk through it live: [Upwork](https://www.upwork.com/freelancers/~01ed1ffc65a2adfed6).

## Real turns, from the logs

```text
"Set the volume to 30."
  fast path (no model) -> volume_set -> "Volume 30."                          73 ms

"Can you open Chrome?"
  fast path (no model) -> open_app -> "Opening Chrome."                      246 ms

"Search for Brazilian funk and take a look at which video would fit for focus."
  brain ladder -> open_url -> read the results -> spoken recommendation      ~23 s

"Go with your recommendation, play that one."
  brain ladder -> media_play -> "Playing the one-hour lock-in mix now, sir."
```

Predictable commands never touch a model. Anything that needs judgment goes to the brain ladder with tools.

## What it does

| Capability | What Jarvis does |
|---|---|
| **Voice loop** | Wake word ("Jarvis"), real-time speech-to-text, spoken replies in a cloned voice, barge-in, and follow-up turns without repeating the wake word. |
| **Desktop control** | Opens, switches and snaps apps; volume, media, clipboard and typing. Common commands run on a deterministic fast path. |
| **Browser agent** | Picks the right Chrome profile, searches, compares results, recommends one and carries the task through. Reuses the current tab when it makes sense. |
| **Screen context** | "What's on my screen?" Reads it through Windows UI Automation, OCR and a vision model, and can click things by description. |
| **Day tracking** | Calendar, routines, habits, to-dos and timers, by voice or from the HUD. A short brief when I unlock the PC in the morning. |
| **Memory** | Works on top of my Obsidian vault: notes, project status, decisions and commitments. |
| **Agent delegation** | Hands coding tasks to AI coding agents and tells me when the work is ready for review. |
| **Live HUD** | A React dashboard on desktop and phone: the orb, the conversation, tool calls as they fire, and system telemetry. |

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
    Memory[(Obsidian vault + SQLite)]
    TTS[Text-to-speech]
    HUD[React HUD over WebSocket]
  end

  Wake -->|Tailscale| STT
  STT --> Router
  Router -->|predictable| Desktop
  Router -->|needs judgment| Brain
  Brain <--> Memory
  Brain -->|tool calls| Desktop
  Desktop -->|UI and screen feedback| Brain
  Router --> TTS
  Brain --> TTS
  TTS --> Speaker
  Brain --> HUD
```

| Machine | Role | What runs there |
|---|---|---|
| **Linux GPU server** | Brain and memory, 24/7 | Model routing, scheduler, memory, local speech and vision models, the HUD server |
| **Windows laptop** | Senses and hands | Mic and speakers, wake word, UI Automation, Chrome control, screen capture |
| **Phone / tablet** | Window into it | The same HUD, live, over a private Tailscale network |

## Design choices that matter

- **Route before reasoning.** "Turn the volume down" should feel instant, not agentic. Deterministic skills catch common commands before any model is called.
- **A model ladder, not one model.** Each turn tries the cheapest capable model first and falls back automatically. No pay-as-you-go APIs.
- **Tools you can watch.** Desktop and browser actions report what actually happened, and every tool call shows up in the HUD.
- **Untrusted content can't pull the trigger.** Irreversible actions need explicit confirmation, and text read from a web page or an email can't invoke privileged tools in the same turn.
- **UI Automation before pixels.** Clicks come from the accessibility tree first; OCR and vision are the fallback.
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

## Full walkthrough

Two minutes, real recording: Chrome and profiles, a browser task with a recommendation, system volume, screen reading and memory.

https://github.com/user-attachments/assets/a7e037fc-3672-4dcd-a6d6-d023de0217e2

## Stack

| Layer | Tools |
|---|---|
| Voice | Pipecat · openWakeWord · Silero VAD · Whisper (Groq + local faster-whisper) · Pocket-TTS |
| Agent runtime | Python 3.12 · model routing · tool use · coding-agent delegation |
| Computer use | pywinauto · Windows UI Automation · OCR · vision models |
| Product | FastAPI · WebSocket · React · Vite |
| Data and memory | SQLite · Obsidian |
| Infrastructure | Linux GPU server · Windows node · Tailscale |

## Build something like this

I build AI agents, voice interfaces, automations and the full-stack products around them.

**[Work with me on Upwork](https://www.upwork.com/freelancers/~01ed1ffc65a2adfed6)**
