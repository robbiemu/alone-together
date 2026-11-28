# Alone Together

Alone Together helps you turn the things you save on social media into notes you can use in your own work. Start with the posts you’ve already bookmarked. Keep what matters, connect it to what you’re working on, and decide what you’d like to share back. The plan is to make it possible to turn a few of those stories into a small podcast for yourself or people you know.

Each person runs their own workflow, keeps their own material, and decides what to share. The starter includes one reusable skill for X bookmarks. The podcast workflow, feed tools, and optional directory of independently hosted shows are on the [roadmap](ROADMAP.md).

## Turn X bookmarks into Obsidian notes

The [bookmark skill](skills/x-bookmarks-to-obsidian/SKILL.md) records each post in a private retrieval ledger before research. It checks the original post, useful linked or quoted posts, primary sources, and any relevant replies it can verify are yours. It searches your vault and relevant prior conversations for the work the bookmark belongs with. It asks about your intent only when the answer would change the note, with a limit of three questions per run. An independent editor reviews the draft before it’s saved and checked in the vault.

The skill can leave your bookmarks in place throughout. Removing one requires separate authorization for the exact post, a verified saved note and ledger entry, and confirmation from X that the removal succeeded. The skill releases browser control as soon as the current browser step is done, including before off-browser research or an editing wait.

## Try one bookmark

1. Copy the entire [`x-bookmarks-to-obsidian` folder](skills/x-bookmarks-to-obsidian/) into `.agents/skills/` in a private Codex workspace. Keep the `references/` folder with it. If you already have a personal skill with the same name, select the workspace copy in the skill picker. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
2. Copy the [workflow profile example](skills/x-bookmarks-to-obsidian/references/workflow.example.md) to a private file outside this checkout. Fill in the X account, vault root, and ledger path you want to use. Give Codex access to those locations and to an independent editor before processing. Keep credentials in the authorized tool’s credential store.
3. In a Codex chat for that workspace, type `$` and select `x-bookmarks-to-obsidian`. Ask `Preview one X bookmark using the workflow profile at <private file path>.` Preview only reads. For a one-item pilot that saves a note, ask to process one with the same profile and leave it bookmarked.

A manual run can use a supported, signed-in browser you permit for that run, or an official API connection you’ve configured and authorized. For a browser on your personal desktop that can take focus, name or confirm the browser for that invocation. An unattended run requires the official X API, with separate authorization for the account, access scope, and any spending. [X Bookmarks API](https://docs.x.com/x-api/posts/bookmarks/introduction)

Keep your profile, vault, retrieval ledger, source material, and any future episode files outside this checkout.
