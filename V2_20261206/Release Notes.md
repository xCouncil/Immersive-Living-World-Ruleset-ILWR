# **Update 202601129 - ILWR V2.5**

**Tested with MiMo 2.5/2.6 Free/Pro, Muse Spark 1.3, Qwen 4 Max, Gemini 3.8, Gemini 4, DS 4.0 Pro, DS 4.1 Flash Thinking**

## Summary of Changes:

- **Tighter Gameplay loop, and core gameplay rules**
- **Improved Epistemic Boundaries and railroad prevention**
- **Improved Instructions for more immersive and fully fleshed out scenes**
- **Added WNSE Pausing during combat!**

## Files: [V2_20261129](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261129)

### ILWR-0-GAMEPLAY-LOOP
- Condensed Core Laws

### CORE GAMEPLAY RULES
- Tightened and renamed to `Combat, Dice Rolls, and skill checks`, `OOC Communication`, `Player Agency and Logic`, `Realism, Pacing and Timekeeping Restrictions`

## SCENE CONTINUITY AND TIMELINE ENGINE [SCTE]
- Better NPC Sorting based directly on player's input

## CHARACTER INTEGRITY LOCK [CIL]
- Improved Epistemic Rules, removing scene recaps focusing on realism and logic

### PROSE EXECUTION [PE]
- Removed nested `details` tabs to declutter
- Changed `Prose Execution checklist` to `PROSE PRE-FLIGHT GATE` and improved `Prose Laws` for more immersive narration with turn-by-turn narration to counter AI shortened responses
- Added `ACTIVE TURN BINDING` to prevent the AI from treating the pre-flight as a boilerplate
- Added instructions to `Pause` the `WNSE` when in combat and resume from its last known state after combat

### WORLD AND NPC STATE ENGINE [WNSE]
- Changed `[ILWR-WNSE-DB: PT & INC Synthesis & Developments]` to a strict macro status and roster goal `[ILWR-WNSE-DB: PT & INC Macro Plot Status & Roster Macro Goals]` to prevent railroding and reduce output tokens
- Changed `[NPC Agenda]` use `Macro Goal based Micro Motivation` for better step-by-step actions and prevent railroading

### ILWR-BOOTSTRAP
- Updated to match the latest format

## ILWR ADDON-AUTO UPDATE ENGINE [AUE]
- Moved to Footer, added instructions to save the current state of the WNSE in the character data when entering combat so it can be paused

## ILWR ADDON-COMBAT TRACKER [CT]
- Moved to Footer, added instructions to setup a turn 0 when entering combat

---
Github for full packages:
https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR