# clarify-skill

An AI skill that asks you questions before any work starts, until your goal, limits and preferences are clear.

## Example

An illustration, not a recorded session.

```text
You: /clarify I want to build a website for my bakery.

AI: Before I start, two questions.
1. What should the site do first?
   a) Show the menu and opening hours (Recommended) - quickest to build
   b) Take orders - more setup, and you need a way to get paid
2. Who will update it?
   a) You (Recommended) - keep it to a few simple files
   b) A helper - needs short instructions

You: 1a, 2a
```

## What it does

- Reads what is already there first, and only asks what you alone can decide.
- Asks in rounds of up to 4 questions, each with options and a suggested answer.
- Sums up the goal, what is in and out, the limits, the decisions and the defaults it chose.
- Waits for your yes before the work starts.
- If the project keeps a file for decisions, offers to add them there.

## Install

### Option 1: ask your AI

Paste this into your AI tool:

```text
Install the clarify skill for me.

1. Download https://raw.githubusercontent.com/ikeawesom/clarify-skill/main/skills/clarify/SKILL.md exactly as it is, and show me what it says.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill called clarify, stop and tell me. Don't overwrite it.
4. Wait for my OK, then save it as clarify/SKILL.md inside that folder.
5. Check that it worked, and tell me how to run it and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

macOS or Linux:

```bash
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: skills="$HOME/.agents/skills"
skills="$HOME/.claude/skills"
git clone https://github.com/ikeawesom/clarify-skill.git
mkdir -p "$skills"
if [ -e "$skills/clarify" ]; then echo "clarify already exists - nothing copied"; else cp -R clarify-skill/skills/clarify "$skills/clarify"; fi
```

Windows PowerShell:

```powershell
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: $skills = "$HOME\.agents\skills"
$skills = "$HOME\.claude\skills"
git clone https://github.com/ikeawesom/clarify-skill.git
New-Item -ItemType Directory -Force $skills | Out-Null
if (Test-Path "$skills\clarify") { "clarify already exists - nothing copied" } else { Copy-Item -Recurse clarify-skill\skills\clarify "$skills\clarify" }
```

Then start a new session. If the skill does not show up, restart the tool.

### Option 3: any chatbot

Open [SKILL.md](skills/clarify/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini, Claude.ai or another AI chatbot. Then type `/clarify` and your request in the same message.

The [Core pack](https://github.com/ikeawesom/core-pack) has a skill with the same name, so install either this single skill or Core, not both.

## Use

Run it, then give your request.

| Tool | How to run it |
|---|---|
| Claude Code | `/clarify` |
| Codex | `$clarify`, or pick it from `/skills` |
| Cursor | type `/`, then pick `clarify` |
| Antigravity CLI | `/clarify` |
| Gemini CLI | ask for the clarify skill by name |

Read the summary at the end before you say yes. To stop the questions, say "that's enough".

## Update

Paste this into your AI tool:

```text
Download https://raw.githubusercontent.com/ikeawesom/clarify-skill/main/skills/clarify/SKILL.md and show me how it differs from my installed clarify skill (Claude Code: ~/.claude/skills/clarify/SKILL.md. Codex, Cursor, Antigravity and Gemini CLI: ~/.agents/skills/clarify/SKILL.md). Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `clarify-skill` folder, move your old `clarify` folder out of your skills folder to somewhere safe as a backup, then run the copy command again.

## Uninstall

Delete the folder `clarify` from your skills folder (`~/.claude/skills/clarify` or `~/.agents/skills/clarify`).

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| ChatGPT (pasted text) | Tested - checked by hand in December 2026: it followed the skill from the first question to the final yes |
| Gemini chat (pasted text) | Partly - checked by hand in December 2026, but only the first round of questions |
| Claude.ai and other chatbots (pasted text) | Should work - follows its published skills format, not tested yet |

If there is no question tool, it asks with a numbered list instead.

## Limits

- Asking first cuts down on guessing, but the AI can still get things wrong. Check the result.
- It takes some of your time: you answer the questions.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

## Credit

Asking in rounds and suggesting an answer to each question are ideas from [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) by Matt Pocock (MIT licence), written here in our own words. grill-me is a more intense interview, so try it too.

Made by Ike Lim - ikelim.dev
