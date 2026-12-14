# indie-radarr-list

New independent films found every third day by a scheduled Claude task: new releases at O Cinema (Miami Beach), IFC Center, Film Forum, Metrograph and AMC Lincoln Square (independent titles only), plus the lineups of major film festivals that just ended.

- `picks.json` — the films, with descriptions. The Movie Dashboard on the Mac mini reads it; choosing Want there adds the film straight to Radarr.
- `festivals.json` — the festivals the task follows, with dates. The dashboard shows it as a calendar; the task updates dates as festivals announce them.
- `radarr.json` — an older Radarr list file, kept empty; no longer used.
