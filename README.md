# VillageSim HD-2D (Thornwick)

### A living HD-2D village in Unreal Engine 5 where villagers remember you.

**Active Development · C++ · Unreal Engine 5.8 · Slate/UMG · Paper2D · Python · Ollama**

**VillageSim HD-2D** is an Unreal Engine 5 and C++ gameplay prototype set in a village with pixel-art characters in a
lit 3D world. Villagers follow daily routines, remember interactions, and share news when they meet. Players talk to
them in their own words. A local model interprets player input and writes dialogue, while **C++ owns the simulation,
including inventory, trade, schedules, and saves**.

> *The implementation repository is currently private while in active development. Architecture walkthrough and C++ code
> samples are available on request.*

---

## Gameplay Captures

<!-- TODO (optional): Drop a 30–60 s manual video capture (OBS / Win+G) straight into GitHub's README editor when ready. -->

### Free-text conversation at the forge

![Free-text dialogue with Garrick the blacksmith using the pixel JRPG dialogue box and local LLM replies](media/forge-conversation.gif)

Ask Garrick about his trade in your own words. Game systems decide what he stocks and cares about while the local
model phrases his reply with typewriter reveal and procedural audio blips/barks.

### Trade list & price quote with Elder Maren

![Selecting bread in Elder Maren's Buy list and receiving a trust-priced quote with Accept and Decline buttons](media/trade-quote.gif)

Item panels, quantities, and trust-adjusted price quotes come straight from deterministic C++ trade rules (`Accept` and
`Decline` resolve the transaction without letting the model invent prices).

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
changes using hot-reloadable JSON data. The dialogue subsystem uses a local model via Ollama to interpret input
and write replies, then checks model output against game state before displaying it.

```mermaid
flowchart TD
    Player["Player Input<br/>Enhanced Input · C++ UMG Box"] --> Char["AVillageCharacter<br/>Paper2D · Camera · Bubbles"]
    Char --> Dial["UVillageDialogueSubsystem<br/>Priority Queue · Grounding Guards"]
    Dial <--> Ollama["Local Ollama<br/>llama3.2:3b · single num_ctx"]
    Dial --> Rules["Deterministic C++ Subsystems<br/>Memory · Quests · Inventory · Gossip"]
    Rules --> Life["FVillageLife Core<br/>Needs · Moods · Values · Utility AI"]
    Life --> Nav["UVillageScheduleComponent<br/>NavMesh · Furniture Poses"]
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

These November 2026 results are for the Unreal prototype. The GPU and dialogue measurements used an RTX 5060 Ti
and `llama3.2:3b` via local Ollama.

| Metric | Measured Result | Test Context |
|---|---:|---|
| **Peak GPU memory with model loaded** | **6,329 MiB** | Packaged Win64 Development build, 1600 × 900, Nov. 18–19 |
| **Dialogue turn latency** | **1.30 s median / 1.46 s p95** | Unreal Play in Editor, player input through reply, Nov. 21 |
| **Automated integration checks** | **165 / 165 passed** | 90 in-engine checks and 75 world checks, Nov. 21 |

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

- **Multi-day conversation.** We're testing a new dialogue pipeline in a standalone Python prototype ahead of the
  Unreal port. The game tracks trades, messages, and commitments in structured records the model can use in its
  replies. Replay tests and blind playtests check whether villagers carry news accurately and remember what they
  agreed to across in-game days.
- **Local model testing.** The standalone prototype uses Nemotron 3.5 Bolt E4B on the 16 GB tier and Qwen3 4B
  Instruct on the 8 GB tier.
- **Project status.** The Unreal showcase features two active villagers. A public playable build is still pending.
