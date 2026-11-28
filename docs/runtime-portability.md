# Alone Together skills in Claude Code and Hermes Agent

Both skills use the Agent Skills format. A local podcast from supplied notes is the simplest first trial. Importing X bookmarks adds account access, vault permissions, and a ledger that the podcast skill can read. [Agent Skills specification](https://agentskills.io/specification)

## Load the complete skill folders

Keep each `SKILL.md` beside its `references/` directory when setting up the folders from `skills/`.

- **Claude Code.** Copy the folders into `.claude/skills/` in the checkout or link each directory there. [Claude Code skill locations](https://code.claude.com/docs/en/skills#choose-where-skills-load)
- **Hermes Agent.** Put the folders under `.agents/skills/` or `.hermes/skills/` in the checkout. Start the session in the checkout and use `hermes skills trust` to enable project skills. [Hermes project skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills#project-local-skills)

Use `/x-bookmarks-to-obsidian` or `/bookmarks-to-podcast` in either runtime. If a skill behaves differently than expected, check which copy loaded, especially if you have a personal copy with the same name. Check that it can open its bundled references.

## Verify X access before importing

Start with a read-only preview using an authorized connection to the official X API for the intended account. This is also the route the import skill requires for unattended runs. Keep any removal authority separate and specific to the exact post. [Import skill](../skills/x-bookmarks-to-obsidian/SKILL.md#use-the-authorized-transport) · [X Bookmarks API](https://docs.x.com/x-api/posts/bookmarks/introduction)

For a manual browser trial, Claude Code can use a signed-in Chrome or Edge session through the Claude in Chrome extension. Hermes starts with a fresh Chromium profile by default. Name or confirm the personal browser for that run before opening it. Check that the supported interface can verify the intended account, reuse a suitable tab if one exists, and release control between UI steps. [Claude Code browser integration](https://code.claude.com/docs/en/chrome) · [Hermes browser tools](https://hermes-agent.nousresearch.com/docs/user-guide/features/browser)

## Scope the independent editor

Send the authorized editor the draft and the evidence needed to review it. For the podcast, send the complete spoken script that will be rendered. Claude Code can use a fresh subagent with restricted tools. Hermes `delegate_task` gives the editor a fresh conversation and inherits the parent’s tools. If the parent can remove bookmarks or reach private material outside the editor’s scope, use a separately permissioned editor. [Bookmark editorial prompt](../skills/x-bookmarks-to-obsidian/references/editorial-prompt.md) · [Claude Code subagents](https://code.claude.com/docs/en/sub-agents#restrict-which-tools-a-subagent-can-use) · [Hermes delegation](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation)

## Check private paths and the ledger

Check paths from the machine and working directory that will run the skill. For ledger-based runs, supply the vault and ledger paths. For audio, choose a private output folder. Give the settings inline or designate a profile outside the checkout. If relevant context lives in another runtime’s chat history, supply the authorized excerpts. [Bookmark profile](../skills/x-bookmarks-to-obsidian/references/workflow.example.md) · [Podcast profile](../skills/bookmarks-to-podcast/references/workflow.example.md)

If you plan to alternate runtimes, agree on one example ledger record showing the post ID and permalink, original UTC retrieval time, batch and order, verified note path and save time, and bookmark state. Use one writer per account and vault. The podcast selects by retrieval date in the user’s timezone and reads the verified note. A saved note can qualify while its post is still bookmarked. [Ledger handoff](../skills/bookmarks-to-podcast/references/bookmark-ledger.md)

## Check local audio and playback

Check that the render machine has a working local voice and MP3 encoder. Render a short audition, then play the exported pilot against the reviewed script. Automated checks can catch an empty or truncated file. If nobody can listen to the final mix yet, deliver it as a review copy. [Voice and hosting choices](../skills/bookmarks-to-podcast/references/choices.md) · [Render and listen checks](../skills/bookmarks-to-podcast/SKILL.md#render-listen-and-deliver)

## Try one small run at a time

1. Make a one-minute local MP3 from a supplied note and primary source. Check that the spoken claim and its qualification match the reviewed script and that the notes link to the evidence.
2. Preview one bookmark. Confirm the account and check that the result identifies a possible note destination or reports what is missing. The preview leaves the vault and X untouched.
3. Process one bookmark with an authorized editor and leave it bookmarked. Then use the other runtime to select the verified save by import date. On resume, check that the original post ID and retrieval time are reused.

The [first-run setup proposal](first-run-setup-proposal.md) has sample requests and expected outcomes for each pilot.

## Scheduling imports

Give the scheduled runner the skill, designated profile path, and authorized X API connection. Check that the runner can reach the private vault. Claude Code Desktop can schedule on the machine that holds the vault. Hermes cron starts a fresh session, so include the profile path in the job and set `--workdir` if you use project-relative paths. [Claude Code scheduling options](https://code.claude.com/docs/en/routines) · [Hermes scheduled tasks](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron)
