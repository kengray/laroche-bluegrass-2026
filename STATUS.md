# Status & 2027 planning notes

Working notes on decisions made, decisions deferred, and why. Not a changelog
(see git history for that) - this is context for picking the project back up
each spring.

## 2026 season: closed out

Festival ran 29 July – 2 August 2026. Site saw 99 visits over the festival
window, mostly direct traffic, mostly phones, mostly France/Germany/UK.
Positive word-of-mouth feedback from people who used the site; calendar
subscriber numbers unknown.

End-of-season cleanup completed:
- `generate_ics.py` and `festival_v2.py` removed (superseded by `generate_all.py`)
- `point_rouge` legacy venue entry removed from `venues.json` - confirmed via
  business registry (Pappers, Société.com) as a renamed duplicate of
  "alliance": Le Point Rouge was sold via acte de vente to L'Alliance
  (Alliance Miec/Vaal) for €152,000
- Piotr Bułas & Garage Folks lineup confirmed (was TBC): Piotr Bułas (banjo),
  Rafał Jabłoński (guitar, vocals), Weronika Plutecka (fiddle), Łukasz
  Potoczny (mandolin), Edward Górecki (double bass)

## Deferred to 2027 planning

- **Favourites / follow-up flag.** Originally floated as a pre-festival
  "must-see" flag, but the more useful version is post-performance: a
  "must follow up" flag per band, ideally with a short free-text note
  (why flagged, e.g. "loved the harmonies" or "check for an album"). Could
  reasonably support both pre- and post-festival use with the same UI
  element. `localStorage`-only storage is fine for a single visitor on a
  single device but won't survive a phone swap or a cleared browser -
  worth deciding deliberately whether that's an acceptable limitation
  before building it, rather than discovering it later.
- **Star rating system.** Considered and set aside in favour of the
  favourites/flag idea above. A rating system implies aggregating scores
  across visitors, which would need a backend (even a simple hosted form
  or sheet) that the project doesn't currently have and hasn't needed
  building for anything else.
- **German-language support.** Assessed and deliberately not pursued for
  2026. GoatCounter shows German as the top browser language (38%) despite
  only 15% of visits from Germany, so it's probably partly French/UK
  visitors with German-set browsers rather than a genuine signal of
  demand. Decided against running a subscriber poll to settle it - polling
  a list Ken runs to justify a feature Ken might want felt self-serving.
  Better signal: wait for unprompted requests from actual visitors.
- **Sveltia CMS.** Evaluated, ruled out unless an independent collaborator
  ever needs to edit the schedule without going through the JSON files
  directly.

## Reminders for next time

- `SITE_VERSION` in `generate_all.py` only needs bumping for changes to the
  generator itself. Data-only edits (schedule/venue changes) regenerate
  the site correctly but leave the footer version unchanged - that's
  expected, not a sign the deploy failed. Check the Actions tab for a
  successful `github-actions[bot]` commit if in doubt.
- Cross-check data changes (venues, band details) against primary sources
  before committing, as done above for `point_rouge` and Garage Folks.
