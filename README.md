# VAYU — Autonomous Android AI Agent

## What It Is

VAYU is a fully autonomous AI agent that controls an Android phone the same way a human does — by looking at the screen and tapping, typing, and swiping. No app APIs, no shortcuts: pure screen interaction.

## Architecture

```text
┌─────────────────────────────────────┐
│         Android Phone               │
│                                     │
│  ┌──────────────┐  ┌─────────────┐  │
│  │ VAYU App     │  │   Termux    │  │
│  │ (APK)        │  │  brain.py   │  │
│  │              │◄─►  Flask      │  │
│  │ VayuService  │  │  :8082      │  │
│  │ MainActivity │  └──────┬──────┘  │
│  └──────────────┘         │         │
└───────────────────────────┼─────────┘
                            │ HTTPS
                    ┌───────▼────────┐
                    │  Gemini 2.0    │
                    │  Flash API     │
                    │  (Google)      │
                    └────────────────┘
```

## Components

### 1. `VayuService.kt` (The Hands)

An Android Accessibility Service — the only way to control a phone programmatically without root.

- Captures the screen every step using `takeScreenshot()` (API 30+)
- Reads every visible UI element via the `AccessibilityNodeInfo` tree (text, buttons, inputs, and coordinates)
- Executes actions: `TAP`, `LONG_PRESS`, `SWIPE`, `TYPE`, `SCROLL`, `OPEN_APP`, `PRESS_BACK`, `PRESS_HOME`
- Runs a ReAct loop (up to 30 steps per task): screenshot → brain → action → repeat
- Polls the brain every 2 seconds for new tasks (can work 24/7)

### 2. `brain_termux.py` (The Brain)

Flask server running locally on Termux at `localhost:8082`.

- Receives: goal + screenshot (base64 JPEG) + UI tree (JSON) + action history
- Sends all inputs to Gemini 2.0 Flash via direct REST API
- Gemini interprets the screen and decides the next action
- Returns a structured JSON action to `VayuService`
- Includes a task queue; tasks can be submitted remotely via `POST /task/submit`

### 3. `MainActivity.kt` (The Face)

Simple dark UI to monitor agent status and submit tasks manually.

- Shows live service status and currently running task
- Detects whether Accessibility Service is enabled

## How a Task Executes

Example goal: **“Open YouTube and search for lo-fi music”**

1. `VayuService` picks the task from the queue.
2. Step 1: Screenshot + UI tree are sent to the brain.
   - Brain responds: `{"action": "OPEN_APP", "package": "com.google.android.youtube"}`
3. Step 2: YouTube opens; a new screenshot is sent.
   - Brain responds: `{"action": "TAP", "x": 950, "y": 72}` (search icon)
4. Step 3: Search bar is focused.
   - Brain responds: `{"action": "TYPE", "text": "lo-fi music"}`
5. Step 4: Results appear.
   - Brain responds: `{"action": "DONE", "reason": "Search completed successfully"}`

## Key Design Decisions

| Decision | Reason |
|---|---|
| Accessibility Service | No root required; works on Android 10+ |
| Brain on Termux (`localhost`) | Minimal latency and no cloud dependency for orchestration |
| Gemini 2.0 Flash | Fast, multimodal, and free-tier friendly |
| Direct REST API (no SDK) | Avoids SDK dependency issues on Termux |
| Screenshot + UI tree together | Visual context + precise element coordinates |
| ReAct loop (max 30 steps) | Prevents infinite loops and supports multi-step plans |

## What It Can Do

Anything a human can do on the phone:

- Browse and interact with apps
- Send messages and emails
- Search the web
- Post on social media
- Fill forms
- Watch or like YouTube videos
- Book or order things
- Run autonomous content pipelines continuously

## What Makes It Different

Most Android agents rely on ADB over USB (requiring a PC) or device farms. VAYU runs entirely on the phone itself — brain and executor included. It is self-contained, 24/7 capable, and operationally inexpensive (Gemini API usage; free tier supports up to 1500 requests/day).
