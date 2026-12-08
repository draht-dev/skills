# Sources

Recipes per source. Pages are often JavaScript-rendered; prefer the JSON endpoints listed here, then a plain fetch, then a browser.

## Devpost

JSON listing, no auth:

```bash
curl -s 'https://devpost.com/api/hackathons?status[]=upcoming&status[]=open&themes[]=Machine%20Learning%2FAI&order_by=deadline&page=1'
curl -s 'https://devpost.com/api/hackathons?status[]=upcoming&status[]=open&challenge_type[]=online&page=1'
```

Each hackathon has `title`, `url`, `displayed_location`, `submission_period_dates`, `time_left_to_submission`, `prize_amount`, `registrations_count`, `themes`, `invite_only`, `eligibility_requirement_invite_only_description`. Page through `page=` until `meta.total_count` is covered. Open each candidate's `/rules` page for eligibility and the exact deadline with its zone (often PT or ET).

## Luma

Read a single event by its slug (the part after `luma.com/`):

```bash
curl -s 'https://api.luma.com/url?url=<slug>'
```

Useful fields: `data.event.name`, `data.event.start_at` / `end_at` (UTC), `data.event.timezone`, `data.event.geo_address_info` (city, country, mode), `data.sold_out`, `data.waitlist_active`, `data.ticket_types`, `data.registration_questions`, `data.hosts`. Approval-required events show it in the ticket types. Find candidates by web search (`site:luma.com hackathon <city>`) and on city discover pages such as `https://luma.com/<city>`.

## MLH

Season list at `https://www.mlh.com/seasons/<year>/events` (the season named by the year it ends). Check both the current and the next season. Many MLH events are student-only; verify in the event's own rules.

## Others

- **Eventbrite:** search `site:eventbrite.<tld> hackathon <city or region>` for each region; event pages carry the full date and venue.
- **Meetup:** search `site:meetup.com hackathon <city>`; mostly community and build days.
- **hackathon.com:** browse `https://www.hackathon.com/online` and country or city pages.
- **Taikai:** `https://taikai.network/hackathons`; strong on European corporate and web3 challenges.
- **lablab:** `https://lablab.ai/event` (may redirect); online AI hackathons, often sponsor-backed and short.
- **Hackathon lists:** curated lists and newsletters (e.g. regional hackathon calendars, GitHub awesome-hackathon lists). Treat them as leads; confirm every date on the official page.
- **Local scene:** university entrepreneurship centers, city startup hubs, accelerators and coworking spaces in `local_scene`. Check their event pages and newsletters.
- **Sponsors:** event or developer-community pages of the companies in `sponsors`. Sponsors announce their own hackathons and tracks there before aggregators do.

## Search queries

Run with the current and next year, for each theme and region:

- `<theme> hackathon <region> <year>`
- `hackathon <city> <month> <year>`
- `online <theme> hackathon <year> prizes`
- `<sponsor> hackathon <year>`

## Verification checklist

- Link opens and shows this year's edition.
- Dates and deadline read from the official page, not a listing card.
- Eligibility read from the rules, terms or FAQ.
- Team size and fees noted.
