# ZERO — Game Design Document & Unreal Engine 5.7 Vertical Slice Prototype

*Academic Project — Exchange Coursework in the Master's Program in Digital Game Design and Development (Universidade da Beira Interior / UBI, Portugal — 2026)*

> A first-person psychological suspense game concept exploring cognitive dissonance and memory loss through sensory exploration—accompanied by an early Unreal Engine 5.7 Blueprint vertical slice prototype.

![ZERO — Promotional Banner](docs/images/splash.png)

---

## My Role & Contributions

This was a 3-person game development team project completed during my academic exchange at **Universidade da Beira Interior (UBI, Portugal)** in the first semester of 2026.

**My individual contributions focused on:**
- **Game Design & Documentation (GDD):** Co-authored the 16-page [Game Design Document](docs/Game_Design_Document.pdf) defining the core concept, narrative framing, MDA framework loops, difficulty curves, level progression scope, and intentional design constraints (removing combat, monsters, minimaps, and Game Over states to reinforce disorientation).
- **UX Prototyping & Playtesting:** Conducted low-fidelity first-person paper prototyping and playtesting with 4 participants, translating observations into concrete design refinements (clearer initial NPC elevator prompt, deposit deadline cue, car-color memory contrast, floor visibility).
- **Blender Asset Preparation & Unreal Engine Integration:** Prepared 3D assets in Blender and supported scene integration and asset review inside Unreal Engine 5.7 alongside teammates.

**Team Contributions (Credited Transparently):**
- **Joelington de Almeida Bernardo** led Unreal Engine 5.7 Blueprint implementation, level assembly, Blender integration, and Git LFS repository management.
- **Laura Leão Corino** co-authored the GDD, game design, and repository documentation.

---

## Concept Overview

You play as a disoriented elderly man inside a shopping mall trying to complete everyday chores and locate his car in the underground parking lot (`Subsolo`). Rather than relying on horror monsters or combat, *ZERO* translates symptoms of Alzheimer's disease and senile dementia into spatial ambiguity, unreliable cues, and sensory navigation.

---

## Implemented Prototype vs. Planned GDD Scope

> [!IMPORTANT]
> To keep this portfolio accurate, this section clearly separates what was **actually implemented** in the Unreal Engine 5.7 Blueprint prototype from systems that were **designed in the GDD** for the full game.

### Implemented in the Unreal Engine 5.7 Prototype (Blueprint-Only Vertical Slice)
- **First-Person Controls & Camera:** Built on the UE5 First Person template (`BP_FirstPersonCharacter`, Enhanced Input System: `IA_Move`, `IA_Look`, `IA_MouseLook`, `IA_Jump`, `IA_PauseGame`).
- **Menu & Pause Flow:** Dedicated `MainMenuMap` (`MainMenu` UMG widget loading `firstLevel`) and in-game `WB_PauseMenu` (Resume / Quit).
- **Playable Multi-Floor Mall & Underground Parking (`firstLevel.umap`):** Multi-level mall environment with stairs, stores, guardrails, floor/directional signage (`PlacaAndar`, `PlacaSinalizacao`), ATM props, parked vehicles, barriers, and caution tape.
- **Interactive Elevator (`Elevator` Blueprint):** Overlap-triggered elevator interaction (`PRESS 1 TO USE ELEVATOR`) with movement/teleport logic.
- **NPC Dialogue Framework:** Decoupled interaction via `BPI_Dialogue` Blueprint Interface and `WB_dialogue` prompt (`"Press E"`), implemented on two NPCs: `BP_NPC_Elevator` and `BP_NPC_Subsollo`.
- **Contextual Tutorial Hints:** Overlap trigger (`BoxColision_tip`) driving an animated `UI_hint` widget (`"PRESS E TO INTERACT"`, `"PRESS 1 TO USE ELEVATOR"`).
- **Imported Audio & Sequencer Assets:** 30+ **ElevenLabs** voice-over clips (prepared across multiple guard/protagonist/wife/narrator voices) and a 5-shot Sequencer master (`SequenceMaster`) exist in project content *(final wiring pending in the archived prototype build)*.
- **Windows Packaging Configuration:** Configured for Shipping builds (DirectX 12, Lumen GI/Reflections, Virtual Shadow Maps) with custom splash artwork (see [`prototype-config/`](prototype-config/)).

### Planned in the GDD (Not Yet Implemented in the Prototype)
- **Anchoring Pills & Risk/Reward Scoring:** Consuming pills to anchor reality / recover memories at the cost of a `-2` score modifier and lower final star rating.
- **Dynamic Diegetic To-Do List:** Physical task list whose handwriting and entries mutate or vanish without warning.
- **Runtime Fluid-Identity NPC Swapping:** Dynamic swapping of NPC 3D models, gender, and voices across loops while retaining conversation memory *(multiple voice variants were generated in ElevenLabs, but runtime model/voice-swapping logic is not yet implemented)*.
- **3D Positional Audio Navigation:** Spatialized wife's phone static, pink noise, and sensory audio cues guiding memory without visual markers.
- **4-Chapter Progression & Shifting Anomalies:** Full Tutorial / Início / Meio / Final chapter structure with L1/L2/L3 puzzles and relocating mall stores/ATMs.

---

## Repository Contents

- [`docs/Game_Design_Document.pdf`](docs/Game_Design_Document.pdf) — Complete 16-page Game Design Document (includes MDA analysis, level tables, difficulty curves, paper prototype photos, logo, and poster).
- [`docs/images/splash.png`](docs/images/splash.png) — Custom promotional splash banner used in the Unreal Engine build.
- [`prototype-config/`](prototype-config/) — Unreal Engine 5.7 project descriptor (`ZeroGame.uproject`), engine/input/packaging configs (`Config/*.ini`), and cross-platform Git LFS configuration (`.gitattributes`, `.gitignore`).

> [!NOTE]
> The full Unreal Engine binary archive is ~4.8 GB due to generated caches (`Intermediate/`, `DerivedDataCache/`, `Saved/`) and third-party asset packs (`RestaurantScene`, `VehicleVarietyPack`). This portfolio repository intentionally publishes the GDD, visual banner, and lightweight UE 5.7 project configuration—excluding generated build caches and third-party marketplace assets.

---

## Technologies & Tools Used

- **Game Engine:** Unreal Engine **5.7** (Blueprint-only; Enhanced Input, UMG Widgets, Blueprint Interfaces, Sequencer, Lumen, DirectX 12)
- **3D Pipeline:** Blender (`.blend`, `.fbx`, `.glb`) + Unreal/Fab asset packs (`RestaurantScene`, `VehicleVarietyPack`, UE5 `FirstPerson` / `LevelPrototyping`)
- **Voice Prototyping:** ElevenLabs (AI voice-over assets)
- **Version Control:** Git, Git LFS (Mac/Windows `.gitattributes`), GitHub Pull Requests
- **Design & UX:** Game Design Documentation (MDA Framework), physical paper prototyping & playtesting

---

## Credits & Attribution

- **Isabelle Maciel dos Santos** — Game Design, GDD Documentation, UX Paper Prototyping & Playtesting, Blender Asset Prep & Unreal Integration/Review
- **Joelington de Almeida Bernardo** — Unreal Engine 5.7 Blueprint Implementation, Level Assembly, Blender & Git LFS Setup
- **Laura Leão Corino** — Game Design, GDD Documentation & Project README
- Background photography credit on promotional poster/splash: **Carl Newton** (as credited in GDD p. 12).
