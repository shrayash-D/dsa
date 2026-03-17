# Assessment & Mock Strategy (TCS NQT-focused)

Aim: convert practice into exam readiness through timed mocks and mistake analysis.

Mock cadence:

- Weeks 1–4: 1 quick mock/week (60–90 mins)
- Weeks 5–10: 1 full mock/week (90–120 mins)
- Weeks 11–12: 2–3 full mocks/week (simulate exam day)

During mock:

- Use single language, timebox each question, start with easiest
- For coding questions: write sample input tests and 1–2 edge cases

Post-mock analysis:

- For each incorrect/inefficient problem, log: root-cause (misread / edge-case / algorithm), time spent, and fix action
- Re-solve the same problem within 24–48 hours without looking at solution; compare implementations

Mistake log format (CSV/Markdown suggested):

- Problem | Platform | Date | Root cause | Fix action | Status (re-solved?)

Exam-day tips:

- Read all problems first, pick one you can solve quickly
- For tricky problems, outline approach in comments then implement
- If you run out of time, write a clear approach and partial solution (partial credit sometimes awarded)

Resources for mocks:

- TCS NQT sample papers, HackerEarth NQT practice, LeetCode timed problems, GFG practice sets

Automation tips:

- Keep a folder of input-output pairs for quick local testing
- Use small harness scripts (Python) to run solutions against sample inputs quickly

If you want, I can generate:

- A `mocks/` folder with 6 sample mock templates and timers
- A small `mistake_log.csv` in the repo and an empty `mocks/` harness to run sample tests locally.
