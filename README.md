# ChattyLittleNPC - Vanilla AI quest voiceovers, enUS (Vanilla/Classic era/Forever files)
AI-generated English voiceovers for World of Warcraft: Classic (Vanilla) **quests**, for the [ChattyLittleNPC](https://github.com/mantaskazlauskas/ChattyLittleNpc) addon.

Vanilla ships as several packs, because CurseForge limits how big one addon can be. Each has its own repository:

| Addon | Contains | Repository | CurseForge |
|---|---|---|---|
| `ChattyLittleNpc_Vanilla_enUS_voiceovers` | quests | this one | [chatty-little-npc-vanilla](https://www.curseforge.com/wow/addons/chatty-little-npc-vanilla) |
| `ChattyLittleNpc_Vanilla_Gossip_enUS_voiceovers` | gossip, books, objects, quest greetings | [books-and-gossip](https://github.com/mantaskazlauskas/ChattyLittleNPC-Vanilla-Voiceovers-books-and-gossip) | [chatty-little-npc-classic-forever-books-and-gossip](https://www.curseforge.com/wow/addons/chatty-little-npc-classic-forever-books-and-gossip) |
| `ChattyLittleNpc_Vanilla_deDE_voiceovers` | German | [deDE](https://github.com/mantaskazlauskas/ChattyLittleNPC-Vanilla-Voiceovers-deDE) | |

The books & gossip and German packs lived in this repository until 2026-12 (their old releases, `Gossip-enUS-v*` and `deDE-v*`, stay here). Their folder names didn't change, so installed copies keep updating from the new repositories.

## For players
1. Install ChattyLittleNPC.
2. Install this pack **and** the books & gossip pack, from CurseForge or from each repository's Releases page (e.g. `ChattyLittleNpc_Vanilla_enUS_voiceovers-v4.1.0.zip`).
3. Extract the ZIPs into `World of Warcraft/<version>/Interface/AddOns/`.

Up to 3.3.8 this pack held everything. From 3.4.0 it only has the quests, so install the books & gossip addon too, or NPC gossip, books and objects go silent.

### Upgrading from 3.3.4 or earlier
The folder was renamed from `ChattyLittleNpc_Vanilla_voiceovers` to `ChattyLittleNpc_Vanilla_enUS_voiceovers`. **Delete the old `ChattyLittleNpc_Vanilla_voiceovers` folder** from `Interface/AddOns`. Otherwise both packs load, and the old one never gets updates.

---

## For maintainers

### Repository layout
```
ChattyLittleNpc_Vanilla_enUS_voiceovers/
    ChattyLittleNpc_Vanilla_enUS_voiceovers.toc   version, title, file list
    VoiceoversList.lua                            GENERATED: the pack's global table, file list + durations
    voiceovers/                                   the .ogg files, directly in this folder
generate_voiceovers_list.py    builds VoiceoversList.lua
compress_voiceovers.py         re-encodes the pack's audio smaller (needs ffmpeg)
deploy.py                      copies the pack into your local WoW install
release.py                     tags the .toc version and creates the GitHub release
pkgmeta.yaml                   CurseForge packaging (moves the pack folder to the top of the zip)
pyproject.toml, uv.lock        Python dependencies for the scripts, managed with uv
.github/workflows/release.yml  builds the ZIP for a published release
```

The folder and `.toc` names must stay `ChattyLittleNpc_Vanilla_enUS_voiceovers`: ChattyLittleNPC finds packs by that pattern, and players' installs depend on it.

### One-time setup
```powershell
uv sync      # creates .venv and installs mutagen, which the generator uses to read audio durations
```
- `release.py` needs the [GitHub CLI](https://cli.github.com/), logged in with `gh auth login`.
- `deploy.py` copies to `WOW_ROOT`, set near the top of the script. **Change it to the folder where World of Warcraft is installed on your machine** before running it.
- Commits that change `.github/workflows/` can only be pushed with a token that has `workflow` scope. If a push is rejected with `refusing to allow an OAuth App to create or update workflow`, run `gh auth refresh -h github.com -s workflow` and then `gh auth setup-git`, and push again.

### File naming
Files must be `.ogg`. The generator also lists `.mp3` files, but ChattyLittleNPC only looks for `.ogg` names, so an `.mp3` never plays.

| Kind | File name |
|---|---|
| Quest text | `<questId>_Desc.ogg`, `<questId>_Prog.ogg`, `<questId>_Comp.ogg` (description, progress, completion) |
| Quest greeting | `<npcId>_QuestGreeting.ogg` |
| Gossip / game object / item | `<id>_Gossip_<hash>[_<Male\|Female\|Neutral>].ogg`, likewise `_GameObject_` and `_Item_`. The gender suffix is optional. |

Only quest text files, `<questId>_<phase>.ogg` and `<questId>_<phase>_<npcId>.ogg`, belong here. Everything else goes in the books & gossip pack. The text-generation app's Export tab sorts them between the two repositories.

### Adding or updating voiceovers
1. Add or replace `.ogg` files directly in `ChattyLittleNpc_Vanilla_enUS_voiceovers/voiceovers/` (no subfolders).
2. Regenerate the list: `uv run generate_voiceovers_list.py`. ChattyLittleNPC only knows about files listed there, so a file that isn't in the list never plays. **Commit it**: CurseForge ships the committed `VoiceoversList.lua` as it is.
3. Bump `## Version` in the `.toc`.

### Shrinking a pack
CurseForge limits upload size, so keep packs in the English pack's format: mono, 22050 Hz Vorbis at about 30–35 kbps. TTS output at 44.1 kHz has practically nothing above 11 kHz, so re-encoding it halves its size with no audible loss. This needs [ffmpeg](https://ffmpeg.org/) on PATH (`winget install ffmpeg`).

```powershell
# Try it on 50 files first and listen to the results
uv run compress_voiceovers.py ChattyLittleNpc_Vanilla_deDE_voiceovers --output ../compressed_test --limit 50
# Replace the pack's files, then regenerate the list (durations change slightly)
uv run compress_voiceovers.py ChattyLittleNpc_Vanilla_deDE_voiceovers --in-place
uv run generate_voiceovers_list.py ChattyLittleNpc_Vanilla_deDE_voiceovers
```
Each file is checked before it replaces the original: it must decode, keep its duration and be smaller. Files already at 22050 Hz or lower are skipped, so it is safe to re-run. `--in-place` overwrites the originals, so keep a copy if the pack isn't committed yet. For a smaller result, `--sample-rate 16000` gives about 2.5× instead of 2×, but sounds noticeably duller. A lower `--quality` doesn't help at 22050 Hz.

### Testing in game
```powershell
uv run deploy.py
```
It asks for the WoW version and a confirmation, then replaces the pack's folder in that version's `Interface/AddOns`. Run `/reload` in game, or restart the client if you added new files.

### Releasing
**Only the repository owner (@mantaskazlauskas) merges and publishes.** `main` is protected: changes go through a pull request that needs the owner's review (`.github/CODEOWNERS`), and force pushes and deleting `main` are blocked. The release workflow also skips building unless the owner published the release.

1. Bump `## Version` in the `.toc`, regenerate and commit `VoiceoversList.lua`, push `main`.
2. `python release.py` (dry run), then `python release.py --create`. It tags `v<version>` (e.g. `v4.1.0`) and creates the GitHub release.
3. Publishing the release fires the repository's CurseForge webhook (release events only, so pushes to `main` don't build alpha files), and CurseForge packages the tagged commit using `pkgmeta.yaml`. The **Package WoW Addon** workflow attaches `ChattyLittleNpc_Vanilla_enUS_voiceovers-v<version>.zip` to the GitHub release.

On CurseForge the quest pack and the books & gossip pack each list the other as a **Required Dependency**, so the CurseForge app installs both.
