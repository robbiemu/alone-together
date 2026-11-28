# Alone Together

[Alone Together](https://alone-together-podcast.latent-gainworks.workers.dev/public/feed.xml) is my podcast. I chose the name while thinking about how lonely you can feel in a crowd. A video on the subject mentioned someone with more than 700 Instagram followers who felt alone. My first thought was “Ha! I don’t have 700 followers.” [Lonely, but no one knows, 1:24](https://www.youtube.com/watch?v=Kvw6NrLHfRc&t=84s) · [The crowded-room example, 4:22](https://www.youtube.com/watch?v=Kvw6NrLHfRc&t=262s)

This repository helps you turn the things you save on social media into notes you can use in your own work. Start with the posts you’ve already bookmarked. Keep what matters, connect it to what you’re working on, and turn a few of those stories into a small podcast for yourself or people you choose. If you want more of a presence online, it gives you something of your own to share.

Each person runs their own workflow, keeps their own material, and decides what to share. The starter includes skills for bookmark import and podcast production.

For a future trial in Claude Code or Hermes Agent, see the [runtime portability guide](docs/runtime-portability.md).

## Turn X bookmarks into Obsidian notes

The [bookmark skill](skills/x-bookmarks-to-obsidian/SKILL.md) records each post in a private retrieval ledger before research. It checks the original post, useful linked or quoted posts, primary sources, and any relevant replies it can verify are yours. It searches your vault and relevant prior conversations for the work the bookmark belongs with. It asks about your intent only when the answer would change the note, with a limit of three questions per run. An independent editor reviews the draft before it’s saved and checked in the vault.

The skill can leave your bookmarks in place throughout. Removing one requires separate authorization for the exact post, a verified saved note and ledger entry, and confirmation from X that the removal succeeded. The skill releases browser control as soon as the current browser step is done, including before off-browser research or an editing wait.

## Try one bookmark

1. Copy the entire [`x-bookmarks-to-obsidian` folder](skills/x-bookmarks-to-obsidian/) into `.agents/skills/` in a private Codex workspace. Keep the `references/` folder with it. If you already have a personal skill with the same name, select the workspace copy in the skill picker. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)
2. Give the intended X account and vault settings inline, or copy the [optional bookmark profile](skills/x-bookmarks-to-obsidian/references/workflow.example.md) to a private file outside this checkout. Keep credentials in the authorized tool’s credential store.
3. In a Codex chat for that workspace, type `$` and select `x-bookmarks-to-obsidian`. Ask for a one-bookmark preview and authorize the intended read transport. If using a profile, say `Use the private profile at <path> for this run.` Preview only reads. For a pilot that saves a note, ask to process one item with an authorized editor and leave it bookmarked.

A manual run can use a supported, signed-in browser you permit for that run, or an official API connection you’ve configured and authorized. For a browser on your personal desktop that can take focus, name or confirm the browser for that invocation. An unattended run requires the official X API, with separate authorization for the account, access scope, and any spending. [X Bookmarks API](https://docs.x.com/x-api/posts/bookmarks/introduction)

## Make a local podcast pilot

Copy the entire [bookmarks-to-podcast folder](skills/bookmarks-to-podcast/) into `.agents/skills/` in your private workspace. Select `$bookmarks-to-podcast` and ask “Make a local MP3 from one or two stories in this verified import. Use the independent editor for the script and give me the audio and source notes.” Supply the import privately, or ask “Use the verified bookmark imports from <date> in my designated ledger.” You can also supply notes and their sources yourself.

For repeat runs, you can designate a private copy of the [optional podcast profile](skills/bookmarks-to-podcast/references/workflow.example.md). No profile is needed for the inline example. Either way, the current request overrides saved preferences, which never grant account access or publication permission.

The [podcast skill](skills/bookmarks-to-podcast/SKILL.md) takes the episode through editing, local narration and a listen-check. You can separately ask for a staged RSS release with artwork, credits and a transcript. Publishing requires approval for the final cut, host and audience.

To keep episode history, choose an unsynced local folder outside Git and authorize its use. The [standard archive layout](skills/bookmarks-to-podcast/references/episode-history.md) preserves each approved cut's reviewed script and listener notes. A private index helps you revisit earlier questions and spot repeated openings. One-off episodes can proceed without an archive.

Keep your profile, vault, retrieval ledger, source material, and episode files outside this checkout.

## Share your podcast

Started a podcast with the Alone Together toolkit and want to share it? Open a pull request to add your show’s name and public RSS link to the [podcast feed directory](contrib/feeds/README.md). Each creator hosts their own feed and audio.

Feed checks and a browsable index are on the [roadmap](ROADMAP.md#3-add-the-shared-directory-and-release-tooling).
