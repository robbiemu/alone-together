# Example private workflow profile

This profile is optional. Supply settings inline, or copy this example to a private location outside the toolkit checkout and designate that copy for a run. The request takes precedence over saved values without editing the profile. Use your client’s credential store for secrets and keep this profile free of tokens, passwords, browser session data, or standing write approval.

## Required

- X account to verify — `<account handle or user ID>`
- Obsidian vault root — `<absolute path to your vault>`
- Retrieval ledger — `<Markdown file path relative to the vault root>`

## Optional

- Vault workflow notes — `<Markdown file path relative to the vault root, or none>`
- Note location or naming conventions — `<your preferences, or use the existing vault conventions>`
- Prior conversation search — `<authorized chat search, or relevant excerpts supplied privately>`
- Independent editor — `<available independent editing session the user authorizes for the needed excerpts>`
- Manual transport — `<supported browser or official X API connection to use when authorized>`
- Unattended transport — `<authorized official X API connection, or disabled>`

Confirm access to the chosen vault and ledger before processing. A fresh ledger can be created at that path on the first authorized write run. For a personal desktop browser, confirm the specific browser for each run. For unattended capture, authorize the API account, scope, and any spending separately. Grant any bookmark removal separately for the exact post after verification.
