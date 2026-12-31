# **Update 20261228 - ILWR V2.9**

**Tested with MiMo 2.6 Free/Pro, Muse Spark 1.3, Qwen 4 Max, Gemini 3.8, Gemini 4 Neon/Carbon, DS 4.0 Pro, DS 4.1 Flash Thinking**

## Summary of Changes:

- **Less reasoning, More Immersive Narration, Less context More Immersion for less context and scaffold output, more space for prose! Core Pipeline Context Reduced to ~12.3k!**
- **Improved Narration to be more compact and paced properly, focusing on tactile and physical sensory cues putting the player in the moment**
- **Added Improved NPC Status Tracking to ensure realtime sync**
- **Improved Plot Thread Ramifications to be Behavioral Drivers, updated sample plot thread**

## Files: [V2_20261231](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261231)

### PROSE EXECUTION [PE]
- Tightened `PROSE LAWS` to reduce context and improve immersion focusing on tactile & physical sensory cues
- Added Environmental detail pre-filling to reduce internal reasoning
- Merged NPC Action economy so dialog is better paced, more immersion, less yap

### WORLD AND NPC STATE ENGINE [WNSE]
- Added Background instructions for `World State Ramifications` to be behavioral drivers for NPCs
- Added (TimeX->TimeY) to NPC Tracker Current Status to keep them in realtime sync and better handle timeskips
- Updated the sample plot thread, `World State Ramifications` is recommended to include NPC behavioral shifts e.g. NPC1 is now actively trying to...

### Core Gameplay Rules
- Added optional `Response Length and Token Limits` to give instructions to keep internal reasoning minimal and use the scaffold as the scratchpad instead. Does **NOT** guarantee responses will be cutoff but the WNSE is designed to still be fine even if a response is cutoff due to the `NPC Agenda` being at the top

---
Github for full packages:
https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR

---
# Latest Files Uploaded to discord (Synced with github):
https://discord.com/channels/1105664318332211252/1524010781216342077/1588019021142425697