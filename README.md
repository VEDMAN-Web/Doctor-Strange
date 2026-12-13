# Doctor Strange: The Lever Engine

An AI skill that reads the board, explores the realistic futures, simulates how the other side will react, and tells you which **lever** to pull next to win more often.

It isn't a fortune teller. It's a disciplined way to play the odds.

## What it does

1. **Reads the board:** win condition, players, rules, facts vs unknowns, resources.
2. **Checks the horizon:** how far ahead it's realistic to see.
3. **Starts from past data:** base rates first, then case details.
4. **Branches the futures:** domino chains 2–3 moves deep, plus a surprise bucket.
5. **Scores each future:** probability × impact (gravity, irreversibility, time).
6. **Finds the levers:** and scores each one *after* the opponent's reaction.
7. **Sizes the move:** test small, commit half, or go all in.
8. **Gives signposts:** early signs of which future is arriving.
9. **Loops:** after every move, updates the odds and finds the next lever.

## Install (plug and play)

**Claude (web / desktop app)**
1. Download `lever-engine.zip` from this repo.
2. In Claude, open **Settings → Capabilities → Skills** and upload the zip.
3. In any chat, ask something like: *"Run the lever engine on this situation: …"*

**Claude Code**
```bash
git clone https://github.com/VEDMAN-Web/Doctor-Strange.git
cp -r Doctor-Strange/lever-engine ~/.claude/skills/
```

**Any other AI (ChatGPT, Gemini, Grok, …)**
Paste the contents of `lever-engine/SKILL.md` at the start of the chat, or into the AI's custom instructions, then describe your situation.

## How to use it

- **Quick mode (default):** one screen with the top lever, the odds, the futures and the signposts.
- **Deep mode:** add the word **"deep"** to your request for 4 viewpoints, 3-move depth and a full forecast log.
- **The loop:** after you act, tell it what happened. It updates the odds and gives the next lever.
- **Getting sharper:** report real outcomes so it can score its forecasts (Brier score) and correct its own bias.

## Core formulas

```
P(path)        = P(A) × P(B | A) × P(C | B)
Impact         = Severity × Irreversibility weight × Time weight   (−100 … +100)
EV(lever)      = Σ P(reaction) × Impact(after reaction)
True leverage  = EV ÷ (cost + risk penalty)
Decision score = EV − λ × Risk
Commit size    = half of Kelly: p − (1 − p) ÷ b
Accuracy       = Brier: (forecast − outcome)²
```

## Limits

- It's only as good as the board you describe.
- Far-off futures stay blurry, because probabilities multiply.
- Nobody can score an outcome nobody thought of.
- It recommends legitimate levers only.

## Structure

```
lever-engine/SKILL.md   the skill
lever-engine.zip        ready-to-upload package
```
