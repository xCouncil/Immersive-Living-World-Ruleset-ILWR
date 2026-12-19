# **Update 20261219 - ILWR V2.6**

**Tested with MiMo 2.6 Free/Pro, Muse Spark 1.3, Qwen 4 Max, Gemini 3.8, Gemini 4 Neon/Carbon, DS 4.0 Pro, DS 4.1 Flash Thinking**

## Summary of Changes:

- **Total System Instruction Context Reduced to 20k!!! ILWR Pipeline Files Context Reduced to ~12.6k! Core System Rules Context Reduced to ~4.7k! Addons Context Reduced to ~2.6k!**
- **Improved realism, anti-plot armor, and player agency/pacing control**
- **Improved scene structure, output limits, and incident execution**
- **Improved WNSE Plot Thread Direction to NPC Agenda planning**
- **Changed all mention of `Chain-of-thought` to `step-by-step` to prevent AIs thinking they are leaking their reasoning tokens**
- **Improved scene length and immersive narration**
- **Added Sample NPC Template (Recommended) & Different custom anime art styles with samples (See Github)**

## Files: [V2_20261219](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261219)

### ILWR-0-GAMEPLAY-LOOP
- Tighter wording, swapped CIL and SCTE; New pipeline is: [PIH] -> [CIL] -> [SCTE] -> [SO]

### PLAYER INPUT HANDLING [PIH]
- Tighter wording, Moved NPC Sorting into `[PIH]`, added new NPC Classification `AMB` for ambient NPCs, reduced MAX `[BG]` NPCs from `5` to `2` to prevent scene clogging while keeping it dynamic and immersive

### CHARACTER INTEGRITY LOCK [CIL]
- Moved & Renamed to Step #2
- Improved Epistemic Rules and Campaign Memory retrieval
- Reorganized Primary Audit to fit the new NPC Card Template

### SCENE CONTINUITY AND TIMELINE ENGINE [SCTE]
- Moved & Renamed to Step #3
- Added Realism, Pacing and Timekeeping gate for anti-plot armor & railroading prevention

### SCENE ORCHESTRATION [SO]
- Added Scene flow categories:
    - Normal Scene flow (Player Turn -> Foreground NPCs -> Background NPCs -> Ambient NPCs)
    - Incident Scene flow (Player Turn -> Incident -> Foreground NPCs -> Background NPCs -> Ambient NPCs)

### PROSE EXECUTION [PE]
- Condensed the core laws for tighter wording
- Added Start and End timestamp headers for anti-railroad/DM Timeskip
- Added Turn markers for better AI Scene Structure adherence
- Improved Narration and scene length with `PROSE LAWS`
- Changed `Prose Execution checklist` to `PROSE PRE-FLIGHT GATE` and improved `Prose Laws` for more immersive narration with turn-by-turn narration to counter AI shortened responses
- Added `ACTIVE TURN BINDING` to prevent the AI from treating the pre-flight as a boilerplate
- Added instructions to `Pause` the `WNSE` when in combat and resume from its last known state after combat

### WORLD AND NPC STATE ENGINE [WNSE]
- Changed `Macro plot status` to `Plot Direction` and `NPC Roster Goals` which feed directly into `NPC Agenda`
- Changed `NPC Agenda` to use the direction and goals to plan the `Next PT-Motivated Singular Action` preventing passive NPCs & AI Railroading/Futureskipping
- Improved INC impact by changing from `Player Colliding` to `Player Interrupting`
- Improved INC execution by pre-loading `NEXT TURN EXECUTING INCS (PRELOAD WITHIN 5 MINS OF SCHEDULE, OR IF SCHEDULE IS MISSED)`
- Removed Redundant instructions to cut down context

### CORE GAMEPLAY RULES
- Tightened wording and updated `Realism, Pacing and Timekeeping Restrictions` core laws

### ILWR-BOOTSTRAP
- Updated to match the latest format

### ILWR-ADDONS
- Tightened wording, added `RENOWN [RNW]` addon as a base for potential reputation systems

### Extra Preferences
- Updated Summary Preferences for Auto summary and manual summary
- Added NPC Template designed to work with the `[CIL]`
- Added Various Custom Anime Styles

---
Github for full packages:
https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR

---
# Latest Files Uploaded to discord (Synced with github):
https://discord.com/channels/1105664318332211252/1524010781216342077/1583873876851695628