# Player Support Kit

This is a proposed support plan for a fictional future release. No support service or player account has been opened.

## Five FAQs

### 1. What is THE HUNTING GROUND?
A planned PC asymmetrical multiplayer psychological survival-horror game. The concept is one hunter, The Mimic, against four survivors.

### 2. What do survivors do?
They search the wilderness, restore power, gather supplies, and try to reach an escape route while avoiding The Mimic.

### 3. What makes the Fear System different?
Being alone or near danger can increase fear. High fear makes breathing louder and easier for the hunter to track; staying near teammates is planned to help reduce fear.

### 4. Can I trust footsteps or a teammate calling for help?
Not always. The Mimic can create fake sounds and imitate calls. The planned game asks survivors to check clues and communicate before reacting.

### 5. Is the game available, and what will it cost?
No. This is a concept project, not a released game. The pretend store page lists a planned $19.99 one-time price; no purchase is possible.

## Bug-report form

**Please do not include passwords, payment details, home addresses, or private voice recordings.**

- What happened? (short description)
- Platform and game/build version:
- Match type or relevant screen:
- Steps to reproduce:
- What did you expect?
- What happened instead?
- How often does it happen? (once / sometimes / every time)
- Does it block a match or risk losing progress? (yes / no)
- Optional screenshot or short clip with private information hidden:
- Optional reply method (only if you want follow-up):
- Permission to use this report to investigate this issue? (yes / no)

## Helpful reply template

Hi, thanks for reporting this. I’m sorry it interrupted your match. We’ve logged it as [issue category] and will try the steps you shared on [platform/build]. You do not need to send a password, payment information, or a voice recording. If you want to help us reproduce it, please share [one missing non-sensitive detail]. We’ll update you when we know more.

## Three community rules

1. Treat players respectfully. No harassment, threats, hate speech, or targeted abuse.
2. Keep personal information private. Do not post another player's identity, contact details, or private messages without permission.
3. Discuss deceptive audio without spoiling others' matches or impersonating real players to harass them. Use the report route for suspected exploits or cheating.

## First-update plan

- **Days 1–3:** Group bug reports by severity; reproduce match-join, crash, objective, and audio-cue issues. Acknowledge reports without promising a fix date.
- **Days 4–7:** Patch only verified critical blockers. QA retests affected devices and checks that a fix did not break match completion.
- **Week 2:** Review balance and confusing audio reports. Publish a short changelog with resolved issues, known issues, and the next review window. Do not add new hunters or modes until the core loop is stable.

## Three player-friendly accessibility options

1. **Remappable controls** for movement, interaction, listening, and communication.
2. **Separate audio sliders plus subtitles/visual cue labels** for footsteps, calls, and environmental sounds. Use text and symbols as well as color so players can distinguish cues without relying on color perception or hearing alone.
3. **Readable interface settings** for text size, contrast, and reduced camera shake.

The sound labels are the highest priority because audio deception is the game's signature mechanic. If a player cannot hear a cue or distinguish a cue category, the central decision can become unfair. A visual, non-color-only cue preserves the uncertainty while giving players another way to make an informed choice.

## Minimal data plan

Collect only what is needed to operate and improve matches:

- A pseudonymous platform/player identifier to handle matchmaking, bans, and support lookup.
- Match start/end, join failures, objective completion, and match-result events to find crashes and balance problems.
- Crash/error logs and game version/device category for troubleshooting.
- Optional support contact details only when a player asks for a reply.

Do **not** collect precise location, contacts, unrelated browsing history, always-on microphone recordings, or raw voice chat for routine analytics. Keep telemetry optional where it is not required for operation, set a short retention window (proposed 90 days for raw diagnostics), restrict staff access, and delete or aggregate it when it is no longer useful.

**Privacy choice explained:** the game needs to know whether a match failed and which build crashed; it does not need a player's real-world identity or stored voice recordings to answer those questions. Collecting extra personal data would increase harm if the data were exposed and could reduce player trust, so the plan uses pseudonymous match events and short-lived diagnostic logs.