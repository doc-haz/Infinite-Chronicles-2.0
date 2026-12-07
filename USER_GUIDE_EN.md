# Infinite Chronicles 2.0 — Complete User Guide

*International RC2. The same standalone memory system is used in both play configurations. This handbook is written in English; your campaign itself may be narrated and archived in another language.*

## 1. What is Infinite Chronicles?

Infinite Chronicles is an AI-assisted role-playing framework, not an installed video game and not a standalone model. You and your game master tell a story together. You control your player character (PC); the GM runs NPCs, locations, conflicts and the evolving setting. The system also prescribes how important decisions, character changes, hidden knowledge, source records and save points should be managed.

It supports solo and group storytelling, pure narrative games, hybrid play, and tabletop rules when the needed rules are actually available. A central master prompt works on its own. Advanced modules and Python tools can provide numerical random dice and more stringent file validation in capable environments.

**The core philosophy:** You own your story and your archives. A chat's memory window is not a substitute for saved data. No prompt creates persistent background automation or hidden access to your device.

## 2. What is in the package?

| Path | Function |
|---|---|
| `README.md` | Concise introduction and two setup routes |
| `INFINITE_CHRONICLES_MASTER_PROMPT.txt` | **The single official master**; includes complete standalone A1–A13 canon/saving rules |
| `MODULE_REGISTRY_RC1.json` | Authoritative index of optional modules and scripts |
| `modules/` | Written GM protocols M00–M14 |
| `tools/` | Executable Python examples, engines and self-tests |
| `templates/` | Starting structures for character sheets, canon, NPC knowledge, archive, quests, etc. |
| `examples/` | Fictional examples and test fixtures |
| `guides/` | This guide, quick start, full-system setup, command reference and troubleshooting |
| `reports/` | Release checks and honest limits |
| `SHA256SUMS.txt` | SHA-256 checksums for all packaged files except the checksum list itself |

Historical compatibility material inside `modules/` and `tools/` is not a second active master. Do not paste multiple master versions or old integration patches over the authoritative master prompt.

## 3. Choose A or B

### A. Master Only — easiest and self-contained

You copy **one text file** into a new AI chat. The master has all seven logical campaign records and the 10/50 saving cycle built into its instructions. You can play serious long-running campaigns this way if you actually export, keep and re-upload records at the required times.

**A can do:** language selection, world-building, narration, character sheets, per-NPC knowledge, chapter numbering, chronological events, source-aware canon, quests, chapter/topic index, checkpoint S0, incremental patches and general consolidation as a prompt-directed workflow.

**A cannot guarantee:** file creation if your host doesn't allow it; real executed Python dice without an available Python tool; cryptographic verification without real file access; perfect recovery after you lose unsaved chat content.

### B. Full Modular — advanced capabilities where supported

You still use the **same master**. Additionally provide the registry, relevant modules and Python scripts. The GM should read M00 first and M14 for cross-module ordering. Code tools may then manage dice, character changes, world and quest ledgers, file-backed saves and translation derivatives. These checks do not replace real source material.

**B does not automatically:** install Python or a ZIP reader, authenticate different people in the same conversation, watch the chat in the background, access private drives, or save to your external storage without a permitted tool.

## 4. Start your first Master Only campaign

**Step 1:** Find `INFINITE_CHRONICLES_MASTER_PROMPT.txt`. Open it and copy **all** its text. On mobile, you can often attach a `.txt` file instead, but the chat must actually read its full contents; pasting is the simplest reliable method.

**Step 2:** Start a fresh conversation and send that text. The initial reply must ask **only** for your preferred campaign language. If it begins a fantasy scene instead, remind it of the 'LANGUAGE FIRST' rule and restart onboarding.

**Step 3:** Answer the language. This determines **new** prose, character sheets, canon, indexes and other generated documents. Stable IDs, original source texts and hash-linked technical logs stay unchanged.

**Step 4:** Answer setup questions as they arise: solo or group, genre, world, tone and content boundaries, ruleset/mode, character concept and desired level of detail. You don't need a complicated form.

**Step 5:** Create your PC. Specify what your character can do, their goals and equipment. For an established ruleset, choose exact edition and supply permitted rules sources when required. For narrative play, the GM can track descriptive traits without numerical sheets.

**Step 6:** Say `Start Chapter 1.` The GM sets the scene and waits for your choices. It may portray other characters with initiative, but **may not choose your voluntary PC actions or dialogue** without a specific temporary delegation.

## 5. Start with all modules

Follow the first three steps above, then provide the package ZIP or extract and upload readable module files. ZIP uploads only help when the host can truly open them. For large packages, start with the registry and five core files (M00, M01, M05, M06, M14), followed by mechanics and knowledge modules relevant to the campaign. Do not pretend every uploaded file can be read if the host reports limitations.

Send `// INITIALIZE FULL SYSTEM`, then request a report listing accessible modules, whether Python was actually run, whether files can be created/read back, what rules are verified, and which constraints remain. The single master already covers the fundamental game/memory rules; the modules add detailed execution contracts.

Continue campaign setup and start only after you're happy with the readiness report. If the host cannot execute code, the most honest configuration may be Full instructions with **EXPORT** saving and human-supplied dice.

## 6. Player control and temporary permission

Normally, **only the player** authors the PC's voluntary decisions, intended movement, chosen feelings and dialogue. NPCs have their own choices and may change the scene. The GM can react to what you chose but cannot replace your agency.

If desired, grant temporary, scene-specific delegation:

```text
// CONTROL DELEGATE: scene=a quiet campfire conversation;
scope=LEVEL2 routine gestures, fitting dialogue and noncritical feelings;
end=end of this scene. Ask before any irreversible choice.
```

LEVEL1 covers incidental, everyday actions. LEVEL2 may include in-character dialogue and appropriate inner reactions. LEVEL3 provides broader scene narration within explicitly agreed boundaries. The delegation is never a license for unapproved major commitments, restricted content, expensive purchases or another player's character. `// CONTROL BACK` revokes it immediately; the grant otherwise ends at its specified scene/time.

## 7. Dice and game rules

You may select one of three modes: (1) narrative without dice; (2) you physically roll and provide the result; or (3) the host actually executes a random-number generator and records the result. A written Python code block is not evidence that it ran.

For automatic dice, the engine uses real `secrets.randbelow()` calls **only when executed** in a Python environment. The GM should set the check, target, modifiers, stakes and edition-specific exceptions *before* generating dice. It should report rolled faces, derived total, unique roll ID and mechanical interpretation. Do not reroll merely to force a desired story outcome.

Generic numeric mechanics include ordinary dice, advantage/disadvantage, keep/drop, dice pools, selected exploding dice, percentage, Fate-like dice and opposed rolls. **These are not a complete implementation of every role-playing game's rules.** Edition-specific rules require real validated adapters and sources.

## 8. Character sheets, NPC memory and the world

Each recurring figure can have a stable ID, established appearance, speaking style, relationships, personal memories, motivations, and individual beliefs. The world canon W0 is not automatically known to any character. Separate the PC's knowledge (W1), each NPC's personal knowledge (W2), GM secrets (W3), rumors/incorrect beliefs (W4), and superseded facts (W5).

Seeing an unusual magical effect does not imply knowing its proper name, origin or rules. Letters become knowledge only after documented delivery/read events. NPCs may have independent goals but their actions must still be represented by real played events rather than fictional background computation while the AI isn't responding.

World time, travel, money, crafting, quest states and faction reputation can be tracked when relevant, with real source links and correctly authorized PC actions. Quests should distinguish *offered* from *accepted*, *pending* from *completed*, and *possible future events* from *events that occurred*.

## 9. How memory and saving work

**Seven logical campaign records** are mandatory, even in Master Only mode: (1) campaign canon, (2) chronicle, (3) chapter/topic index, (4) character and individual knowledge register, (5) quests/consequences, (6) operations/save journal, (7) state S0. Depending on tools, these may be seven files or parts of one comprehensive export.

Every completed chapter is reflected in the **working state**. The GM must keep chapter identifiers and source grades, distinguish original lines from summaries, update major changes, and evaluate whether a save is due. It must not pretend to have retained original chat text that was never actually exported.

**Default boundaries:** CH10, CH20, CH30, CH40 require an incremental patch for all uncovered completed chapters; CH50 requires a general consolidation. Repeat across the campaign. Manually request `// SAVE` at any time. `// CHECKPOINT` captures an unfinished scene without incrementing the chapter.

**Two checkpoint states are essential:**

- `WORKING_HEAD`: latest played chapter and scene, possibly **not externally saved**.
- `VERIFIED_S0`: last checkpoint backed by artifacts that were actually created and verified, or labeled with a lower verification tier if only manually saved.

Actual save statuses include `TEXT_EXPORT_READY` (text exists, you haven't saved it), `USER_SAVED_UNVERIFIED` (you confirmed saving the complete text), `FILE_CREATED_UNVERIFIED` (file exists but wasn't read back), and `TOOL_VERIFIED` (genuinely created and checked). Never call a draft text export a verified backup.

### Example of a save boundary

After Chapter 10, a valid patch should identify `CH000001–CH000010`, include the relevant chronicle entries and sources, changes to canon, character/knowledge updates, open quests and decisions, index locators, the exact S0 and a manifest. If the host can only reply with text, it must provide the **complete copyable** save kit. The user must store it outside the chat. 'Everything else unchanged' is not a complete export when those missing records are needed.

At Chapter 50, a general save consolidates the latest authoritative state, available prior volumes and sources, index, topic/register data, manifest and recoverable earlier chain. A recent patch without its ancestors may not be a full restore bundle.

## 10. Run a save and verify it

Ask `// STATUS`: the GM reports completed chapter, working head, latest actually saved/verified S0, next 10/50 boundary, and any source gaps.

Ask `// SAVE`. The GM attempts the highest available mode: actual write plus readback/hash/ZIP validation; file created without confirmation; or manual complete text export. Report real tier and any missing sections. If the save failed, the game should not silently mark chapters as secured.

Ask `// VERIFY ARCHIVE` to inspect the actual produced artifacts, not just the master prompt's intentions. For file-backed archives, check chapter coverage, relevant source grade, unique identifiers, version links and restore metadata. **A good checksum checks bytes, not historical truth.**

Keep verified ZIPs and source files in a place you control. If content is in the AI's temporary environment, download it. If content is in the Library or a connected service, verify the actual persisted object exists; never assume persistence from a conversational acknowledgement.

## 11. Changing to a new chat

1. Before leaving, use `// STATUS`, `// SAVE` and `// VERIFY ARCHIVE`.
2. Download or manually store the **actual latest saved full package** and any required previous patch chain.
3. Start a new chat and provide the **same official master**. For modular play also provide the necessary registry and module files.
4. Provide the verified save archives and relevant source files for all chapters not fully represented by summaries.
5. Ask the GM to **inspect the contents**, verify chapter coverage and restore `VERIFIED_S0`; do not assume it knows the old chat just because you used the same master.
6. Send `// RESUME`. The GM resumes exactly from the confirmed scene and known state. If the last seven played chapters were never saved and the old chat isn't accessible, it must flag the gap instead of inventing reconstruction.

## 12. Language selection and later migration

The *distribution documents* are English. At the start of the campaign you may select another language. New story text, headers and human-readable exported material use the selected language. Technical IDs and hash-bound ledgers retain exact structure. If you request `// LANGUAGE en` mid-campaign, it starts a controlled migration: inventory originals, prepare source-to-target mapping, translate eligible text, review accuracy and validate separate derivative views. Original chronological sources remain intact. Do not pretend Python itself translates literary passages.

## 13. Group play and privacy

Each character has an owner; players may not dictate other players' characters. The GM can independently run NPCs. Group votes and party agreements are not automatic permission for every PC. A scene may be paused through OOC command and resumed only with the agreed explicit confirmations.

In one shared conversation, *everything visible in the conversation is visible to its participants*. Filtered JSON player views are not encrypted private messaging. Use access controls outside the shared conversation for genuinely private player/GM files, or don't upload them into a shared context.

## 14. Rulebook importing and copyright

A rulebook import generates a **draft** of supported mechanics with links to exact permitted source passages, exact system edition and repeatable mechanical tests. Source matching and unit tests cannot prove the GM understood every exception. You should review and approve the draft or restrict play to known rules.

No commercial proprietary rulebooks are included. Only upload and use texts you are authorized to provide to the chosen system. Do not present generic d20 notation as official adherence to a particular game edition.

## 15. Release testing and practical expectations

The included Python unit tests and cross-engine fictional smoke test check selected computations and serialization behaviors. They do not prove a future AI will keep a thousand-chapter narrative free of mistakes. Run an actual user-level acceptance test before relying on a very long campaign: first chapter, verified dice if enabled, correct NPC non-knowledge, ten completed chapters, a real save, a new-chat import and accurate resume.

The release includes **no optional adult-content extension**. Everyday narrative and tone are handled by your chosen AI host according to its normal policies. The package does not promise to bypass them.

## 16. Frequently used commands

```text
// STATUS
// SAVE
// CHECKPOINT
// VERIFY ARCHIVE
// AUDIT CONTINUITY
// EXPORT CAMPAIGN
// RESUME SAVE
// RESUME
// SHEET
// RULES
// QUEST LOG
// CONTROL DELEGATE: scene=...; scope=...; end=...
// CONTROL BACK
```

Use `guides/COMMAND_REFERENCE_EN.md` for the full list and `guides/TROUBLESHOOTING_EN.md` if a save, dice roll, rules import or chat transition doesn't behave as expected.

---

**End of guide.** Your campaign belongs to you. Keep copies of your exports, confirm that tools really executed, and verify your restore points before crossing chat boundaries.
