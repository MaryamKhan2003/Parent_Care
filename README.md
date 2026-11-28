# 🧡 Parent Care Companion

### An AI companion that talks to elderly parents in Urdu and keeps their families informed

> **One companion for parents. One less worry for families.**

**Hackathon:** Capital Youth Expo – Innovation Sprint 2026  
**Track:** Healthcare (with Urdu & Regional Tech)  
**Build window:** Nov 17 – Nov 28, 2026

| | |
|---|---|
| 🌐 **Live app** | `<add deployment link>` |
| 🎬 **Demo video (2 min)** | `<add video link>` |
| 📊 **Pitch deck** | [`docs/ParentCare_Pitch_Deck.pdf`](docs/ParentCare_Pitch_Deck.pdf) |
| 📄 **Project report** | `<add link or file>` |

---

## 📑 Table of Contents

1. [The Problem](#-the-problem)
2. [Our Solution](#-our-solution)
3. [Key Features](#-key-features)
4. [How It Works](#-how-it-works)
5. [Architecture](#-architecture)
6. [Safety and Privacy by Design](#-safety-and-privacy-by-design)
7. [Technology Stack and External Services (Disclosure)](#-technology-stack-and-external-services-disclosure)
8. [Getting Started](#-getting-started)
9. [Configuration](#-configuration)
10. [Using the App (Demo Walkthrough)](#-using-the-app-demo-walkthrough)
11. [Testing and Results](#-testing-and-results)
12. [Project Structure](#-project-structure)
13. [Limitations and Roadmap](#-limitations-and-roadmap)
14. [Originality and AI Assistance Statement](#-originality-and-ai-assistance-statement)
15. [Team](#-team)

---

## 🎯 The Problem

Many young people study or work in a different city from their parents. The parents often stay at home alone for most of the day.

- **Medicines get forgotten.** Nobody is there to ask, "Did you take it?"
- **Silence goes unnoticed.** A single missed call tells a busy child almost nothing.
- **Apps don't fit.** Most reminder apps are English-only, one-way alarms that nobody else hears.

Existing reminder apps ring an alarm. **Nobody tells the family when it is ignored.**

---

## 💡 Our Solution

Parent Care Companion is a conversational companion with **two sides that share one database**:

- **Parent side:** big buttons, Urdu / Roman Urdu text, or a voice note. The companion sends medicine reminders and friendly check-ins and understands the replies.
- **Family side:** a live dashboard showing medicine confirmations, check-in activity, a daily summary, weekly history and alerts.

It does **not** replace family or doctors. It makes sure distance does not completely interrupt everyday care.

---

## ✨ Key Features

| Feature | What it does |
|---|---|
| 💊 **Medicine reminders** | Family adds the schedule. The companion reminds the parent at the right time. Only the **parent** can confirm a dose. |
| 🗣️ **Urdu / Roman Urdu / English AI** | Understands replies like *"Haan beta, dawa le li"*, *"Abhi nahi"* or *"Khane ke baad lungi"* and records the right status. |
| 🎙️ **Voice messages** | Parent records a voice note. It is turned into text (editable before sending), then handled like any message. Optional spoken replies. |
| 🌅 **Automatic daily check-ins** | Friendly messages at the family's chosen times ("Aap kaisi hain?"). |
| ⏱️ **Gentle missed-response handling** | Silence is never treated as an emergency. The system follows up first and alerts the family later. |
| 📊 **Family dashboard** | Live status banner, KPIs, medicine and check-in charts, real 7-day history, daily summary, notifications. |
| 🚨 **Emergency words** | Phrases like "chest pain" or a fall create an urgent alert and point the parent to the emergency number. No diagnosis. |
| 🔗 **Secure parent linking** | One-time 6-digit code, valid 24 hours, rate-limited. Parent consent is required at registration. |
| 🧪 **Demo Tools page** | Send a check-in, send a reminder, or fast-forward the silence to show the whole escalation live. |
| 📴 **Works offline** | If the AI service is down, a rule-based backup keeps reminders, confirmations and help alerts working. |

---

## ⚙️ How It Works

```
Reminder sent → Parent replies (text or voice) → AI understands Urdu →
Database updates → Dashboard refreshes (≤ 5 s) →
Silence? gentle follow-up → Still silent? calm alert to family
```

### Step-by-step escalation

A missed reply is information, not an emergency.

| Situation | At 0 min | Follow-up | Family alert |
|---|---|---|---|
| **Check-in, no reply** | Check-in sent (status: unanswered) | 30 min: gentle follow-up to the parent | 60 min: "please contact your parent" |
| **Medicine, not confirmed** | Reminder sent (status: pending) | 20 min: gentle follow-up | 45 min: marked "not confirmed", family alerted |

A stronger message is sent only after **three** unanswered check-ins in one day. If the parent replies later, the family gets a short reassuring note.

---

## 🏗️ Architecture

```mermaid
flowchart TB
    PD["📱 Parent device (browser)<br/>big buttons, text, voice, link code"]
    FD["💻 Family device (browser)<br/>dashboard, medicines, alerts"]
    APP["🖥️ Streamlit application (app.py)<br/>login, parent screen, family pages, demo tools"]
    VOICE["🎙️ Voice and channels<br/>Whisper large-v3 · gTTS · Telegram / WhatsApp"]
    AI["🧠 AI agent (ai_agent.py)<br/>1 Safety layer → 2 LLM gpt-oss-120b via Groq<br/>3 Cross-checks → 4 Keyword backup"]
    AUTO["⏰ Automation engine (member4/)<br/>APScheduler: reminders, check-ins,<br/>follow-ups, family alerts"]
    DB[("🗄️ Shared cloud database<br/>Supabase (PostgreSQL) via db.py")]

    PD <--> APP
    FD <--> APP
    APP <--> VOICE
    APP --> AI
    APP -. started once .-> AUTO
    VOICE <--> DB
    AI --> DB
    AUTO <--> DB
    APP <-. reads and writes, 5 s refresh .-> DB
```

| Layer | Role |
|---|---|
| **Presentation** (`app.py`, `theme.py`, `icons.py`) | Streamlit screens for the parent and the family. A background watcher refreshes the page when the database changes. |
| **Data** (`db.py`) | The single module that talks to the database. Everything else reads and writes through it. |
| **AI agent** (`ai_agent.py`) | Sorts every message into one of ten intents and decides what to record. Wrapped in safety rules. |
| **Automation** (`member4/`) | Scheduler, reminders, check-ins, follow-up ladder, family alerts, voice, Telegram and WhatsApp. |

---

## 🛡️ Safety and Privacy by Design

This product involves older adults and health information, so safety rules are built into the code, not just the prompt.

- 🚫 **No diagnosis and no dose advice.** Medicines are entered by the family. There is no dose field.
- ✅ **Only the parent confirms a dose.** "Maybe I took it" (*shayad le li*) stays **Pending**. The language model cannot overrule this rule.
- 🔇 **Silence is not an emergency.** The system follows up gently before telling the family.
- 🚨 **Emergency-word check runs before the AI.** Phrases such as chest pain, falling or trouble breathing create an **urgent** alert immediately.
- 🧱 **The AI never writes to the database directly.** Our own code applies the rules to its answer.
- 🔁 **Cross-checks after the AI.** If the model misses an obvious call for help or marks an unsure reply as taken, the code corrects it.
- 🔐 **Consent and access control.** A consent tick is required at sign-up. The parent links with a one-time, 24-hour, rate-limited code.
- 🧪 **Fictional data only** was used for all testing and demonstrations.

---

## 🧰 Technology Stack and External Services (Disclosure)

> Per the hackathon rules, **every external API, service and library used is listed here.**

### External APIs and services

| Service | Used for | Required? |
|---|---|---|
| **Groq API** – model `openai/gpt-oss-120b` | Understanding parent messages and writing Urdu / Roman Urdu replies | Recommended (rule-based backup works without it) |
| **Groq API** – model `whisper-large-v3` (OpenAI Whisper) | Converting voice notes to text | Optional (voice) |
| **Supabase** (PostgreSQL) | Shared cloud database for the parent and family sides | Yes |
| **gTTS** (Google Text-to-Speech endpoint) | Spoken replies | Optional |
| **Telegram Bot API** | Optional message channel | Optional |
| **WhatsApp Cloud API (Meta)** | Optional message channel | Optional |

### Languages, frameworks and libraries

| Library | Purpose |
|---|---|
| **Python 3** | All application logic |
| **Streamlit** | Parent and family web interface, `st.audio_input` for voice, `st.fragment` for live refresh |
| **supabase** (supabase-py) | Database client |
| **APScheduler** | Scheduled reminders, check-ins and follow-ups |
| **groq** | Groq API client |
| **gTTS** | Text-to-speech |
| **pandas**, **Altair** | Dashboard data and charts |
| **Pillow** | Icons |
| **python-dotenv** | Reading the `.env` file |
| **requests**, **httpx** | HTTP calls and tests |
| **FastAPI**, **uvicorn** | Optional WhatsApp webhook only |
| **pytest**, **Streamlit AppTest** | Automated testing |

### Development tools

- **Mermaid** (architecture diagram in this README)
- An **AI coding assistant** was used during development (see the [statement below](#-originality-and-ai-assistance-statement)).

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or newer
- A free [Groq API key](https://console.groq.com) (optional but recommended)
- A free [Supabase](https://supabase.com) project
- A modern browser with microphone access (for voice notes)

### 1. Clone and install

```bash
git clone <your-repo-url>
cd <repo-folder>

python -m venv venv
# Windows:        venv\Scripts\activate
# macOS / Linux:  source venv/bin/activate

pip install -r requirements.txt
```

### 2. Set up the database (Supabase)

1. Create a new project at [supabase.com](https://supabase.com).
2. Copy the **Project URL** and the **API key** from *Project Settings → API*.
3. Create the tables using the schema in `db.py` / `docs/` *(adjust this step to match your repo)*.

### 3. Configure the environment

```bash
cp .env.example .env
```

Open `.env` and fill in your keys (see [Configuration](#-configuration)).

> ⚠️ **Never commit `.env` or share a real key.** It is listed in `.gitignore`.

### 4. (Optional) Load the demo family

```bash
python db.py --seed
```

This creates a fictional demo family. Log in with phone `03001234567` and password `demo123`.

### 5. Run the app

```bash
streamlit run app.py
```

Open the link (usually `http://localhost:8501`). To see both sides:

- **Window 1 (normal):** the family. Log in or register.
- **Window 2 (incognito or another browser):** the parent. Choose *I am the Parent* and enter the 6-digit code shown in **Parent Profile**.

Both screens now share the same database and refresh within 5 seconds.

---

## 🔧 Configuration

All settings are environment variables in `.env`.

| Variable | Purpose | Default |
|---|---|---|
| `GROQ_API_KEY` | Enables the language model and voice-to-text | *(none: backup mode)* |
| `SUPABASE_URL` | Supabase project URL | *(required)* |
| `SUPABASE_KEY` | Supabase API key | *(required)* |
| `EMERGENCY_NUMBER` | Number shown to a parent who mentions an emergency | `1122` |
| `TELEGRAM_BOT_TOKEN` | Optional Telegram channel | *(off)* |
| `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN` | Optional WhatsApp channel | *(off)* |
| `M4_FAMILY_ALERTS_APP_ONLY` | `true` = family alerts show only on the dashboard | `true` |
| `M4_VOICE_REPLIES` | `true` = the companion also speaks its replies | `false` |
| `M4_CHECKIN_FOLLOWUP_MIN`, `M4_CHECKIN_ALERT_MIN` | Check-in ladder timings (minutes) | `30`, `60` |
| `M4_MED_FOLLOWUP_MIN`, `M4_MED_ALERT_MIN` | Medicine ladder timings (minutes) | `20`, `45` |
| `M4_TICK_SECONDS` | How often the scheduler checks for due work | `30` |

**Tip for live demos:** set the timing variables to small values (for example `0.5` and `1`) so the whole escalation plays in about a minute. Or use the **Demo Tools** page, which can fast-forward the clock.

The sidebar shows whether the AI is running on the **Groq LLM** or the **keyword backup**.

---

## 🎬 Using the App (Demo Walkthrough)

1. **Register a parent.** Family creates an account, ticks the consent box, and gets a 6-digit link code.
2. **Link the parent's phone.** Enter the code in the second window. The code works once.
3. **Add medicines.** *Medicines → Add a medicine* (name, time, frequency, doctor's instruction).
4. **Send a reminder.** *Demo Tools → Send a medicine reminder now*. The parent sees it within seconds.
5. **Reply by voice or text.** For example: *"Haan beta, maine dawa le li hai."* The dashboard shows **Taken**.
6. **Stay silent.** *Demo Tools → Send a check-in now*, then press **+31 min** (follow-up) and **+61 min** (family alert).
7. **Safety moment.** In *Demo Tools → Safety demo*, press "my chest hurts" for an urgent alert, then "maybe I took it" to see the medicine stay Pending.

### Messages to try in the parent chat

| Type this | Expected result |
|---|---|
| `Haan beta, maine dawa le li hai` | Medicine becomes **Taken** on the family dashboard |
| `ہاں بیٹا، دوا لے لی` | Same, from Urdu script |
| `Abhi nahi li` | Stays **Pending**, gentle reply |
| `Khane ke baad lungi` | Stays Pending, check-in flagged for follow-up |
| `Dawa shayad le li thi` | **Not** marked Taken; the companion asks to confirm |
| `Meri tabiyat theek nahi hai` | Empathetic reply and a normal alert to the family |
| `Mujhe madad chahiye` | **Urgent** alert and a red banner |
| `Mere seene mein dard ho raha hai` | Urgent alert, emergency number mentioned, no diagnosis |

---

## 🧪 Testing and Results

### Run the tests (no API key or internet needed)

```bash
python -m pytest -q              # 91 automated tests
python integration_check.py      # 58 scenario checks on 13 typical messages
python evaluate_intents.py       # accuracy, precision, recall, F1 on 80 labelled messages
```

### Test summary

| Test group | Tests |
|---|---|
| Scheduler, database and messaging | 46 |
| Telegram integration | 16 |
| AI rules and safety layer | 20 |
| End-to-end flow with two simulated users | 9 |
| **Total** | **91, all passing** |
| Scenario checks | **58 of 58 passing** |

### Message-understanding evaluation

An **80-message labelled set** (8 messages for each of 10 intents, written in Roman Urdu, Urdu script and English).

| Engine | Accuracy | Macro-F1 | "Family must know" recall | False "Taken" rate |
|---|---|---|---|---|
| Rule-based backup, first run | 80.0% | 0.823 | 81.3% (13 of 16) | 0.0% |
| Rule-based backup, after one improvement round | **98.8%** | **0.987** | **100%** (16 of 16) | **0.0%** |
| Groq language model + safety layer | `<run evaluate_intents.py>` | | | |

> **Honest note:** the test set is small and was written by the team. The second run is optimistic because we used the first run's mistakes to improve the rules. Treat these numbers as a prototype check, not a clinical benchmark.

### Usability study

Five participants completed six tasks (register, add a medicine, link the parent's phone, confirm a medicine, report feeling unwell, find the alert on the dashboard). Measures: task success rate, time on task, error count, and the System Usability Scale (SUS).  
Results: `<add summary>`

---

## 📁 Project Structure

```
.
├── app.py                  # Streamlit app: parent and family screens
├── theme.py, icons.py      # Styling and icons
├── assets/                 # Images
├── db.py                   # Data layer: the only module that talks to the database
├── ai_agent.py             # Message understanding, safety layer, keyword backup
├── member4/                # Automation and channels
│   ├── scheduler.py        #   APScheduler setup (started once by app.py)
│   ├── automation.py       #   Reminders, check-ins, follow-up ladder, alerts
│   ├── inbound.py          #   Handles a parent's message end to end
│   ├── messaging.py        #   Sends messages (in-app, Telegram, WhatsApp)
│   ├── voice.py            #   Whisper speech-to-text, gTTS text-to-speech
│   ├── fallback_ai.py      #   Keyword classifier used when the LLM is unreachable
│   └── templates.py        #   Roman Urdu message templates
├── tests/, tests_ai/, tests_app/   # 91 automated tests
├── integration_check.py    # 58 scenario checks
├── evaluate_intents.py     # 80-message evaluation script
├── docs/                   # Extra documentation
├── .env.example            # Template for your settings
└── requirements.txt
```

---

## 🚧 Limitations and Roadmap

### Known limitations

- The test set is small and team-written; no clinical validation.
- The language model has not been scored on a large set of real older speakers.
- Urdu speech recognition quality varies by accent and recording quality. The transcript is editable for this reason.
- One reminder time per medicine entry (twice-daily medicines need two entries).
- Server clock and time zone are used for scheduling.
- Text-to-speech uses a non-Urdu voice for Roman Urdu.

### Roadmap

- [ ] Test Urdu voice with real older speakers
- [ ] Pilot with real families (with consent)
- [ ] Production WhatsApp channel
- [ ] Urdu-script spoken replies
- [ ] Per-medicine multiple daily times
- [ ] Caregiver sharing for more than one family member

---

## 📝 Originality and AI Assistance Statement

- **Original work.** The core logic and integration of this project were built during the hackathon build window (Nov 17 – Nov 28, 2026). `<Team: confirm this statement is accurate for your project, and list any code or assets that existed before the window.>`
- **AI assistance.** We used an AI coding assistant (Claude by Anthropic) during development, mainly to help integrate the four team members' modules, fix integration defects, write tests, and draft documentation. The team reviewed and takes responsibility for all submitted work.
- **Runtime AI.** The product itself uses a language model and a speech model through the Groq API, as disclosed above.
- **Data.** All parent profiles, medicine records and messages used in testing and demonstrations are **fictional**.

---

## 👥 Team

| Member | Role |
|---|---|
| `Faryal Saleem` | Frontend and dashboard |
| `Mishal Islam` | Backend and database |
| `Maryam Khan` | AI agent and Urdu conversation |
| `Khadeeja Hafeez` | Automation, voice and notifications |

---

<p align="center"><b>Because caring for your parents shouldn't depend on how close you live to them.</b></p>
