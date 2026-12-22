# FPGA AI Contest 2027: rules (draft)

> **Draft.** Not yet valid. Legal terms (eligibility by country, consent of
> minors, privacy, prizes and taxes) still have to be checked before launch.

## 1. Who can enter

1. Anyone can enter, alone or in a team of up to 5 people (team size to be confirmed).
2. Members under 18 need the written consent of a parent or guardian.
3. A person can be a member of one team only.
4. Employees of the organiser and of sponsors may enter but cannot win prizes
   (to be confirmed).

## 2. Categories

| Category | Who |
|---|---|
| Open | Anyone |
| Student | All members are pupils or students |
| Family / Youth | At least one member is under 18 |

A team chooses its category at registration. The jury may move a team to the
correct category.

## 3. Tracks

### Track A: AI on FPGA

The AI inference must run on the FPGA: in the FPGA logic, or on a soft CPU in
the FPGA with or without accelerators. A hard CPU on the same chip may run
control code but not the main inference.

Scored on:

| Criterion | Weight |
|---|---|
| Task result (accuracy or a task-specific metric) | 30 % |
| Efficiency (inferences per second per 1k LUT, energy per inference) | 30 % |
| Usefulness and creativity | 20 % |
| Documentation and reproducibility | 20 % |

### Track B: AI builds FPGA

The design must be created mainly by AI tools (chat assistants, coding agents,
own tools). Humans may guide, review, test and fix.

Scored on:

| Criterion | Weight |
|---|---|
| Design works on real hardware | 30 % |
| Share of work done by AI, as shown in the AI log | 25 % |
| Complexity and quality of the design | 25 % |
| Quality of the AI log and lessons learned | 20 % |

### Grand Prize

Entries that meet both Track A and Track B take part in both tracks and
compete for the Grand Prize. The jury decides the Grand Prize.

Weights are drafts and may change before launch.

## 4. Hardware

1. Any FPGA or FPGA board can be used, also a board the team builds itself.
2. The design must run on real hardware; simulation alone is not enough.
3. Finalists may be asked to show their design live in a video call or to
   send results the jury can check.

## 5. AI tools

1. Any AI tool can be used in both tracks.
2. Every entry states which AI tools were used and for what.
3. Track B entries include the AI log: prompts, agent sessions or
   transcripts that show how the design was built. Secrets (keys,
   passwords, personal data) must be removed first.

## 6. Submission

By **31 November 2027, 23:59 CET**, each team submits:

1. A link to a public repository with:
   - all sources needed to rebuild the design
   - build instructions
   - an open-source licence
   - a README describing the project, the hardware and the results
2. A demo video, at most 3 minutes
3. Track A: results in the given format (published with the starter kit)
4. Track B: the AI log and a short statement of what the AI did and what the
   humans did

## 7. Judging

1. Entries are checked for completeness and rule compliance.
2. Results may be rebuilt and measured again on the reference platforms.
3. A jury of FPGA and AI experts scores the entries.
4. Winners are announced online on **15 December 2028**.
5. The jury's decision is final.

## 8. Fair play

1. Entries must be the team's own work. Open-source code from others may be
   used if its licence allows it and it is credited.
2. False results or hidden human work in Track B lead to disqualification.
3. Be friendly in the community channels. Helping other teams is welcome.

## 9. Prizes

To be announced with the sponsors.

## Open points

- Legal check of the terms: countries, minors, privacy, prizes
- Final team size and employee rule
- Track A result format and test tasks
- Prizes per category and track
- Jury members
- Registration platform
