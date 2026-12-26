# clarify-skill

A Claude Code skill that asks you questions before any work starts, until your goal, limits and preferences are clear.

## Example

An illustration, not a recorded session.

```text
You: /clarify I want to build a website for my bakery.

Claude: Before I start, two questions.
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

### Option 1: ask Claude Code

Paste this into Claude Code:

```text
Install the clarify skill for me.

1. Fetch https://raw.githubusercontent.com/ikeawesom/clarify-skill/main/skills/clarify/SKILL.md exactly as it is, and show me what it says.
2. If I already have a skill called clarify, stop and tell me. Don't overwrite it.
3. Wait for my OK, then save it as ~/.claude/skills/clarify/SKILL.md
```

### Option 2: by hand

macOS or Linux:

```bash
git clone https://github.com/ikeawesom/clarify-skill.git
mkdir -p ~/.claude/skills
if [ -e ~/.claude/skills/clarify ]; then echo "clarify already exists - nothing copied"; else cp -R clarify-skill/skills/clarify ~/.claude/skills/clarify; fi
```

Windows PowerShell:

```powershell
git clone https://github.com/ikeawesom/clarify-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
if (Test-Path "$HOME\.claude\skills\clarify") { "clarify already exists - nothing copied" } else { Copy-Item -Recurse clarify-skill\skills\clarify "$HOME\.claude\skills\clarify" }
```

Then start a new Claude Code session.

### Using another AI?

clarify also works as plain text. Open [SKILL.md](skills/clarify/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini or any other AI chatbot. Then type `/clarify` and your request in the same message.

The [Core pack](https://github.com/ikeawesom/core-pack) has a skill with the same name, so install either this single skill or Core, not both.

## Use

Type `/clarify`, then your request. Read the summary at the end before you say yes. To stop the questions, say "that's enough".

## Update

Paste this into Claude Code:

```text
Fetch https://raw.githubusercontent.com/ikeawesom/clarify-skill/main/skills/clarify/SKILL.md and show me how it differs from my ~/.claude/skills/clarify/SKILL.md. Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `clarify-skill` folder, move your old `~/.claude/skills/clarify` folder somewhere outside `~/.claude/skills` as a backup, then run the copy command again.

## Uninstall

Delete the folder `~/.claude/skills/clarify`.

## Works with

Claude Code as a skill, and any AI chatbot as pasted text. If the question tool is not available, it asks with a numbered list instead.

Checked by hand in December 2026: ChatGPT followed it from the first question to the final yes. In Gemini, only the first round of questions was checked.

## Limits

- Asking first cuts down on guessing, but the AI can still get things wrong. Check the result.
- It takes some of your time: you answer the questions.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

## Credit

Asking in rounds and suggesting an answer to each question are ideas from [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) by Matt Pocock (MIT licence), written here in our own words. grill-me is a more intense interview, so try it too.

Made by Ike Lim - ikelim.dev
