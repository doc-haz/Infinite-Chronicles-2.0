# Full Modular System Setup — Infinite Chronicles 2.0

## What the ZIP actually is

It is a collection of human-readable GM instructions, structured templates, working Python tools, tests and fictional examples. **It is not a standalone video game and it does not install persistent memory or Python into ChatGPT.** Full System means the assistant has demonstrably read the relevant modules and can call suitable tools when they are available.

## Before you begin

- Obtain `Infinite_Chronicles_2.0_International_RC2.zip` and extract it if your chat host cannot read ZIP files.
- Choose an assistant with file upload/file reading; Python execution is optional but required for *automatically executed* dice and technical archive verification.
- Decide whether you want a solo session or a group, and whether you will use a specific tabletop ruleset and edition.
- Keep an external backup location for actual exported campaign archives.

## Activation in a new chat

1. Paste the complete `INFINITE_CHRONICLES_MASTER_PROMPT.txt` first. The GM asks only for the campaign language.
2. Answer the language question.
3. Upload `MODULE_REGISTRY_RC1.json` plus the extracted modules or, if your host can read it, the complete ZIP. To actually use the Python engines, the scripts must also be readable/executable in the selected environment.
4. Send the initialization request below.
5. Check the reply: which modules *really* read, which Python tools *actually* run, can files be created and read back? Reject unverified 'all set' claims.
6. Finish setup and explicitly begin the story.

```text
// INITIALIZE FULL SYSTEM
Use the attached Infinite Chronicles 2.0 International RC2 package.
Read MODULE_REGISTRY_RC1.json and actually accessible files, starting with M00.
Use M14 for the integration order. Read the required modules, plus specialized
modules applicable to our game. Preserve the standalone A1–A13 memory/saving
contract from the single active master.
Report your proven file, ZIP, real RNG and archive verification capabilities.
List missing or unreadable files and fall back honestly where needed.
Do not start a chapter, execute a roll or alter any campaign until I confirm.
```

## If your host cannot open ZIPs or upload all modules

**Minimum to begin full-style narrative work:** the master prompt, `MODULE_REGISTRY_RC1.json`, `modules/00_OPERATIONS.md`, `modules/01_ONBOARDING_AND_WORLD.md`, `modules/05_CHRONICLES_AND_INDEX.md`, `modules/06_PERSISTENCE_AND_RECOVERY.md`, `modules/14_MASTER_INTEGRATION_AND_RELEASE.md`. Then load the specialized modules necessary for your chosen play; for example, M02/M02A/M03 for dice and character sheets, M04/M04A/M04B/M04C for personal NPC knowledge, M11 for file-backed archives. Missing files must be acknowledged.

**Master-only fallback is not a failure.** The standalone master still specifies the whole canon/chronicle/S0 and 10/50 export procedure; only the additional technical automation is limited.

## Rulebooks and game editions

The rulebook importer requires readable, permitted source text and stable edition identifiers. A mere phrase like 'D&D rules' does not establish that the assistant has the exact edition mechanically implemented. Keep player-approved house rules separately labeled. Never assume a Python numerical roller knows every rule exception.

## Dice, character sheets and source logs

Before a roll, determine the permitted action, its actual numerical bonus, stakes, modifiers, target and applicable rule. Run `tools/dice_engine.py` only in an actual Python runtime, or let the player roll physical dice and report the faces. Record the roll ID and genuine result. For characters, never silently change PC values or award unapproved advancement. A GM's narrator note is not an authenticated player decision.

## Data transactions and save points

At each completed chapter, logically update the chronicle, topic index, character/NPC knowledge, effects, quests and world time. At each 10-chapter boundary, create a patch for the uncovered range; at each 50, produce a consolidated general archive. M11 may write and validate this transaction only if execution is possible. Keep separate `WORKING_HEAD` and `VERIFIED_S0` and do not claim a save occurred if only a draft exists.

## Exporting and changing chats

Use `// VERIFY ARCHIVE` before leaving. Save the real files and backup ZIP, or the full manual text export, *outside the chat*. At the new chat, provide the same master, applicable modules and actual current saved archive. Inspect missing chapter ranges and the last valid S0. Only then enter `// RESUME`. A ZIP containing only a recent incremental patch might depend on earlier full archives.

## Group access

Offline player/GM view filtering is not user authentication, encryption or actual private messaging. In one shared chat, anyone with raw source access may see spoilers. Do not promise confidential compartments without a platform that actually provides them.

## Recommended first smoke test

Start a fictional one-character story with one NPC secret, one item, one quest and a chosen no-dice or actually executed W20 check. Play to chapter 10; create and externally save the patch. Check the NPC doesn't know an undisclosed fact. Verify the archive; move to a new chat and resume from S0. Compare with the last played scene. That checks the real product flow beyond code unit tests.
