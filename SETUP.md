# SETUP (one time, ~20–30 min)

**Easiest way:** open Claude Code in this folder and type:

> SETUP.md padho aur step by step sab setup kar do. Har install se pehle mujhse pooch lena.

Claude will do every step below and check it worked. You only do **step 4a** yourself: download one video.

---

## For Claude: do these steps in order. Check each one before the next.

Ask the user before every install or download. Windows commands below; on a Mac use `brew install node python ffmpeg` instead of `winget`.

### Step 1 · Tools
Check each one first (`node -v`, `python --version`, `ffmpeg -version`). Install only what is missing.

| Tool | Why | Install (Windows) |
|---|---|---|
| Node.js (LTS, v18+) | runs Remotion, the video engine | `winget install OpenJS.NodeJS.LTS` |
| Python 3.10+ | green-screen keying, asset prep, the Winter library | `winget install Python.Python.3.12` (if using the python.org installer, tick "Add python.exe to PATH") |
| ffmpeg | cutting / joining video, reading frames | `winget install Gyan.FFmpeg` |
| Python packages | used by the tools | `python -m pip install pillow numpy opencv-python` |

After installing, the user must **close and reopen the terminal / Claude Code** so PATH updates, then check the versions again.

### Step 2 · Install the skill
Copy the folder `skill/living-diorama-shorts/` to the user's Claude skills folder:
- Windows: `%USERPROFILE%\.claude\skills\living-diorama-shorts\`
- Mac / Linux: `~/.claude/skills/living-diorama-shorts/`

Check: `SKILL.md` is at `.../skills/living-diorama-shorts/SKILL.md`.

### Step 3 · The video project
1. Make a work folder, e.g. `Documents/shorts-studio/`. All episodes live here, never inside the skill folder.
2. Copy `starter/sample/` to `shorts-studio/sample/`.
3. In `shorts-studio/sample/` run `npm install` (downloads Remotion, ~300 MB, a few minutes).
4. Test: `npx remotion still src/index.ts LivingChain out/test.png --frame=40 --scale=0.3`. `out/test.png` must show the old man in bed with the window light. If it fails because no browser is found, let Remotion download its own browser (it asks), or install Microsoft Edge / Chrome.

### Step 4 · The Winter reference (the heart of the skill)
The skill learns its look from one public reference short ("Winter"). The video itself is not included in this package (it belongs to its creator), so you download it once.

**4a · The user does this:**
- Open this link: **https://www.youtube.com/shorts/JGR8tmIPvZ8**
- Download the video in the best quality (any downloader you normally use is fine).
- Put the file in `shorts-studio/` (any name, e.g. `winter.mp4`).

**4b · Claude runs (no AI, no internet; only Python + ffmpeg, ~2–10 min):**
```
python -I "<skills folder>/living-diorama-shorts/tools/winter_setup.py" "<shorts-studio>/winter.mp4"
```
It checks it is the right video, lines it up frame-exact with the notes (any resolution, 29.97 or 30 fps, small start offsets are fixed automatically), then builds:
- `reference/winter.mp4`
- `winter-library/img/` (the 62 move examples + graphs + `GOLD_test5s.jpg`)
- `gold/WINTER-TEST_original-LEFT_ours-RIGHT.mp4`

It must end with `DONE.` If it says "does not look like the Winter reference", the wrong video was downloaded.

### Step 5 · Final check
Open `winter-library/img/GOLD_test5s.jpg`: left = Winter, right = the code rebuild. If it looks like that, setup is complete.

Tell the user: "Setup done. Ab naya short banane ke liye `FIRST-SHORT.md` dekho."
