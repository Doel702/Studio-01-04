# Team, Schedule, and Risks

This plan uses the eight STUDIO 01 jobs and its twelve tasks. It estimates **3,500 team hours across 30 weeks** (about seven months, or 2.9 full-time-equivalent people averaged across the schedule). It assumes a small, partly contract-based studio. Hours are estimates, not commitments.

## First funding gate: five-person prototype (weeks 1–4)

Do not commit the full project budget up front. The first milestone is a small, low-fidelity prototype: one graybox map, one generator objective, a basic Fear meter, and a few real/fake sound cues. Test it in one match with five people: one plays The Mimic and four play survivors. Use placeholder art.

**Proposed success signals, agreed before the test:** at least 3 of 4 survivors can explain a clue that affected why they trusted or questioned a sound; at least 3 of 4 describe staying together versus splitting up as a meaningful trade-off; and the team finds no repeatable defect that makes the sound cues impossible to distinguish. If any signal fails, revise and repeat the prototype test before releasing the next funding stage. A single five-person match is an early design signal, not proof of sales or market demand.

The prototype uses **300 hours and an estimated $13,156 cap**, both included in the 3,500-hour / $158,928 full-plan estimates. See budget-and-pricing.md. The remaining production budget is conditional on reviewing the test; it is not automatically committed.

## Eight jobs

| Job | Responsibility in this plan |
|---|---|
| Game designer | Defines match rules, objectives, fear behavior, and fair sound clues. |
| Programmer | Builds player movement, multiplayer, objectives, escape, fear, and hunter systems. |
| 3D artist/animator | Creates the Mimic, survivor, starting environment, and visual assets. |
| Sound designer | Creates real and deceptive footsteps, voices, ambience, and mix. |
| QA tester | Tests joining, fairness, clarity, fear cues, and map visibility. |
| Marketing manager | Prepares the store page, static ads, and release communications. |
| Player support specialist | Organizes player questions, bug reports, and update feedback. |
| Producer/project manager | Maintains the schedule, dependencies, budget, and release readiness. |

## Twelve-task schedule

Effort is shown by role in hours. The result column names a reviewable output for each task. Calendar windows overlap where work can proceed in parallel.

| # / stage | Calendar estimate | Task and effort estimate | Owner(s) | Must happen first | Result |
|---|---|---|---|---|---|
| 1 — Try the idea | Week 1 | Finalize match rules, survivor goal, and hunter goal. Designer 80h; producer 40h. | Game designer; producer | None | One-page rules and win-condition specification. |
| 2 — Try the idea | Weeks 1–2 | Plan The Mimic's fake footsteps and imitation voice abilities. Designer 50h; sound designer 70h; producer 20h. | Game designer; sound designer; producer | Task 1 | Ability rules and a cue sheet separating real, fake, and uncertain sounds. |
| 3 — Try the idea | Weeks 2–3 | Plan the starting map and searchable locations. Designer 60h; 3D artist 40h; producer 20h. | Game designer; 3D artist/animator; producer | Task 1 | Small-map layout with generator, search spaces, routes, and exit. |
| 4 — Make it | Weeks 5–10 | Create the first survivor, The Mimic, and starting environment. 3D artist 540h; designer 20h; producer 60h. | 3D artist/animator; game designer; producer | Task 3 | Consistent first-pass character and environment assets. |
| 5 — Make it | Weeks 3–12 (prototype slice in weeks 3–4) | Program movement, objectives, and escape. Programmer 500h; designer 20h; producer 60h. | Programmer; game designer; producer | Tasks 1 and 3 for prototype; finish the full loop after the week-4 gate. | Playable objective-to-escape loop in a development build. |
| 6 — Make it | Weeks 3–15 (prototype slice in weeks 3–4) | Build the Fear System and deceptive-audio abilities. Programmer 420h; sound designer 100h; designer 20h; producer 60h. | Programmer; sound designer; game designer; producer | Task 2 and the initial task-5 prototype slice; finish integration after the full task-5 loop. | Integrated fear and audio prototype with adjustable cue rates. |
| 7 — Test it | Weeks 15–18 | Test multiplayer connections and joining a match. Programmer 200h; QA 60h; producer 40h. | Programmer; QA tester; producer | Tasks 5 and 6 | Join/leave test report and a stable private test build. |
| 8 — Test it | Weeks 18–20 | Test hunter/survivor balance. Designer 30h; QA 80h; producer 20h. | Game designer; QA tester; producer | Task 7 | Balance notes and prioritized changes for the one-hunter/four-survivor match. |
| 9 — Test it | Weeks 18–21 | Test fear levels, sound clues, and map visibility. QA 160h; sound designer 50h; 3D artist 20h; producer 40h. | QA tester; sound designer; 3D artist/animator; producer | Tasks 4, 6, and 7 | Clarity/accessibility test report and resolved launch-blocking issues. |
| 10 — Release it | Weeks 21–24 | Prepare store copy and image/text advertisements. Marketing 120h; 3D artist 60h; designer 20h; producer 20h. | Marketing manager; 3D artist/animator; game designer; producer | Tasks 4 and 9 | Priced store-page draft and three non-video ad assets. Video ad is omitted by current direction. |
| 11 — Release it | Weeks 25–27 | Prepare the PC release and monitor early player feedback. Programmer 80h; marketing 30h; producer 40h. | Producer/project manager; programmer; marketing manager | Tasks 8, 9, and 10 | Release checklist, support handoff, and monitored release plan. |
| 12 — Release/support | Weeks 28–30 | Respond to problems, organize reports, and help fix issues. Support 100h; programmer 100h; QA 20h; producer 30h. | Player support specialist; programmer; QA tester; producer | Task 11 | Triage log, player replies, and first-update candidate. |

### Effort check

| Job | Hours across the twelve tasks |
|---|---:|
| Game designer | 300 |
| Programmer | 1,300 |
| 3D artist/animator | 660 |
| Sound designer | 220 |
| QA tester | 320 |
| Marketing manager | 150 |
| Player support specialist | 100 |
| Producer/project manager | 450 |
| **Total** | **3,500** |

## Three risks and backups

| Risk | Early warning | Backup plan |
|---|---|---|
| Multiplayer connection work takes longer than planned. | Players cannot reliably join or finish a private match by week 18. | Freeze nonessential features, spend the planned reserve on targeted network/QA help, and hold a private stability milestone before promising a release date. |
| Fake audio feels unfair or players cannot tell how to respond. | Testers repeatedly chase false calls without a usable way to verify them. | Reduce fake-cue frequency, add a non-color-only “unverified sound” icon and subtitle cue, and require a second clue before the strongest deception can trigger. |
| Art/code work slips and consumes the schedule buffer. | Two consecutive milestones miss their planned week or the forecast exceeds the approved budget. | Keep the first launch to The Mimic, four survivors, one small map set, and the core fear/audio/objective loop; defer extra hunters, cosmetics, ranked mode, open-world scope, and destructible environments. Re-plan rather than silently adding hours. |

The video-ad omission is a deliberate scope decision, not a completed deliverable.