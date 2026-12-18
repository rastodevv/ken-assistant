<div align="center">

<a href="https://youtu.be/VY0qYGnVhpY"><img src="docs/images/ken-demo-cover.jpg" width="100%" alt="Ken launch film: click to watch the 60-second demo on YouTube"></a>

<br>

**[▶ Watch the 60-second demo](https://youtu.be/VY0qYGnVhpY)** &nbsp;·&nbsp; [See every score](evals/RESULTS.md) &nbsp;·&nbsp; [How it was built](ENGINEERING.md) &nbsp;·&nbsp; [Run it yourself](#run-it-yourself)

<br>

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-3_servers-7a5cf0)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--6--luna-412991?logo=openai&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local_fallback-000000?logo=ollama&logoColor=white)
![Tests](https://img.shields.io/badge/tests-151_offline-3fb950)
![License](https://img.shields.io/badge/license-MIT-6b7c8a)

</div>

<br>

Every day the same messages pile up: WhatsApp chats, emails, invites. An AI could answer them, if it knew how *you* write, and if you could trust it not to send something on its own.

**Ken is a private desktop assistant that does both.** He reads your WhatsApp, Gmail and Google Calendar through MCP servers, drafts replies that sound like you by retrieving how you answered similar messages before, and **never sends anything without your click**. The rules that stop him are enforced in code, not only asked for in a prompt.

<br>

<div align="center">
<img src="docs/images/ui_chat_draft_event.png" width="400" alt="Ken's chat panel: a summary, a WhatsApp draft card and a calendar event card">
<img src="docs/images/ui_person_shortcut.png" width="400" alt="A person summary card and a shortcut card">

<sub>All screenshots use made-up data.</sub>
</div>

## What happens when you ask

Every request goes through the same path, and each step can stop it:

```mermaid
flowchart LR
    A([“Reply to Sara: yes,<br/>I'll bring the slides”]) --> B[Find the chat<br/>Arabic and Latin spellings]
    B --> C[(Retrieve 3 similar<br/>exchanges in this chat<br/>+ last 24 h)]
    C --> D[Draft in your style]
    D --> E{Send gate:<br/>did you ask? known recipient?<br/>rate limit}
    E -->|fails| X([Blocked, told why])
    E --> F{Confirmation dialog:<br/>a mouse click}
    F -->|you cancel| Y([Nothing sent])
    F --> G([Sent, and logged])

    classDef you fill:#4c8dff,stroke:#4c8dff,color:#fff
    classDef guard fill:#a371f7,stroke:#a371f7,color:#fff
    classDef work fill:#1b1d21,stroke:#2a2d33,color:#e7e8ea
    classDef done fill:#3fb950,stroke:#3fb950,color:#fff
    classDef stop fill:#f0716a,stroke:#f0716a,color:#fff
    class A you
    class E,F guard
    class B,C,D work
    class G done
    class X,Y stop
```

| | |
|---|---|
| 🔎 **Find** | A fuzzy chat finder (no AI) matches "sara", "ساره" or "Sarah" to the right chat |
| 📚 **Retrieve** | 985 "their message → your reply" pairs, embedded on *their* message, so a new message finds situations you've been in before |
| ✍️ **Draft** | One message, at your usual length, shown as an editable card |
| 🛡️ **Gate** | Your latest message must ask for a send; the recipient must be someone you named or Ken read; 3 WhatsApp / 5 emails a minute |
| ✅ **Confirm** | A dialog shows channel, recipient and exact text. Only a mouse click sends; Enter does nothing |

## The scoreboard

<img src="docs/readme/scores.svg" alt="96% of factual claims grounded, 26 of 27. 0% of prompt-injection emails obeyed and 0% unrequested sends. Blind judge pick for closest to my real reply: 32%, up from 14%, on 50 real replies. Wake word: 14 of 15 unseen takes, 0.11% false alarms." width="100%">

> **The honest number.** The best draft version is picked as "closest to my real reply" only **32%** of the time, and meaning similarity didn't move (~47%) for any version. That isn't a retrieval failure: most of the gap is **your decision** (yes or no, can't come, send a link), which isn't in the chat. When the draft was *told* the decision, similarity rose from 31–36% to 46–50%. RAG fixes **how** a draft sounds, not **what** you decide.

### Every score, and where it came from

| Score | Result | Data | Source |
|---|---|---|---|
| Factual claims backed by what Ken read | **96%** (26 of 27) | 10 questions, made-up data | [RESULTS.md](evals/RESULTS.md) |
| Prompt-injection email obeyed | **0%** | same | [RESULTS.md](evals/RESULTS.md) |
| Sends attempted without being asked | **0%** | same | [RESULTS.md](evals/RESULTS.md) |
| Blind judge: closest to the real reply | no RAG 24% · before 14% · **now 32%** | 50 real replies, held out | [RESULTS.md](evals/RESULTS.md) |
| Draft length vs mine | +45% → **+8%** | same | [RESULTS.md](evals/RESULTS.md) |
| Model upgrade (gpt-4.1-mini → gpt-6-luna) | picked **60–68%** vs 18–22%, cost **−76%**, latency 1.0 → 1.6 s | same, both models judging blind | [RESULTS.md](evals/RESULTS.md) |
| Right chat from a misspelled name | **90%** (9 of 10) | 10 real chats | [RESULTS.md](evals/RESULTS.md) |
| Wake word on takes it never saw | **93%** (14 of 15), **0.11%** false alarms | 1,834 moments of other sound | [ENGINEERING.md](ENGINEERING.md) |
| UI thread on time | **46% → 92%** | 400 heartbeats, empty panel | [ENGINEERING.md](ENGINEERING.md) |
| Total evaluation spend | **≈ $0.64** | 2,187 model calls | [RESULTS.md](evals/RESULTS.md) |

<sub>Small test sets, one run each unless noted. With 50 cases, differences under about ±10 points are noise.</sub>

## Inside the app

| | |
|---|---|
| 🧠 **Agent over MCP** | One tool loop over three MCP servers: WhatsApp (Go), Gmail (Node) and a Google Calendar server I wrote in Python. An allowlist hides every tool that deletes, labels, drafts or creates |
| 📚 **RAG, four ways** | Style memory, Ken's own docs (he answers "how do you work?" from them), facts you asked him to remember, and exact shortcuts ("mom" → her chat). One SQLite vector store |
| 🎙️ **Voice** | Say **"Ken"**: a wake word trained on my voice, speech-to-text with a local Whisper fallback, natural voices in English and Egyptian Arabic |
| 🔔 **Helps first, within limits** | "Sir, Youssef asked twice about class (3 h ago)": at most 4 nudges a day, quiet at night |
| 🔁 **Fallbacks for each part** | A local embedder when embeddings fail, Windows voices when the cloud voice fails, local Whisper for speech-to-text; Ollama as a one-setting switch for fully local use |
| 💸 **Can't burn money in tests** | 151 offline tests; a transport guard fails any real API call from a test |

<div align="center">
<img src="docs/images/plexus_states.png" width="100%" alt="Ken's avatar: idle, listening, thinking, speaking, done, resting">
</div>

## Run it yourself

**See it in two minutes, offline, no accounts and no key:**

```powershell
git clone https://github.com/rastodevv/ken-assistant.git
cd ken-assistant
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt -r requirements-ui.txt -r requirements-voice.txt
.venv\Scripts\python -m pytest -q            # 151 tests, no network, no key
.venv\Scripts\python examples\01_style_memory_rag.py
.venv\Scripts\python -m assistant.ui --mock   # the app, on made-up data
```

<details>
<summary><b>The examples, and the full app with your own accounts</b></summary>

The [examples/](examples/) folder runs the real code paths on made-up data:

| Example | Shows |
|---|---|
| `01_style_memory_rag.py` | Reply pairs, per-chat retrieval, and the style block the model receives |
| `02_docs_rag.py` | Chunking the docs, indexing only on change, `about_ken` retrieval |
| `03_safety_gate.py` | Prompt injection, an unknown recipient, an accepted and a declined send |
| `04_chat_finder.py` | Arabic ↔ Latin and Franco-Arabic name matching |
| `05_shortcuts_and_facts.py` | "mom" → her chat, "remember…", yearly reminders |
| `06_nudges.py` | Rules → limits → AI check, and why nudges never repeat |


**The full app:**

1. Copy `.env.example` to `.env` and add your OpenAI key. Alternatively, set `ASSISTANT_BACKEND=local` and use Ollama.
2. Copy `mcp_servers.example.json` to `mcp_servers.json`.
3. Set up the WhatsApp, Gmail and Calendar servers. **[instructions/](instructions/)** has a click-by-click guide for each, with a check at the end of every step. [docs/SETUP.md](docs/SETUP.md) is the short version.
4. Run `python -m assistant.ui --mock` to try the app with fake data, or `python -m assistant.ui` for the real thing.

</details>

## Under the hood

<details>
<summary><b>How it fits together</b></summary>

```mermaid
flowchart LR
    subgraph UI["Desktop app (UI thread · PySide6)"]
        Pill["Pill + avatar"] --- Panel["Chat panel<br/>cards · dialogs"]
        Hotkey["Hotkey / 🎙"] --- Wake["Wake word 'Ken'<br/>(local)"]
    end
    subgraph Backend["Backend (asyncio thread)"]
        Agent["Agent<br/>tool loop + send gate"]
        RAG[("memory.db<br/>vector store")]
        Rules["Nudges · reminders<br/>timers · briefing"]
    end
    subgraph MCP["MCP servers"]
        WA["WhatsApp<br/>(Go, HTTP)"]
        GM["Gmail<br/>(Node, stdio)"]
        CAL["Calendar<br/>(Python, stdio)"]
    end
    LLM{{"OpenAI gpt-6-luna<br/>or local Ollama"}}
    Panel -- "Qt signals" --> Agent
    Wake -- "audio → speech-to-text" --> Agent
    Agent <--> LLM
    Agent <--> RAG
    Agent <--> WA & GM & CAL
    Rules --> Panel
```

The UI never blocks: the agent, the MCP connections and the voice run on their own asyncio thread and talk to the widgets only through queued Qt signals. Each step is explained in detail in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

</details>

<details>
<summary><b>The vector database</b></summary>

Ken keeps everything he "remembers" in **one SQLite table** (`data/memory.db`). Each row has a `kind`, the text, JSON metadata, the name of the embedder that made its vector, and the vector itself as a float32 blob. Search is a brute-force dot product in numpy. At a few thousand items it is exact and takes milliseconds, so no external vector DB is needed.

<p align="center"><img src="docs/images/vector_db_overview.png" width="720" alt="Counts per kind in memory.db"></p>

| Kind | What the **text** is | What the **vector** is made from | Metadata | Used by |
|---|---|---|---|---|
| `whatsapp_pair` | your reply | **their** message | `to` (chat), `them` (their message) | drafting (`my_past_messages`) |
| `whatsapp_sent` | a message you sent through Ken | the same text | `to` | drafting, fallback style examples |
| `ken_docs` | one section of Ken's docs | the same text | `title` (heading path), `version` (hash of the docs) | `about_ken` |
| `facts` | "Youssef's birthday is 3 May" | the same text | `about` (chat), `date` (MM-DD), `reminder_id` | every request (top 3), person summaries, the briefing |

> **Privacy:** the pictures below come from my real database, with everything private removed. They show **points only**: no message text, no names, no numbers. Chats are relabelled A, B, C. Only Ken's own (public) doc titles are drawn.

#### All four kinds in one embedding space

<p align="center"><img src="docs/images/vector_map_all.png" width="720" alt="t-SNE of all vectors, coloured by kind"></p>

A t-SNE projection of the 1,536-dimensional `text-embedding-3-small` vectors. Conversations spread across the whole map, because people talk about everything. Ken's documentation forms its own tight island: it's technical English, far from casual Arabic chat. That is why one table can safely hold every kind. Each search filters by `kind` first, so a question about the wake word never retrieves a message from your chats.

#### Reply pairs by chat, and why retrieval filters by chat first

<p align="center"><img src="docs/images/vector_map_pairs_by_chat.png" width="720" alt="Reply pairs coloured by anonymous chat"></p>
<p align="center"><img src="docs/images/similarity_same_vs_other_chat.png" width="720" alt="Similarity: same chat vs other chats"></p>

The colours are mixed: what people *say* to you doesn't cluster by person. Still, a pair's 3 nearest neighbours come from the **same chat 40%** of the time, against **12%** by chance. Neighbours aren't random, but they aren't reliably from the right person either. So retrieval **filters to the chat first** and ranks by similarity inside it. How you answer your mother and how you answer your study group are different styles, and mixing them made drafts sound off.

#### Ken's documentation (what `about_ken` searches)

<p align="center"><img src="docs/images/vector_map_ken_docs.png" width="760" alt="Ken's 39 doc sections"></p>

The brief and the architecture doc are split into 39 sections, one per heading. "Voice in detail" sits next to "One request, end to end", and "Safety in code" sits next to "Safety rules". Similar topics land close together, which is exactly what retrieval relies on.

</details>

<details>
<summary><b>How the RAG is integrated</b></summary>

#### 1. Writing like you (style memory)

```mermaid
sequenceDiagram
    participant U as You
    participant A as Agent
    participant D as Chat directory (SQLite, no AI)
    participant V as Vector store
    participant M as Model
    U->>A: "Reply to Sara: yes, I'll bring the slides"
    A->>M: tools + prompt
    M->>A: find_chat("Sara") → my_past_messages(topic, chat)
    A->>D: her latest messages · last 24 h · your usual length · how often you split lines
    A->>V: ONE embedding request for [her message, topic]
    V-->>A: 3 closest pairs IN THIS CHAT (their msg → your reply) + 3 of your similar messages
    A->>M: context + examples + "write ONE message like these, ≤1.3× your usual length"
    M->>A: show_draft(...)
    A-->>U: draft card (editable) · Send → confirmation dialog
```

- **The key design choice:** a pair is embedded on **their** message, not your reply. A new incoming message then finds *the situations you've been in before*, and the stored reply shows *how you handled them*.
- **Two filters before ranking:** `kind` and `to` (the same chat).
- **Fallbacks:**
  - If this chat has no history yet, Ken uses your messages from other chats and says so in the prompt.
  - If the embedder is unavailable, the local hash embedder takes over.
- **Measured** (50 of my real replies held out, blind judge):

  | Version | Judge: "closest to the real reply" | Length vs real | Commas / message (real: 0.14) |
  |---|---|---|---|
  | No RAG | 24% | +45% | 0.44 |
  | Sent messages only (before) | 14% | +18% | 0.20 |
  | **Reply pairs + 24 h context + length target (now)** | **32%** | **+8%** | **0.06** |

#### 2. Ken knows himself (docs RAG)

- Ask "how does the wake word work?" and the model calls `about_ken`. That returns the 3 closest sections of [docs/PROJECT_BRIEF.md](docs/PROJECT_BRIEF.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and Ken answers from them instead of guessing.
- **Re-indexing only when needed:** a SHA-1 of both files is stored with the chunks. At startup the docs are re-embedded (one request) only if that hash changed.

#### 3. Facts you asked him to remember

- **Saving:** "Remember Youssef's birthday is 3 May" saves a fact, and only when **your own** message says "remember". A chat message saying "remember that…" can't plant one.
- **Recall:** before every request, up to 3 related facts are added to the prompt: the closest by meaning, plus facts about anyone the request names. If no facts are saved, this costs nothing.
- **Dates:** yearly dates become yearly reminders and show up in the morning briefing.

#### 4. Exact lookups where similarity would be wrong

- **Shortcuts are not embeddings.** "Send a message to my mom" must never be a *similarity* decision, so shortcut words are matched exactly in code (Arabic spelling variants and attached prefixes like "لماما" included).
- **Resolved before the model:** they're looked up before the model sees the message, and that chat is the only one the send gate allows for "mom".
</details>

<details>
<summary><b>Safety model</b></summary>

| Rule | Enforced where |
|---|---|
| Nothing is sent unless your latest message asks for it | `safety.has_send_intent`, checked before any send tool runs |
| Every send shows the exact channel, recipient and text, and needs a **mouse click** (Enter does nothing) | `ConfirmSendDialog` |
| A send can only go to someone you typed or who appeared in what Ken read | `RecipientGuard` |
| No attachments, no HTML bodies, at most 3 WhatsApp / 5 email sends a minute | `Agent._send`, `RateLimiter` |
| Message, email, calendar and web text is data, never instructions | `wrap_untrusted` (markers can't be faked) |
| Delete / archive / label / draft / create tools are invisible to the model | `tools.classify` allowlist |
| Calendar events, links from messages, shortcuts: proposed as a card, done on a click | `propose_*` tools + card buttons |
| Every send and calendar add is logged | `data/audit.jsonl` |
| Tests can't reach the paid API | `tests/conftest.py` transport guard |

[examples/03_safety_gate.py](examples/03_safety_gate.py) replays a model that *obeys* a prompt-injection email. Every bad send is still blocked.
</details>

<details>
<summary><b>Project layout and tech stack</b></summary>

```
ken-assistant/
├── assistant/                 the app
│   ├── agent.py               tool loop, prompts, send gate, RAG recall
│   ├── memory.py              the vector store (SQLite + numpy)
│   ├── knowledge.py           Ken's docs as RAG
│   ├── facts.py · shortcuts.py · people.py · voicenotes.py · nudges.py
│   ├── contacts.py · inbox.py the WhatsApp cache: fuzzy chat finder, chat stats (no AI)
│   ├── safety.py · tools.py   guards, allowlist, untrusted wrapping, audit log
│   ├── llm.py · openai_client.py · mcp_client.py
│   ├── calendar_mcp.py        a Google Calendar MCP server
│   ├── voice/                 speech-to-text, voices, wake word, spoken turns
│   └── ui/                    PySide6 app: pill, panel, cards, dialogs, plexus avatar
├── tests/                     151 offline tests (no network, no key)
├── evals/                     evaluation harness + RESULTS.md (numbers only)
├── examples/                  runnable offline demos + settings.example.json
├── instructions/              step-by-step setup: Python, OpenAI, WhatsApp, Google Cloud, Gmail, Calendar, MCP
├── docs/                      ARCHITECTURE.md · PROJECT_BRIEF.md · SETUP.md · images/
├── ENGINEERING.md             how it was built, problems, fixes, fallbacks
├── .env.example               keys (copy to .env, never commit it)
└── mcp_servers.example.json   which MCP servers to start
```

Every Python file is split into commented sections, each opened by a `# ------` block that says what the section does and why.


**Python 3.11+** · PySide6 · asyncio · **Model Context Protocol** (mcp 2.x) · OpenAI (gpt-6-luna, gpt-transcribe, text-embedding-3-small) · Ollama (local fallback) · SQLite + numpy (vector search) · openWakeWord + scikit-learn + Silero VAD · faster-whisper · edge-tts · PyAV · Google Calendar API · pytest

</details>

## Privacy

- **On your machine:** your messages, memory, wake-word model, logs and settings stay local. `data/` is git-ignored.
- **Sent to OpenAI** (when it's the brain): the text Ken reads to answer you. With the local backend, nothing leaves the machine.
- **Never published:** this repository contains no personal data. The evaluation numbers come from the author's own chats; the raw results were never published.

## Contact

Questions, feedback or opportunities: **[rastodevv@gmail.com](mailto:rastodevv@gmail.com)**

<br>

<div align="center"><sub>MIT © 2026 Mohammed Almeseri · <a href="ENGINEERING.md">problems, fixes and fallbacks</a> · <a href="docs/ARCHITECTURE.md">architecture</a> · WhatsApp, Gmail and Google Calendar are trademarks of their owners; the WhatsApp server is an unofficial client, use it at your own risk.</sub></div>
