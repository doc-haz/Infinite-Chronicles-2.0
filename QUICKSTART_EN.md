# Quick Start — Infinite Chronicles 2.0

**International RC2 / No programming required for Master Only**

## A. Start with one master prompt

1. Unzip the release (or download its standalone master TXT).
2. Copy the full text of `INFINITE_CHRONICLES_MASTER_PROMPT.txt` into a **new AI conversation**. Send it as the first message.
3. The GM must ask **only for your campaign language**. Choose English, German, Spanish, or any language the host supports.
4. Answer a few short setup questions: solo/group; genre and world; narrative/hybrid/tabletop mode; your character; game edition if applicable; style and boundaries.
5. When ready, tell the GM, **"Start Chapter 1."** You decide your PC's actions; the GM narrates NPCs and outcomes.
6. After Chapter 10, expect a chapter-1–10 save patch. Repeat at 20, 30, and 40. Chapter 50 requires a general consolidation with a versioned archive and exact S0.
7. Use `// STATUS` to distinguish **last completed chapter** from **last verifiably saved chapter**. If exports are only printed as text, save them outside the chat yourself.

## B. Enable advanced modules

Follow A until the language choice. Then upload the ZIP **if your host can actually read it**, or upload the extracted module files and registry. Ask for the host to read and verify them, not just identify their filenames. Send:

```text
// INITIALIZE FULL SYSTEM
Read MODULE_REGISTRY_RC1.json and the modules actually available in this chat.
Apply M00 first, M14 for integration, and the required/specialized modules relevant to our game.
Check actual Python execution and file read/write/verification capabilities.
Report any unreadable or missing files. Do not start a scene yet.
```

For tabletop mechanics, the GM must verify a rules profile and edition before using the specific mechanics. Use real executed dice or your own physical dice. Uploaded `.py` scripts alone do **not** make an AI execute them.

## Save and resume

```text
// STATUS
// SAVE
// VERIFY ARCHIVE
// EXPORT CAMPAIGN
// RESUME
```

On chat migration: start a new conversation, provide the **same master** and your latest actual archive or complete text export; for Full System also supply required modules. First verify source coverage and S0, then `// RESUME`. Without files for unsaved chapters, they cannot be reliably recovered.

**Help:** `guides/USER_GUIDE_EN.md` and `guides/COMMAND_REFERENCE_EN.md`.
