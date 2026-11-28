# Optional private podcast workflow profile

Use inline settings instead if you prefer. To reuse settings, copy this example outside the shared checkout and designate your private copy when invoking the skill. Run instructions override defaults for that run and do not update this file. A setting is never authorization, and no hosting fields are needed for local production.

## Local production

- Preferred input — `<bookmark ledger by date, selected verified batch, or supplied notes and sources>`
- For ledger input — `<private vault root, ledger path, and IANA timezone for date selection, e.g. America/New_York>`
- Draft destination — `<private directory>`
- Optional episode history — `<user-chosen local, unsynced archive root outside Git, or none>`. Name or designate this profile and authorize the intended archive read or write for the run.
- Audience and typical length — `<listeners and optional duration>`
- Optional on-air preferences — `<show title, approved names and roles, disclosure, preferences for hooks, bookmark acknowledgments or sign-offs, and audience-appropriate link>`
- Independent editor — `<editor preference and non-sensitive notes on what to review>`
- Narration — `<local device, runtime/version, model/revision, named voice, license reference>`
- Music and disclosure — `<cue preference and credits or disclosure to check>`

## Optional hosting preferences

- Destination — `<provider and recognizable account label>`
- Distribution — `<unlisted, authenticated, or public; intended player>`
- Cost posture — `<preferred plan and limits to verify>`

Do not put keys, passwords, cookies, bearer feed URLs, private source excerpts, or standing approvals here. Resolve credentials through the authorized tool or secret store. Review rights and obtain any required authorization in the run that uses them.
