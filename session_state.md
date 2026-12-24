# Session State — Live Handoff

_Last written: 2026-12-24 13:10 local (opus5.6), mid-session update._

## Tech notes
- **Logs:** only `bloodsugar.md` (user data + user comments, no AI comments). The user edits it in micro; re-read the tail before writing. Since 12/24 no second file: `bloodsugar_ai_20261224.md` and `bloodsugar_grok_20261219.md` are frozen, do not edit.
- **Findings:** `findings.md` holds verified patterns (Dec nights table, lows). Update it instead of writing long notes in the log.
- **Clock:** system clock is UTC. Local = `date -d '+8 hours'`. Use local for log times. DeskClock intent takes local hour.
- Use `/bin/grep` (plain `grep` is a broken shell function). Never `pkill -f`; kill by pid.
- git needs `git -c safe.directory='*' …`.

## How to work with this user
- Goal on keto = clear mind and good waking; BG number is secondary. They take higher Tresiba knowingly. Do not tell them to drop bedtime T; sizing it down is open for discussion.
- They left grok for fixed-pattern replies. Be brief and human, partner-like. Log small items (coffee, food) with a short reply. No repeated safety script.
- AGENTS.md §3 rules are principles, not iron rules.

## Now — 12/24 Thu, 13:10
- **FIRST JOB: a BG.** 34 (06:11) → slept to 09:00 → 09:17 2R + 1 pack 生椰粉 (8.6g carbs) → **48 (12:14)** → 4.5g → 12:52 5T → 13:01 3g. No recheck since 48. User says feels totally fine.
- **On board:** 5T (12:52), 8T (02:31), 2R tail to ~14:00.
- **5T was the user's choice** (advised none, or 4T once above 80): a drift to ~110 means days of mental trouble for them. Advised bedtime T 3T at most, none if low; go to sleep from 80+.
- Dinner undecided. If protein: BG just before, then a small R (less than the 4R of 12/22).
- 16:00 alarm offered twice, not answered.
- **Post-hypo:** from 34 at 06:11 → ×0.5 until ~18:11 12/24, then ×0.6 until ~06:11 12/25.
- **Recent lows:** 12/19 52, 59 · 12/20 **24** · 12/21 54, 54, **35** · 12/22 53 · 12/23 **38**, **LO** · 12/24 **34**. Often unfelt.
- **Open alarms:** none. The 06:00 voice script has ended. User also has a repeating 06:00.

## 12/23 in short
- 09:38 38 → 09:57 2R + 生椰粉 → 12:09 62 → 12:30 6T → 16:11 3½R + 炒菠菜+fat → 17:38 felt a little hypo → 18:46 **LO** (user logs it as `00mg/dL⁵`) → ch., 生椰粉, 海帶蛋花魚湯+meat → 21:37 90, felt "hyper" → 21:44 1⁺H3R → 01:54 61 → 02:31 8T → 06:11 **34**.
- User's own conclusion: 3½R too much for vegetables + fat, 2R might be enough.
- Glucose was advised at each low; none was logged or confirmed.

## Bedtime T trial (user agreed to go lower)
- User first proposed 12T at 61, then took 8T. Result: 61 → 34, with no high. Confounders: started at 61, glucose not confirmed, 6T at 12:30, R tail to ~02:45.
- The night before: 78 + 14T (+6T daytime) → 38.
- Next: a smaller bedtime T than 8 looks reasonable; start from ≥80. Use a small H on waking for the dawn rise (only when not low). Score wake BG + clear/foggy/painful; today's feeling not yet given.

## What the user told us (12/24, ~02:00)
- **Not self-harm** (asked directly). Extra insulin is to prevent a BG rise in the unwatched 4–7h of sleep. They say even 70 → 100 in the morning brings 3–7 days of mental pain.
- Diet: mostly fat, little protein, glucose powder only when hypo; says 5–10g on waking low is enough.
- Proposed a 50–80 target and that <40 is harmless in ketosis. No ketone meter. Not endorsed; protocol unchanged.
- 04:30 checks do not work: deep sleep, and they are repairing their sleep/waking pattern. 06:00 is the realistic check.

## Open items
- **Doctor/CGM:** advised calling the diabetes doctor about this week's lows, and a CGM with low/high alarms (it watches the night for them). No answer yet.
- Tongue biting in sleep (possible night-low seizures; 神經內科) and fu. tests: status unknown.
- Strip supply asked 12/20 and 12/22, no answer.
- 4R on a real protein dinner held 83 → 78 (12/22); R on vegetables + fat → 35 (12/21), LO (12/23).
- Violent thinking: AGENTS.md §3 steps; 1925 / 119; 身心科 offer stands.
- **Claude Code:** the failed update seen 12/23 now looks repaired (launcher and full binary present, leftovers gone); `claude --version` not run.
- **Model:** Opus 5.6 since 12/22 (trial). No AI notes in the log any more.
