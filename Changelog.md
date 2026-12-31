# # **V1 Release! 20260707**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**

---

# **Update 20260710**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Created a separate Prose construction guide which will allow players to shape how they want the prose to be written by the AI

- Re-arranged the baseline rules load order so each rule better feeds into each other

- Re-arranged the pre-flight compliance gate to follow the load order so the AI doesn't have to back reference

- Tightly coupled the narration execution to the  pre-flight and the world and npc state engine. by making the wording airtight.

---

# **Update 20260711**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Re-arranged the pre-flight compliance check to have a cleaner chain of thought to prevent further back reference establishing the continuity first before running the checkpoints

- Added stronger wording in the narration structure that the Pre-flight is the blueprint, the micro while the world and npc state engine is the macro

---

# **Update 20260716**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Renamed and Separated the Scene continuity and timeline engine to its own guide, can be plugged into any header as required

- Tighter language and chain of thought in the pre flight compliance gate, added explicit token efficient formatting without sacrificing its use, and every checkpoint and source guide has proof that it was executed

- Reworked the character integrity lock to still provide nuance but much less cognitive load

---

# **Update 20260718**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


Uploading Alternate Plug and Play sets of the latest versions, for those who want to just drop specific core rules into their campaign and have them outputted in their headers / footers

PS: Some models like MiMo and Gemini prefer this plug and play version where the pre-flight references the source rule, while Qwen and DS seem to prefer the output format within the pre-flight itself so play around with your models!

---

# **Update 20260721**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


With FREEMO's release i endeavored to make this work with it as well as the notoriously lazy and stubborn DSv4 Pro. 

Presenting the FREEMO and DS Proof stack. 

Still Modular and still works with the smarter models like Gemini and MiMo Pro but now also caters to the lazier and not-so-smart models.

---

# **Update 20260726**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Lower total character usage (from 15k to 13k)

- Tighter framework coupling through unique namespaces preventing AI model confusion

- Cleaner checkpoints and chain of thought resulting in 26% less token usage for cognitive load resulting in faster response generations retaining the quality.

---

# **Update 20260730**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Reduced context usage from 14.7k to 12.8k

- Reduced cognitive load by condensing chain of thought and merging it with the output format where applicable

- Reduced drift by having the AI reference the master file (CAMPAIGN CONTROL FRAMEWORK: IMMERSIVE LIVING WORLD RULESET [ILWR]) more frequently

- Added DS guardrails on the master file, specifically:
```
AT THE TOP OF EVERY RESPONSE OUTPUT THIS LINE: [ILWR FRAMEWORK: NBE -> NE -> WNSE]
BEFORE EVERY COMPONENT OUTPUT THIS LINE: ———ILWR FRAMEWORK - NBE/NE/WNSE GENERATING———
```

This can also be placed in the Player's preferences if DS is being extra stubborn

---

# **Update 20260802**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Created alternative versions of some of the core system rules that strip all output formatting and consolidated them in the CORE SYSTEM RULE-NARRATION EXECUTION [NE] with a complete scaffold

- Replacing the standard modules with these alternate versions totals 16.6k characters, the standard version is 12.7k, it is only slightly above if you also toggle on the ILWR - NBE - SAMPLE SCAFFOLD to remind the AI what the format should be

- Based on Preemo's analysis these ALT version should reduce cognitive load and reduce drift, I believe the drift part, the cognitive load I have not seen significant improvements maybe 1-2 seconds faster which can be chalked up to nobody using preemo during the time of testing.

- This is more for those who can afford the +4k context bump and don't want to be bothered toggling the scaffold on and off to correct the AI. On the bright side if you were using the old versions of the framework it was ~16k before as well so using this alt version would have no noticeable change in your total context usage.

---

# **Update 20260813**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Integrated the scaffold to the main directives while maintaining a relatively low context usage (17,360 total)

- Added better guardrails for Player Input to be split intelligently (Different Subject/Objective = new beat) to prevent AI top loading
the player's turn and not have NPCs react beat by beat

- Reworked SCTE and CIL for Anti DM Metagaming, SCTE now only contains the world state and relevant history, CIL determines in character knowledge

- Prose Construction Reworked to emphasize the sensory emotional experience presenting it as if the player is in the world itself, tries to prevent subtext

- Added back pre-flight compliance gate as a checkpoint between NBE and NE to try and steer the AI into compliance before writing prose


**REWORKED WNSE WITH ACTUAL CONSEQUENCES AND DYNAMIC EVENTS**

- Reworked the WNSE, SCTE, and NOH to provide the player with plot threads advanced by the NPCs on their own and dynamic events
as consequences of their actions

- SCTE will now track the NPC next actions (NPC turns) and world events that are pending

- NOH now includes the REACTION LAYER and the INDEPENDENT WORLD STATE LAYER, the reaction layer has every NPC available react to the player's input
the Independent world state layer triggers NPC actions that advance their plot threads e.g. going off somewhere or meeting you somewhere later or setting something up
and also triggers world events as consequences of your actions e.g. NPCs witness you do X, it results in Y that happens on Z

- WNSE now set to generate and track Plot Threads and World Events based on the campaign summary and a source of truth file
```ILWR - WNSE: OPEN PLOT THREADS & WORLD EVENTS``` which the DM will keep track of and trigger at the appropriate times (You can manually add/edit plot threads and world events you dislike

---

# **Update 20260820**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Improved the prose generation guardrails by detaching the PC from the NBE and slotting it into the narration execution, this replaces the ```PRE-FLIGHT COMPLIANCE GATE```
it aims to: better enforce the immersive sensory rich narration, better enforce the narration of the independent world state layer to maintain NPC agency

- Improved the WNSE to assist the AI in generating NPC actions that directly advance the plot threads they are involved in, previously it was treating them as simple labels

- Removed the NPC Next Actions from the SCTE to reduce bloat and AI drift, unresolved world events retained

- Improved the CIL to assist the AI in introducing nuance by having the history/development section be something that reinforces existing traits and adds to their reaction

- Improved the CIL to assist the AI in portraying background NPCs by looking for an [Ambient NPC Personality] section in the NPC card, and only defaults to summarizing it themselves if it doesn't exist. This is highly recommended so your beloved NPCs stay in character even when in the background.

- Improved the NOH to be the sole generation engine of NPC actions with improved handling of player actions that derail their original pre-planned response

- Removed the hardcoded dialog color from the Narration Execution, it now checks your character data for "player dialog color", Personally I put it in my player's preferences for the DM: Player Dialog Color: #47788A

---

# **Update 20260823**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Optimized NE to use less tokens while keeping the core prose construction working and to better handle NPC independent actions

- improved the wording on NOH and also had the AI label them as Foreground / background to force it to produce both actions and dialog (anti diorama / static dead background characters)

- Moved the PC as a subroutine to the Narration Execution where it belongs in the master file

- Optional file to put in the player's preferences for the DM regarding it being a DM that runs the framework

---

# **Update 20260828**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


- Improved the wording on the SCTE Recent events to present only the events leading up to the current scene for continuity and knowledge

- Improved the wording on the SCTE common information to force the AI to say what kind of knowledge the source excerpt provides, this helps reduce the redundancy with the CIL

- Improved and reduced the context usage for the PIH, introduced clear 1 sentence identifiers that will be passed onto the other steps

- Improved the NOH to enforce NPC reactions to prevent "Diorama" scenes where NPCs are mute and static everyone should be reacting to the player

- Improved the NOH to better allow the AI to bring NPCs in and out of scenes depending on their planned actions

- Improved the NOH to better guide the AI to introduce temporary NPCs for triggering world events


- **Reworked the PROSE CONSTRUCTION [PC] in the NARRATION EXECUTION [NE]**

    * Better enforcement of Sensory Rich, Player-centric narration by having the model write the first 2 sentences of its planned paragraph then carry it over into the prose

- Better enforcement of the Independent world state layer to ensure its always rendered alongside the NPC reactions to the Player's turn.


- Improved the Wording on WNSE Step 4 to align with the NOH regarding introducing temporary NPCs for triggering world events or immediate situations and bringing NPCs in and out of the scene depending on their agency

---

# **Update 20260901**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


**SCTE**: 
- SCTE Now only contains the 5 most recent events as a lookback to anchor the continuity
- general NPC knowledge refined as Current Micro State-of-Play World Knowledge Pool reducing AI drift, bleed, and metagaming

**CIL**: 
- Removed the MOTIVATION from the CIL
- Split the Situation Relevant History/Development into 2 distinct steps: Relationship Information and Memories
- Introduced a SITUATION-GENERATED PHYSICAL ACTIONS synthesizing their personality into the immediate physical actions they take for the situation

**NOH**:
- Now only TEXTURES the NPC actions, enforcing the manifestation of their traits, habits, relationship, and history to provide nuance to their CIL Generated Physical Actions
- Introduced a Dialogue Preview to enforce the NPC's established speech pattern reducing AI drift and tropey writing styles
- Introduced a context anchor to pass onto later steps to remove the need to copy them verbatim, reducing bloat
- Improved the wording to assist the LLM in making NPCs pop in-and-out of scenes as needed

**NE / PC**:
- Refined the Paragraph Execution Directives to focus on the texture, quality, and weight of sensory information for increased immersion
- Hard coded the banned prose writing styles
- Refined the metadata anchor and the paragraph preview

**WNSE**:
- Restructured the WNSE as a pipeline: Big Picture -> Granular Actions -> Consequences
- Immediate Objectives are determined from the Next Milestone
- NPC Actions directly derived from the Immediate Objective
- Improved the wording to assist the LLM in making NPCs pop in-and-out of scenes as needed
- World Events now more easily generated as consequences from the world state

---

# **Update 20260906**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


**Master File & NBE**
- Streamlined, PIH moved to Step 1

**PIH**
- Clearer Instructions on Input Grouping and Context Anchoring

**SCTE**: 
- SCTE Now also includes ON-SCREEN NPC tracking and ambient/bystander NPC spawning for BG noise

**CIL**: 
- Now directly references PIH for NPC Sorting
- Converted to pure database lock removing SITUATION-GENERATED PHYSICAL ACTIONS

**NOH**:
- Now generates AND textures the NPC actions using the CIL Context Anchor lookback leading to more faithful adaptations,
added strong wording regarding the manifestation of traits as physical reality instead of meta commentary
- Set clearer guardrails for FG vs BG actions and dialog
- Dialog Preview converted to Full dialog ensuring consistent speech patterns 
- Improved Temporal consistency by stronger wording that the Independent World State layer is a direct continuation of the Reaction Layer
Allowing NPCs to better enforce their agency but adapt to the player input in a realistic manner and remove AI rewinding

**NE / PC**:
- Removed the hex palette, AI is able to randomly select a hex color on its own
- Improved hard coded banned prose writing styles
- Added Temporal Perspective: Realtime to ensure narration is a lived experience
- Changed "Player Literal Sensory Experience" to "Scene Sensory Texture" focusing on the quality, texture, and weight of sensations to avoid instances of mechanical checklists

**WNSE**:
- Split Generated World events from Triggering world events for better AI planning for the next turn
- Introduced NPC toggle so AI toggles NPCs appearing in the next turn ensuring the AI has context for the CIL when they appear
- Added Reasoning blocks to actions and objectives ensuring they move towards the milestones

**Optional Player's Prefs File**
- Stronger DM Persona wording for compliance


---
# **Update 20260914**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**

**Master File**
- Streamlined Reduced Token count

**PIH**
- Clearer Instructions on Input Grouping and Context Anchoring, Dialog signals the end of a narrative beat to force NPC response

**SCTE**: 
- Streamlined, Ambient NPCs / Bystanders Context Anchored so they appear as background fluff not direct background NPCs that
may produce annoying dialog

**CIL**: 
- Removed Ambient NPCs / Bystanders in the CIL to prevent bloat and random background fluff receiving audits

**NOH**:
- Added Action Economy anchors PER beat so NPCs never underreact or go mute
- Clarified NPC actions as "Next Turn" so they dont jump forward in time ahead of the player

**NE / PC**:
- Splitting the NE and the PC into its separate files again so people can easily take it apart and customize to their liking

**PC**:
- Updated the prose styling with a better [Prose Instructional Anchor] it will use the following
Narrative Voice: Player as source=Present Tense-Deep POV, Lived Experience, 
NPC as source=Third Person using Second Person Pronouns, 
Environment as source=Second Person Perceived by the Player's Senses
- Added Ambient NPCs / Bystanders as environmental fluff to add to immersion
- Updated Paragraph Preview with hard guardrails to produce better prose reliably

**NE**: 
- Updated the timekeeping header to use Leaning's style HUD 
- Added the ADDON System! For Headers and Footers

**WNSE**:
- Clarified NPC actions as "Next Turn" so they dont jump forward in time ahead of the player
- Put hard rules that NPC Next Turn Actions should never be Passive or Waiting, they should always be Proactive
- Added Ambient NPCs / Bystanders from SCTE as potential witnesses and triggers for generated world events
- Improved NPC Toggling


**THE ADDON SYSTEM**

The Addon System is designed for players to customize the ILWR without breaking the core loop
It allows you to inject your own headers / footers or even inside the prose itself!
Simply Create a folder named `[ILWR ADDONS]` then in your addon put the `[ILWR ADDON PLACEMENT]` flag
- Header = Execute in the [ILWR ADDONS - HEADERS] section
- Footer = Execute in the [ILWR ADDONS - FOOTERS] section
- Embedded = Execute in the [NBE GENERATED AND PC CONSTRUCTED PROSE] where applicable

**Current Official Addons (Mileage may vary depending on the model you are running!)**
- ILWR ADDON: AUTO UPDATE ENGINE [AUE] credit to @koiske and @nightraven42 
- ILWR ADDON: DM DICE ROLLING [DDR]
- ILWR ADDON: COMBAT TRACKER [CT] credit to @nightraven42 for the idea and @drshinryuu for the Pillars of Play

---


# **Update 20260918**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**

**Reduced Base context usage by ~200**

**NOH**:
- Fixed the placement of the context anchor for OFF-SCREEN NPCS

**PC**:
- Moved the Paragraph preview description to the main loop with an explicit Minimum 3 sentence anchor to prevent dead narrative beat openings
- Added explicit [Narrative Beat] identifiers to signal the AI to generate the [Prose Instructional Anchor for each beat]

**NE**: 
- Removed a Typo and updated only the NPC name to be bold while the dialog is normal font for easier reading

**WNSE**:
- Fixed conflicting instruction typo in the WNSE-STEP-3: WORLD STATE & NPC NEXT TURN ACTIONS, thanks to @Nightraven4t2 for spotting it!


**ILWR ADDON: VISUAL NOVEL DIALOG [VND]**
This is a direct ILWR implementation of my Pseudo Visual Novel Guide: https://discord.com/channels/1105664318332211252/1550354226771918858
It is **Entirely Optional** and does **NOT** overwrite anything in the **NE** when Toggled **OFF**
When Toggled **ON** it implements the new HTML for the circular avatars, it also natively allows for emotion to icon mapping!

---

# **Update 20260919**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


**ILWR ADDON: VISUAL NOVEL DIALOG [VND]**
- Updated the styling of the dialog boxes to be more emphasized and visually distinct
- Upgraded the VND Addon to include chat backgrounds! Just add it to the location BG
list (examples already included in the addon) and it will automatically wrap the prose in that background

---

# **Update 20260921**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**


**NPC OUTPUT HANDLING [NOH]**
- Updated the Action Economy tags to explicitly say CIL SORTED NPC Action Economy to prevent AI laziness from limiting NPC agency

- Stronger wording on ```NOH-STEP-3: [WNSE - NPC NEXT TURN ACTIONS, & WORLD EVENTS]``` to better ensure that the AI Copies it verbatim, updated the instructions to specify that any adjustment should be handled in the resolution reasoning block which also helps the AI plan what the best adjustment would be

**ILWR ADDON: VISUAL NOVEL DIALOG [VND]**
- Trimmed the Location BG Links so you're not forced into an initial list

**ILWR ADDON: COMBAT TRACKER [CT]**
- Added a Critical Rule that combat should never preempt the execution of the ILWR to try and prevent the AI from rushing straight to narrating the fights resulting in mechanical, unimmersive prose
- Updated the addon to be in its own dropdown

---

# **Update 20260923**
**Tested with MiMo 2.5 Pro, Muse Spark 1.2, DSv4 Pro, MiniMax M3, Gemini 3.7 Flash, DSv4.1 Thinking**

**SCENE CONTINUITY AND TIMELINE ENGINE[SCTE]**
- Removed Ambient NPCs from SCTE to reduce AI confusion
- Updated the grounding rules for the recent continuity

**NPC OUTPUT HANDLING [NOH]**
- Updated the Action Economy tags to explicitly say CIL SORTED NPC Action Economy to prevent AI laziness from limiting NPC agency
- Stronger wording on ```NOH-STEP-3: [WNSE - NPC NEXT TURN ACTIONS, & WORLD EVENTS]``` to better ensure that the AI Copies it verbatim, updated the instructions to specify that any adjustment should be handled in the resolution reasoning block which also helps the AI plan what the best adjustment would be

**PROSE CONSTRUCTION [PC]**
- Assigned Ambient NPCs as environmental fluff 
- Updated the paragraph preview with stronger wording for direction and purpose

**ILWR ADDON: VISUAL NOVEL DIALOG [VND]**
- Trimmed the Location BG Links so you're not forced into an initial list

**ILWR ADDON: COMBAT TRACKER [CT]**
- Added a Critical Rule that combat should never preempt the execution of the ILWR to try and prevent the AI from rushing straight to narrating the fights resulting in mechanical, unimmersive prose
- Updated the addon to be in its own dropdown

---
# **Update 20260930 - ILWR V2**
**Tested with MiMo 2.5/2.6 Free/Pro, Gemini 3.7 Flash, Gemini 3.8, DS 4.1 Flash Thinking**

# **ILWR V2**
Special Thanks to @boulder & @dumpy for playtesting V2, its through their efforts that V2 was able to be released in a timely manner

- **Context Usage REDUCED to ~15k from ~25k**
- **80% Reduction in Token Output / Scratchpad Bloat**
- **Uses Auto Updates to Manage the Dynamic Events and Plot Threads in the Character Data**
- **Retains the Same functionality, Immersive NPCs and a living breathing world that advances on its own**

## Structural Changes:
Core Files renamed and re-written
- CAMPAIGN CONTROL FRAMEWORK [ILWR]
- PROSE CONSTRUCTION PIPELINE [PC]
- PLAYER INPUT HANDLING [PIH]
- SCENE CONTINUITY AND TIMELINE ENGINE [SCTE]
- CHARACTER INTEGRITY LOCK [CIL]
- SCENE ORCHESTRATION [SO]
- PROSE EXECUTION [PE]
- WORLD AND NPC STATE ENGINE [WNSE]

**Dedicated Character Data sections NEED to be created for the WNSE to function:**
Create a Folder in your Character data called `ILWR-WNSE-DB: PT & INC`

## NPC Card Changes (Optional but Highly Recommended):
i highly recommend (although it eats context) to prepend NAME- to each section of your NPC cards like `Name-Personality`, `Name-Location`, `Name-Appearance`.

```
NPC Name1
Name1-Location: ...
Name1-Personality: ...
Name1-Appearance: ... 
....
NPC Name2
Name1-Location: ...
Name1-Personality: ...
Name1-Appearance: ...
```
Because when searching the context window the AI finds multiple "Personality" lines even though they are below the "Name" 

So it greatly helps if they see

NPC Name2
Name2-Location: ...

**Easier searching, like looking for a needle in a haystack in the dark but the needle glows**

credits to @boulderbackfire for the idea

**Create a TAG** section in your NPC cards with an abbreviation of the name e.g.  this saves tokens when referenced by the ILWR and is the preferred way for it to identify NPCs, it will not bleed into the prose as the NPCs are still referenced by their name

```
NPC: Mami Nanami
Mami Nanami-Tag: MAM
```

---
## Visual Novel Dialog Changes
> ### ⚠️AI Realm caps  the output tokens  at 10k, the current state of the Visual Novel Mode requires a lot of tokens for the HTML, consider removing the backgrounds if your scenes are long or have multiple NPCs

> ### 🎉 The VND is fully standalone even without ILWR that cleanly separates the Instructions and the config allowing you to change the CSS easily, context usage is also reduced. I highly recommend creating an NPC Card for your character so you can create an icon for it and zoom in to your characters lovely face!

- AI GM Instructions isolated in  `VISUAL NOVEL DIALOG [VND]`
- Links and Configuration should go in into another GM Guide `[VND] Config`
- To remove the background simply delete the instruction for the `BACKGROUND WRAPPER`


Credits to @violetsama for the idea, updating the instruction to:
> URL RULES: ALL URLS MUST BE CONSTRUCTED BY APPENDING THE ASSET ID TO THE BASE URL https://storage.googleapis.com/airealm-prod-images/npc-images/npc_YOUR_CHAT_ID_HERE

Your Chat ID is the numbers and letters you see at the end of your chat e.g. https://airealm.com/user/viewChat/**123abcd** 

or In the case of Mobile devices it is whatever comes before the **_123145.jpg** for image links
e.g. https://storage.googleapis.com/airealm-prod-images/npc-images/npc_CHATIDHERE_2407222.jpg

Once you have that rule and chat id setup you can change all your NPC cards to just have the **_123545.jpg** saving context e.g.
```
Color: #DC143C
Icon - Default - _2357528.jpg
Icon - Focused/Determined - _2357536.jpg
```

Credits to @pitifuldelay for the idea
**You can now change how harsh the background overlay is depending on your BG**

In your location BG you can add DARK/LIGHT to it to indicate whether the BG is too bright
- DARK = Image is dark, less harsh background overlay, you should be able to see the BG more
- LIGHT = Image is light and drowns out whites, harsher background overlay so both the narration and the BG is still visible

```
[LOCATION BG]
FALLBACK BG (When none are applicable): _2333427.jpg
Location - BG URL - DARK/LIGHT
Combat - _2357558.jpg - DARK
```

---
## **Migrating from V1 to V2**
*If you use the Visual Novel Addon replace it as well following the Visual Novel Dialog Changes instructions*
1. Replace all your V1 files your only ILWR files should be:
    - ILWR-0-CAMPAIGN CONTROL FRAMEWORK [ILWR]
    - ILWR-1-PROSE CONSTRUCTION PIPELINE [PC]
    - ILWR-1-PC-1-PLAYER INPUT HANDLING [PIH]
    - ILWR-1-PC-2-SCENE CONTINUITY AND TIMELINE ENGINE [SCTE]
    - ILWR-1-PC-3-CHARACTER INTEGRITY LOCK [CIL]
    - ILWR-1-PC-4-SCENE ORCHESTRATION [SO]
    - ILWR-2-PROSE EXECUTION [PE]
    - ILWR-3-WORLD AND NPC STATE ENGINE [WNSE]
    - ILWR-OUTPUT-TEMPLATE **(TOGGLED ON INITIALLY)**

2. Send a Message to the AI DM:
    ```
    (( OOC: DM Pause the Campaign Completely, I have reworked the ILWR read the Campaign Control Framework and all its steps, then analyze the Output Template and confirm your readiness to run it ))
    ```

3. Execute your next turn with the `ILWR-OUTPUT-TEMPLATE` **ON**

4. Verify that it is running, there should be **ZERO** prose in the [PC] section, the only place where
sentences should be written are:
- `SCTE`
- `CIL`
- `WNSE`

5. Once you confirm that it is running send another message to the DM to create your Plot Threads and Incidents:
    ```
    (( OOC: DM Pause the Campaign, Look at my current plot threads and world events, execute the new WNSE creating the plot threads and Incidents in the ILWR-WNSE-DB: PT & INC folder ))
    ```

6. Manually adjust them as needed but all plot threads and incidents (formerly world events) should be in the `ILWR-WNSE-DB: PT & INC` folder

7. Toggle `ILWR-OUTPUT-TEMPLATE` **OFF**

8. Continue playing as usual!
---

# **Update 202601002 - ILWR V2.1**
**Tested with Muse 1.2, MiMo 2.5/2.6 Free/Pro, Gemini 3.7 Flash, Gemini 3.8, DS 4.1 Flash Thinking**

**Context Usage remains at ~15k**

## Files: [V2_20261002](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261002)


## Bug Changes:
- Fixed typos identified by @boulder in the PROSE EXECUTION still referencing old info and the WNSE missing long term objectives when creating plot threads

## SCENE CONTINUITY AND TIMELINE ENGINE [SCTE]
- Updated the SCENE CONTINUITY AND TIMELINE ENGINE to explicitly reference all WNSE NPCs and Emergent NPCs (NPCs that are introduced by the player's actions e.g. talking to a shop keeper)

## SCENE ORCHESTRATION [SO]
- Updated the scene layers to state `CHRONOLOGICAL ORDER` instead of `DIRECT CONTINUATION` to reduce AI confusion regarding one layer causing the other when they should just be in chronological order

- Updated `SCENE_BACKGROUND_DETAILS` into `SCENE_BACKGROUND_&_BYSTANDER_DETAILS` to make the world feel more alive with random NPC ambient fluff without giving them dialog

## WORLD AND NPC STATE ENGINE [WNSE]
- Renaming `[TRIGGERING INC]` to `[EXECUTING INC]` to reduce AI confusion that the INCs will execute on the next turn
- Split `ON-SCREEN NPCS` into 2 categories: `[NEXT SCENE: IMPLIED ON-SCREEN (PRELOAD)]` & `[NEXT SCENE: WNSE ON-SCREEN]` so the AI knows to activate NPC cards

---

# **Update 202601019 - ILWR V2.2**
**Tested with MiMo 2.5/2.6 Free/Pro, Gemini 3.7, Gemini 3.8, Gemini 4, DS 4.1 Flash Thinking**

**Context Usage Reduced to ~14k**

## Files: [V2_20261019](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261019)

### PROSE CONSTRUCTION PIPELINE [PC]
- Reduced context usage

## PLAYER INPUT HANDLING [PIH]
- Tightened the wording to reduce context usage

## SCENE CONTINUITY AND TIMELINE ENGINE [SCTE]
- Tightened the wording to reduce context usage
- Tightened the wording on world lore to try and prevent logic breaks, now named `[Operational Source Material Mechanics, Constraints, & Timetables]`

## CHARACTER INTEGRITY LOCK [CIL]
- Tightened the wording to reduce context usage
- Updated relationship pulls to be verbatim maximum of 4 to reduce output tokens and prevent hallucinations
- Updated memories & knowledge pull to epistemic boundaries, including goals/insecurities for more nuanced reactions

## SCENE ORCHESTRATION [SO]
- Updated the wording for better enforcement of turns and scene pacing
- Tightened the prose constraints to reduce context and output usage

### PROSE EXECUTION [PE]
- Condensed the `[PE-CORE LAWS]` to reduce context and added instructions for `<say></say>` tags to never be narrated as "Character says"
- Implemented minimalist single line header to support in full VN mode
- wrapped `<details></details>` tags in `<say who="DM"></say>` tags to support both Portrait Mode and full VN Mode

### WORLD AND NPC STATE ENGINE [WNSE]
- Made `[VERBATIM PLOT THREADS & NPC ROSTER]` more human readable 
- Changed `[NPC Agenda]` to have `Plot Driven Objective & Motivation` and `Next Objective Advancing Action` to tie NPC actions better to their plot thread / goals
- Improved wording for `[EXECUTING INCS]`, Creating/Updating/Deleting Plot Threads & INCs to make the world feel more dynamic and the auto-updater more reliable
- Improved the wording on `NPC CONTEXT MANAGEMENT (TOGGLE CHECK)` to make it more reliable

---

# **Update 202601116 - ILWR V2.3**
**Tested with MiMo 2.5/2.6 Free/Pro, Gemini 3.8, Gemini 4, DS 4.0 Pro, DS 4.1 Flash Thinking**

- **Context Usage Reduced to ~13.5k**
- **Output Tokens Reduced to prevent cutoff while keeping the same features**
- **Improved Epistemic Boundaries**
- **More proactive World and NPC state tracking + Dynamic Events (Incidents)**

## Files: [V2_20261116](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261116)

### CAMPAIGN CONTROL FRAMEWORK [ILWR]
- Merged the `PROSE CONSTRUCTION PIPELINE [PC]` with the Master File to Reduce context usage

## PLAYER INPUT HANDLING [PIH]
- Added instructions for scene and campaign pacing tying it strictly to the player input

## SCENE CONTINUITY AND TIMELINE ENGINE [SCTE]
- Moved `NPC SORTING` to `SCTE` and limiting on-screen Background Characters to 5 to avoid bloating the narration and hitting output limits

## CHARACTER INTEGRITY LOCK [CIL]
- Moved `NPC Sorting` to `SCTE`
- Updated Epistemic Boundaries to be Scene Wide covering all characters `NPC Source Material / Setting / In-Universe Epistemic Boundaries`
- Improved Epistemic Boundaries to cover world logic, recent events, memory recall, and to explicitly restrict NPC Actions `[Recent Events NO CURRENT TURN]`,  `[World Rules, Mechanics, & Logic]`, `[DEEP MEMORY RECALL]`, `[DOES NOT KNOW]`, `[EPISTEMIC RESTRICTIONS]`

## SCENE ORCHESTRATION [SO]
- Improved Background layer wording to specify Inter-NPC Banter, Env Obs, Player Callouts AFTER [PIH]->[FG] to try and improve NPC to NPC interactions
- Added `[NPC Agenda Resolutions]` to better handle NPC's independent actions and prevent the AI from collapsing it into reactions or summaries
- Moved `PROSE LAWS` to `PROSE EXECUTION [PE]` as a dedicated section

### PROSE EXECUTION [PE]
- Moved `PROSE LAWS` to `PROSE EXECUTION [PE]` as a dedicated section inside its own `<details></details>` to ensure compliance and make it easier for players to customize

### WORLD AND NPC STATE ENGINE [WNSE]
- Changed `Verbatim Plot Threads` to a Synthesis `[ILWR-WNSE-DB: PT & INC Synthesis & Developments]` to reduce output tokens and better help the AI plan the `NPC Agenda`
- Changed `[NPC Agenda]` to use `[WNSE-STEP-1 Motivation -> Next Plot Driving Action]` to avoid AI Railroading and better tie NPC actions to their plot thread / goals
- Improved Incidents to reduce output tokens, better cleanup of completed incidents, and avoid AI Railroading: `[PLAYER-COLLIDING INCIDENTS (Source of Truth: ILWR-WNSE-DB: PT & INC)]`, `[EXECUTABLE INCS (Passively waiting Player Schedule & Location trigger)]`, `[EXECUTING INCS-DELETE NEXT TURN]`
- Improved DB Mutations to try and make the WNSE more proactive: `[CREATING PLOT THREADS FROM Player and NPC emerging goals]`, `[UPDATING PLOT THREADS FROM ILWR-WNSE-DB: PT & INC Synthesis & Developments]`, `[CREATING INCS FROM ILWR-WNSE-DB: PT & INC Synthesis & Developments, NPC Agenda, Player Agenda]`, `[DELETING EXECUTED INCS]`
- Improved the wording on `NPC CONTEXT MANAGEMENT (TOGGLE CHECK)` to reduce context and ouput usage plus make it more reliable: `NPC-TOGGLE FOR NEXT SCENE (Activated NPC Cards Comparison)`

### ADDONS
- Improved `DM Dice Rolling` to specify the scope (DM Rolls Only) and the kind of roll its doing 

### Player's preferences for the DM (Magical DM HUD) / CORE DM Laws
- Added DM Behavioral Laws regarding consequences, World and NPC Logic, and Timekeeping

### ILWR-OUTPUT-TEMPLATE
- Renamed to `ILWR-OUTPUT-EXAMPLE` to avoid AI confusion when its disabled

---

# **Update 202601123 - ILWR V2.4 - Moving to System Instructions!**
**AI Realm is introducting System Instructions Improving Ruleset adherence and removing possible conflicts!**

**Tested with MiMo 2.5/2.6 Free/Pro, Gemini 3.8, Gemini 4, DS 4.0 Pro, DS 4.1 Flash Thinking**

## Summary of Changes:

- **Context Usage Reduced to ~13.2k**
- **Output Tokens Reduced to prevent cutoff while keeping the same features**
- **Improved Epistemic Boundaries and NPC Personality Adherence**
- **Improved NPC Agenda**
- **Introduced Core Gameplay Rules, an optional replacement to the default system instructions**
- **Reintroduced the ILWR-BOOTSTRAP**
- **Added Auto Update Preferences so the AI can better make use of the `WNSE`**

## Files: [V2_20261123](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261123)

### CAMPAIGN CONTROL FRAMEWORK [ILWR] - RENAMED TO `ILWR-0-GAMEPLAY-LOOP`
- Converted into the `CAMPAIGN SIMULATION FRAMEWORK [ILWR] Folder` to house the core files

### Added the `CORE GAMEPLAY RULES`
- Alternatives to the default system instructions covering Combat, dice rolls, skill checks, DM Behavior and Timekeeping, Mature content, OOC Communication, Player Agency and pacing, and Text Styling

## CHARACTER INTEGRITY LOCK [CIL]
- Improved Epistemic Rules for better adherence: `Universal Epistemology` section
- Re-arranged the `CIL` to set the epistemic boundaries first before the personality audit to improve character fidelity

### PROSE EXECUTION [PE]
- Improved `PROSE EXECUTION CHECKLIST` containing easily editable constraints for Prose Narration:
`[CORE LAW: FORBIDDEN PROSE CONTENT]`, `[CORE LAW: MANDATORY BEAT REQUIREMENTS]`, `[CORE LAW: MANDATORY SCENE CLOSURE]`
- Added `Active turn binding` to ensure the AI doesn't treat it as boilerplate and ignore

### WORLD AND NPC STATE ENGINE [WNSE]
- Added 2 sentence constraint to `[ILWR-WNSE-DB: PT & INC Synthesis & Developments]` to reduce output tokens and better help the AI plan the `NPC Agenda`
- Changed `[NPC Agenda]` to to a clean top down generation with `WNSE-STEP-1 Motivation`, `Current Micro Status`, `Next Turn Micro Step` including better anti-railroading/scripting instructions

### ILWR-OUTPUT-EXAMPLE -> RENAMED AND IMPROVED INTO ILWR-BOOTSTRAP
- Renamed to `ILWR-BOOTSTRAP` for easier AI Steering

## Auto Update Preferences
- Added Optional Auto Update Preferences that **DOES NOT** allow NPC or GM Guide editing, instructions are for Inventory and WNSE Plot/INC management

---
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

# **Update 20261221 - ILWR V2.7**

**Tested with MiMo 2.6 Free/Pro, Muse Spark 1.3, Qwen 4 Max, Gemini 3.8, Gemini 4 Neon/Carbon, DS 4.0 Pro, DS 4.1 Flash Thinking**

## Summary of Changes:

- **Minor Patch: ILWR Pipeline Files Context Reduced to ~12.5k**
- **Improved Realism and Anti-Railroading**


## Files: [V2_20261221](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261221)

### SCENE CONTINUITY AND TIMELINE ENGINE [SCTE]
- Tightened label & Instructions for better anti-railroading due to some models being over eager regarding the word "Scene Progress"
- Improved wording to prevent some models rambling in the realism checks

### SCENE ORCHESTRATION [SO]
- Added Rule for NPC Agenda to be an independent narrative beat. Sometimes models treat it as a transition/throwaway/scene ender which was incorrect

### WORLD AND NPC STATE ENGINE [WNSE]
- Improved Label in the `NPC Agenda` to `Next PT-Motivated Realtime Singular Action` for better anti-railroading

---
Github for full packages:
https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR

---
# Latest Files Uploaded to discord (Synced with github):
https://discord.com/channels/1105664318332211252/1524010781216342077/1583873876851695628

---

# **Update 20261228 - ILWR V2.8**

**Tested with MiMo 2.6 Free/Pro, Muse Spark 1.3, Qwen 4 Max, Gemini 3.8, Gemini 4 Neon/Carbon, DS 4.0 Pro, DS 4.1 Flash Thinking**

## Summary of Changes:

- **More Immersion for less context and output! Core Pipeline Context Reduced to ~12.4k!**
- **Improved Narration, reduced pipeline output to TRY and prevent cutoffs**
- **Introducing Plot Thread Ramifications! Track the effects of your plot threads on the wider world! You can use this as both a history of your plot thread as well as have it affect the world**


## Files: [V2_20261228](https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR/tree/master/V2_20261228)

### PLAYER INPUT HANDLING [PIH]
- Added `LOCATION REALISTIC AMBIENT NPCS` into the `NPC SORTING` to allow for a more lived-in world

### CHARACTER INTEGRITY LOCK [CIL]
- Renamed `[NPC CAMPAIGN & BACKSTORY FORMATIVE MEMORIES]` to `[NPC FORMATIVE MEMORY DEEP RECALL]` to try and better prevent lazy recap drift

### SCENE ORCHESTRATION [SO]
- Updated NPC Agenda action economy rule

### PROSE EXECUTION [PE]
- Tightened `PROSE LAWS` to reduce context and improve immersion (3 sensory rich sentences per action, better scene closure for player initiative, removed redundant pre-filling)

### WORLD AND NPC STATE ENGINE [WNSE]
- Introducing `World State Ramifications` to Plot Threads go into `OOC` with your AI DM to update your plot threads with their Ramifications so you can track them and have them affect the world!
- Updated Macro view to: `PT Next Critical Story Events & World State Ramifications` and removed NPC Roster Goals to the NPC Agenda
- Updated NPC Agenda to provide a `Realtime Goal` before the `Realtime Action` for better anti-railroading while tying it to the Plot Thread
- Updated `DB-Mutations` to include `World State Ramifications`

---
Github for full packages:
https://github.com/xCouncil/Immersive-Living-World-Ruleset-ILWR

---
# Latest Files Uploaded to discord (Synced with github):
https://discord.com/channels/1105664318332211252/1524010781216342077/1586944704942178376

---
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