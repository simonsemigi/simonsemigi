# AI “school secretary”: one list instead of five school systems

An AI agent checks five school systems every day and turns everything new into one task list in my dashboard. Own product, in daily use since autumn 2026.

| Metric | Value |
| --- | --- |
| Systems covered | 5 (InSIS, IS VŠTE, Moodle, Teams, Outlook) across two universities |
| Time saved | ~60 minutes a day of checking by hand |
| Missed deadlines | 0 – every deadline lands in one list with a direct link |

## The problem

I study at two universities at once: full-time at VŠE in Prague and part-time at weekends at VŠTE. Information is spread across five systems. Moodle holds materials and assignment deadlines, InSIS the timetable and exam dates, IS VŠTE the second school, Teams two courses that are not in Moodle, and e-mail the things that are nowhere else, such as a cancelled seminar.

Checking all of them took about 60 minutes a day. The real risk was not the time but a deadline hidden in a system I had not opened that day.

Two traps made it worse. Moodle shows deadlines of all seminar groups, so half of the upcoming items were not mine. VŠTE publishes assignments for full-time and part-time groups side by side.

## Alternatives I considered

| Option | Why not, or not alone |
| --- | --- |
| Keep checking by hand | Works, but costs time every day and depends on discipline in exactly the busiest weeks. |
| Official APIs or calendar export | Moodle has web services enabled, but the university does not let students generate an API token. InSIS can push events to the Office 365 calendar, but that covers only part of the information, not Moodle or Teams. |
| Classic scraper (headless script) | Every system sits behind university single sign-on. Storing my password in a script was a no-go, and each layout change would break it. |
| Notifications from each system | Five separate notification streams: the same noise in another place. |

## Why this solution

- **An AI agent in my own signed-in browser.** No stored passwords or tokens, and it reads pages the way I do, so small layout changes do not break it. Login always stays with me; when I am logged out, it says so and stops.
- **Read-only by design.** It never submits, fills in or posts anything, it only reads and downloads. This was a hard rule from day one, because one mistake there would cost far more than the time saved.
- **Output goes into my dashboard, not another inbox.** Each deadline becomes a task with a note and a direct link to the submission page. Lecture slides become one note per lecture: a summary on top, the full searchable text below.
- **Rules learned from real mistakes live in the agent's instructions.** Filter deadlines by my seminar groups, take assignments only from part-time groups, skip old deadlines, remember what was already seen.

Stack: AI agent (Claude) with browser automation, a scheduled daily run, and a Python + DuckDB dashboard (PySide6) that accepts JSON packets as its only write path.

## What I would do differently

- **Write the edge cases down before the first run.** The group filters were added only after a wrong task appeared in my list. A five-minute check of how each system labels groups would have prevented it.
- **Verify the output against a checklist, not by eye.** A task looked right because its time matched my timetable. I now confirm the group in three places: file name, document header and course page.
- **Push the official route harder first.** Asking the faculty for API access or turning on the InSIS calendar export would make part of the sync faster and more robust. The browser agent should cover only what is left.
- **Measure from day one.** The 60 minutes are my estimate; logging run time and items found would turn it into data.
