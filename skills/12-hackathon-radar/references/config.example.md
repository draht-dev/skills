# Hackathon Radar config (example)

Copy this file to `hackathon-radar.config.md` in persistent storage and replace every `<placeholder>`. The values after "e.g." are examples only.

```yaml
home: <home city>                     # e.g. Dortmund
timezone: <IANA timezone>             # e.g. Europe/Berlin
regions:                              # in-person events only inside these
  - <region or city>                  # e.g. North Rhine-Westphalia (Cologne, Düsseldorf, Ruhr area, Münster, Aachen)
  - <region or city>                  # e.g. Hamburg
  - <region or city>                  # e.g. Netherlands
max_train_time: <hours>               # e.g. 3; drop in-person events farther than this from home
excluded_regions:                     # too far, unless the event is online
  - <region>                          # e.g. Southern Germany (Munich, Stuttgart)
online: always                        # always | never | only-with-prizes

themes:                               # an event must overlap at least one
  - <theme>                           # e.g. AI agents, voice AI, robotics, hardware, dev tools, startups
prefer:                               # ranks higher when present
  - <signal>                          # e.g. cash prizes, sponsor tracks, contracts or pilots, investor access
avoid:                                # drop or rank lowest
  - <signal>                          # e.g. student-only, crypto-only, pure ideathons

eligibility:                          # facts used to check rules, keep it minimal
  student: <yes|no>
  team: <solo|team|either>            # flag events that do not match
  partner_programs: []                # e.g. programs the user is a member of, for invite-only events

sources: [devpost, mlh, luma, eventbrite, meetup, hackathon.com, taikai, lablab, hackathon-lists, local-scene, sponsors]
local_scene:                          # universities, city startup hubs, coworking spaces to check
  - <url or name>
sponsors:                             # sponsor event pages to check
  - <url or name>                     # e.g. ElevenLabs, Google for Developers, AWS

language: <language>                  # e.g. German
style: <style rules>                  # e.g. short, no em dashes
max_per_report: <n>                   # e.g. 3
dedup_file: <path>                    # e.g. ./hackathon-radar/reported.md
```
