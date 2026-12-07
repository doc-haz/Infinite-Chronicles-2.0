# Infinite Chronicles 2.0

**A portable AI tabletop RPG framework for long-running adventures.**  
**Current version:** International RC2 (release candidate)  
**Languages:** English setup files; choose your own language for the campaign.  
**Coding required:** No for Master Only. Optional Python features require a compatible environment.

Infinite Chronicles started as a solution to a familiar problem: an AI game master forgetting characters, promises, locations, and events during a long campaign. Instead of relying on chat memory alone, it uses an explicit campaign canon, chapter chronicle, character-specific knowledge, source references, and portable save files.

It supports two ways to play: a single standalone master prompt, or an extended modular system with additional Python tools.

> \*\*Download:\*\* \[Get the complete International RC2 package](https://github.com/MrBrainPlay/Infinite-Chronicles-2.0/releases)  
> \*\*Play with only one file:\*\* \[Open the Master Prompt](INFINITE\_CHRONICLES\_MASTER\_PROMPT.txt)  
> \*\*Full instructions:\*\* \[User Guide](USER\_GUIDE\_EN.md) · \[Quick Start](QUICKSTART\_EN.md)

## Choose your setup

### Option A — Master Only (recommended for beginners)

1. Open [`INFINITE\_CHRONICLES\_MASTER\_PROMPT.txt`](INFINITE_CHRONICLES_MASTER_PROMPT.txt).
2. Copy the **entire** file into the first message of a new AI chat.
3. The game master should ask for your preferred campaign language first.
4. Answer the setup questions: solo/group, setting, character, play style, and optional rules.
5. Say **“Start Chapter 1.”**

Master Only includes the complete *prompt-level* memory and saving protocol: living canon, chapter chronicle, topic index, individual NPC knowledge, character state, quests and promises, checkpoint/resume state (S0), and a save cycle every 10 chapters with full consolidation every 50. You do not need to upload the advanced modules just to use these features.

**Important:** A prompt cannot store data permanently by itself. Save the actual files or complete text exports the AI gives you. Re-upload them when moving to a new chat.

### Option B — Full Modular System

1. Start with the same master prompt and select your campaign language.
2. Download the complete release ZIP from **Releases → Assets**.
3. Upload the ZIP to the *same* chat if your AI host can open ZIP archives. Otherwise, extract it and provide the module registry and relevant module files separately.
4. Send this command:

```text
// INITIALIZE FULL SYSTEM
Read the supplied module registry and the module files you can actually access.
Check whether Python execution and file read/write/verification are available.
Report any missing files and limitations before starting gameplay.
```

5. Continue setup. Use a reviewed rules profile if you want rule-based mechanics.

The extended system includes optional engines for random dice rolls, rulebook-source mapping, character sheets, per-NPC knowledge, world time and economy, quests, archive integrity, localization, and group-play permissions.

## On a phone (Android or iPhone)

**To play with just the master prompt:** Open this repository in your phone's browser, tap `INFINITE\_CHRONICLES\_MASTER\_PROMPT.txt`, then choose **Raw** (or the file's copy-content option). Use your browser's text selection to **Select all → Copy**, open a new chat, and paste it. If the in-app browser makes text selection difficult, choose **Open in browser** first.

**Alternative:** Download the TXT file and attach it to a new ChatGPT conversation, then ask ChatGPT to read the entire attached master prompt and begin with the campaign-language question. Reading attachments depends on the chat host; pasting the entire prompt as a message is the most direct approach.

**To download everything:** Open **Releases → Latest release → Assets**, select the release ZIP, then open it in your phone's Files/Downloads app. On Android, use **Extract** if prompted. On iPhone, tapping the ZIP in **Files** generally creates an extracted folder. If there is no attached release ZIP, use the repository's **Code → Download ZIP** option instead. A source-code ZIP is not necessarily the same thing as an attached release package.

## Main features

* **Player agency:** The player controls their own character. A clearly scoped, revocable temporary delegation is possible.
* **Persistent story structure:** Canon, chronological chapters, indexes, checkpoints, and source-anchored updates.
* **NPC knowledge:** Characters only know what they have actually witnessed, been told, or otherwise learned.
* **Rules flexibility:** Narrative, hybrid, or rule-based play. Exact rules and editions must be verified.
* **Actual dice execution when available:** The Python dice engine uses a system random source; prose-only results are never presented as executed rolls.
* **World continuity:** Quests, promises, consequences, travel, money, and character progression are tracked as separate events.
* **Multilingual campaigns:** Narrative and new campaign documents use the chosen language while stable IDs and original source records are preserved.
* **Portable saves:** Bring your latest verified campaign archive or export into a new conversation.

## Memory and save cycle

|When|Action|
|-|-|
|Every chapter|Update the current working chapter and relevant facts|
|Chapters 10, 20, 30, 40, etc.|Create a save patch or full export of the new range|
|Chapters 50, 100, 150, etc.|Consolidate canon, chronology, indexes, and archive chain|
|Any time|`// STATUS`, `// SAVE`, `// CHECKPOINT`, `// VERIFY ARCHIVE`, `// RESUME`|

**Played** is not the same as **saved**. The system should clearly distinguish the latest completed chapter from the latest *actually verified* archive. Nothing is secretly saved in the background.

## What is in this repository?

```text
INFINITE\_CHRONICLES\_MASTER\_PROMPT.txt   Standalone starter + memory protocol
MODULE\_REGISTRY\_RC1.json               Module index
modules/                               Optional specialist prompt modules
tools/                                 Python engines and tests
templates/                             Blank campaign and data templates
examples/                              Fictional examples / test fixtures
guides/                                Quick start, command reference, full guide
reports/                               Technical validation reports
SHA256SUMS.txt                         File checksums
```

The optional adult-content extension is **not part of this release**.

## Limitations and expectations

This is an **independent community project**, not an official OpenAI or tabletop publisher product. It is an **RC / beta**, not a guarantee of flawless long-form memory. The automated test suite checks technical examples; real-world long-campaign testing is still needed.

Not every AI model can open ZIP files, execute Python, maintain persistent files, or enforce confidential multiplayer channels. Uploaded scripts do not run automatically. The system must disclose unavailable features and should never claim an unexecuted roll or unsaved archive succeeded. No proprietary rulebooks are bundled; provide rule material you have permission to use and verify the edition-specific adapter.

## Feedback and contributions

Bug reports and feedback are welcome, especially examples of broken continuity, incorrect NPC knowledge, missed 10/50 saves, failed imports, and chat migration issues. When reporting problems, please remove personal information and unpublished campaign secrets.

## Licensing

## License

This project is released under the **MIT License**. See [LICENSE](LICENSE). It permits private and commercial use, modification, and redistribution, provided the copyright and permission notice is retained. The project is independently developed with AI assistance, and is not affiliated with OpenAI. Third-party materials, if any, remain under their own respective licenses.

