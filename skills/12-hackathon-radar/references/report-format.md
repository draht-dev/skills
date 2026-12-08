# Report and dedup format

## Report entry

Write in the configured `language` and `style`. One numbered block per event, fields in this order, empty fields left out except prizes and deadline:

```markdown
1. [<Event name>](<official link>)
Date: <start> to <end> (<duration if short, e.g. 48h>)
Place: <venue, city> | online | hybrid (<city> or online)
Deadline: <application or registration deadline>, <time> (<timezone label>). Submission: <if different>
Theme: <one or two lines, tracks if any>
Prizes: <total pool, top prizes, cash vs credits> | not announced yet
Train from <home>: approx. <h:mm> (in-person only)
<One-line fit note or catch: team required, paid ticket, approval needed, student-heavy>
```

Close the report with one line: nothing was registered, a go per event is needed.

Rules:

- Dates in the user's locale format. Times converted to `timezone` with a zone label.
- Link the official event page, not an aggregator.
- No hype words. Facts first, the fit note last.

## Dedup file

Plain markdown, one line per reported event, newest at the bottom:

```markdown
# Reported hackathons
<!-- name | link | dates | place | reported on (YYYY-MM-DD) | status -->
<Event name> | <link> | <YYYY-MM-DD to YYYY-MM-DD or "until YYYY-MM-DD"> | <city or online> | <YYYY-MM-DD> |
```

`status` is empty by default. Set it to `registered`, `applied`, `waitlist` or `declined` only after the user acted or gave a go. Before reporting, match candidates against the link column, then against name plus year.
