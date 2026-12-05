# VillageSim HD-2D (Thornwick)

### A living HD-2D village in Unreal Engine 5 where villagers remember you.

**Active Development · C++ · Unreal Engine 5.8 · Slate/UMG · Paper2D · Python · Ollama / QLoRA**

**VillageSim HD-2D** is an Unreal Engine 5 and C++ gameplay prototype set in a village with pixel-art characters in a
lit 3D world. Villagers follow daily routines, remember interactions, and share news when they meet. Players talk to
them in their own words. Fine-tuned local models interpret player input and write dialogue, while **the game owns the
simulation, including inventory, trade, schedules, and saves**.

> *The implementation repository is currently private while in active development. Architecture walkthrough and C++ code
> samples are available on request.*

---

## Gameplay Captures

<!-- TODO (optional): Drop a 30–60 s manual video capture (OBS / Win+G) straight into GitHub's README editor when ready. -->

### Free-text conversation at the forge

![Free-text dialogue with Garrick the blacksmith using the pixel JRPG dialogue box and local LLM replies](media/forge-conversation.gif)

Ask Garrick about his trade in your own words. Game systems decide what he stocks and cares about while the local
model phrases his reply with typewriter reveal and procedural audio blips/barks.

### Trade list & linear script with Elder Maren

![Selecting bread in Elder Maren's Buy list and receiving a trust-priced quote with Accept and Decline buttons](media/trade-quote.gif)

Item panels, quantities, and trust-adjusted price quotes come straight from deterministic trade rules and linear
scripted lines (`Accept` and `Decline` resolve the transaction without letting the model invent prices or haggle).

---

## Screenshots

Click any image to view it at full 1080p resolution.

| Daytime movement in the plaza | Evening walk by lantern light |
|:---:|:---:|
| [![The player running across the cobblestone plaza by day](media/thumb-village-day.png)](media/village-day.png) | [![Walking past the lanterns as dusk settles over Thornwick](media/thumb-village-evening.png)](media/village-evening.png) |
| **Inside the tavern (roof cutaway)** | **Bedtime inside Elder Maren's cottage** |
| [![The tavern interior with its roof and front wall cut away](media/thumb-tavern-interior.png)](media/tavern-interior.png) | [![Visiting Elder Maren's cottage at night as she sleeps on her bed](media/thumb-cottage-bedtime.png)](media/cottage-bedtime.png) |

More 1080p stills: [nighttime square](media/village-night.png) · [camera building fade](media/building-fade.png) ·
[forge conversation](media/conversation.png) · [blacksmith buy list](media/trade-buy.png) ·
[bread price quote](media/trade-quote.png).

---

## Architecture

In the **Unreal prototype** shown above, C++ subsystems apply trust, inventory, trade, quest, mood, and schedule
changes using hot-reloadable JSON data. For conversations, Unreal can run either the native C++ `llama3.2:3b`
pipeline or connect over a local HTTP bridge (`VillageDialogueBridge` ↔ `dialogue_server.py`) to the overhauled
multi-model stack (`village-one` QLoRA Nemotron 3.5 Bolt E4B, `village-reader2` QLoRA Qwen3 4B, and `bge-m3`
embeddings) with deterministic grounding guards and linear scripted trading.

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 30, 'rankSpacing': 35, 'padding': 14}}}%%
flowchart TD
    Player["Player Input<br/>Enhanced Input, C++ UMG"] --> Char["AVillageCharacter<br/>Paper2D, Camera, Bubbles"]
    Char --> Dial["Dialogue Subsystem<br/>Queue, Trade, HTTP Bridge"]
    Dial <--> Bridge["Python Dialogue Server<br/>village-one, reader2<br/>bge-m3 via Ollama"]
    Dial --> Rules["Deterministic Rules<br/>Memory, Quests, Gossip"]
    Rules --> Life["FVillageLife Core<br/>Needs, Moods, Utility AI"]
    Life --> Nav["Schedule Component<br/>NavMesh, Furniture Poses"]
    Rules --> Save["VillageSave<br/>Journaled Transactions"]
```

### UE5 & C++ Engineering Highlights

- **Subsystems & World Systems:** Modular `UGameInstanceSubsystem` / `UWorldSubsystem` architecture covering clock,
  life simulation, memory, inventory, quests/trade, gossip, gathering, furniture poses, and interior cutaways.
- **HD-2D Presentation & Rendering:** Paper2D/PaperZD 4-direction flipbooks with per-frame foot pivots in a lit 3D
  world, dynamic material-parameter building occlusion fading (preserving collision/shadows), and enterable building
  roof/wall cutaways.
- **C++ UMG/Slate UI & Procedural Audio:** Dialogue box, HUD, and screen-space speech bubbles built directly in C++
  UMG/Slate, paired with procedurally synthesized 16-bit typewriter blips and per-character voice barks.
- **GPU & Latency Management.** Player dialogue takes priority over background gossip and reflection. The Unreal
  build uses one Ollama context size to avoid reloads and caps rendering frame rate during dialogue to leave GPU
  capacity for local inference.
- **Headless C++ Testing.** Python test harnesses call a native runner that executes the game's C++ rules for
  villager behavior, quests, and commissions without opening the Unreal Editor.
- **Transactional Persistence:** Journaled multi-file save/recovery (`VillageSave`) with automatic rollback/completion
  on interrupted writes.

---

## Measured Performance & Verification

These November–December 2026 results were measured on an RTX 5060 Ti (16 GB):

| Metric | Measured Result | Test Context |
|---|---:|---|
| **Peak GPU memory (`llama3.2:3b` C++ baseline)** | **6,329 MiB** | Packaged Win64 Development build, 1600 × 900, Nov. 18–19 |
| **Dialogue turn latency (`llama3.2:3b` C++ baseline)** | **1.30 s median / 1.46 s p95** | Unreal Play in Editor, player input through reply, Nov. 21 |
| **Overhauled stack VRAM (`village-one` + `reader2` + `bge-m3`)** | **14.1–14.9 GB** | Unreal Editor + PIE (~9.6 GB models alone), 16 GB dev target, Dec. 3 |
| **Blind playtest evaluation (overhauled stack)** | **7.0–7.6 / 10** | 5.3%–6.7% wrong rate, 22% slips (down from 35%), Dec. 3 |
| **PIE dialogue bridge integration** | **8 / 8 passed** | Typed turns, linear menu trade, inventory & clock sync, Dec. 3 |
| **Deterministic golden-note replay suite** | **183 / 183 passed** | Cached model outputs checking state, notes & inventory, Dec. 4 |
| **Automated integration checks (C++ baseline)** | **165 / 165 passed** | 90 in-engine checks and 75 world checks, Nov. 21 |

---

## What Works Today

- **Free-text conversations** with two villagers (Garrick the blacksmith and Elder Maren) via a local LLM.
- **Persistent memories, beliefs, and gossip:** interactions are remembered, reflected on overnight, and shared when
  villagers meet.
- **Autonomous daily lives:** work, meals, sleep, moods, value-driven reactions, and villager-initiated conversations.
- **Core interactions:** gathering, shortages/chores, trust-priced trade, shared activities (guiding, waiting, meals),
  sleep, and journaled saves.
- **HD-2D world & presentation:** live day/night cycle, enterable buildings with interior cutaways, camera-aware
  building fading, readable C++ UI, and retro typewriter/bark audio.

## Current Focus

- **Naturalness on casual talk turns.** Cutting "ledger recital" stiffness (reducing the remaining ~22% slip rate)
  by separating casual conversation turns from mechanic and record notes.
- **Modular conversation core.** Refactoring the deal-free conversation pipeline (`reading / records / decisions /
  writing`) into a clean reusable core for future projects (including an upcoming campus life-sim).
- **Project status.** The Unreal prototype features two active villagers running on a 16 GB VRAM development target
  via the dialogue bridge. A public playable build is still pending.
