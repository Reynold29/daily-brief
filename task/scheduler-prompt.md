# Daily Brief — scheduled-task prompt

Paste this into a Cursor Automation (weekday cron). It is deliberately short: `brief/SPEC.md`
is the source of truth.

---

Build Reynold Clare's Daily Brief for today (Asia/Kolkata).

Read `brief/SPEC.md` first and follow it exactly. It is the source of truth for this task and
it supersedes anything you might assume from the name. Also read `brief/content.schema.md`
before writing any content.

Two phases in one run. Phase 1 is the task sync — work out the lookback window from the most
recent file in `briefs/`, gather across whichever of Gmail, Calendar, Drive, Slack, GitHub,
GitLab, Jira, Linear, and Notion are actually connected, then update `state/TASKS.md` and
`state/DELEGATED.md` and write the dated task-sync note. Skip any source you cannot reach.
Never invent. On a Monday the window reaches back across the weekend — do not skip Friday
evening or weekend traffic. Phase 2 renders the brief from those files plus today's calendar.

Write `content.json` against the schema. Build with:

`python3 brief/build.py content.json briefs/brief-YYYY-MM-DD.html`

Do not hand-write HTML or CSS and do not read `fraunces-600.b64` into context — the script
substitutes it. Open or screenshot the HTML and actually look at it before delivering.

Commit `briefs/brief-YYYY-MM-DD.html` plus the task-sync note and any `state/` edits. A new
HTML file every day. Never overwrite an earlier brief and do not create `brief-today.html`.

Then Slack Reynold the GitHub permalink to that file, naming the single sharpest thing in it,
and reply with two or three sentences: the filename, the sharpest item, and anything the sync
could not confirm (including skipped sources). Do not recap the brief itself.

Nobody is watching when this fires, so do not ask questions. Where the spec leaves a judgment
call, make it, and note the call in your reply.
