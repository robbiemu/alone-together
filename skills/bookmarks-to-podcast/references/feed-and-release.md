# Feed and release checks

## Stage the listener's copy locally

1. Prepare a square, opaque RGB JPEG or PNG show cover, preferably 3000 × 3000, legible at thumbnail size. Use cleared art, with credits for its creator, the curator, the actual narration and any music. Describe the cover on the companion page where it conveys information. Episode art is optional. [Apple show cover specifications](https://podcasters.apple.com/support/5514-show-cover-template)
2. Give each episode readable show notes, descriptive links to direct sources, and a text transcript that follows the final mix. Identify speakers and meaningful non-speech sounds. Include timed sections when useful and check them against the exported audio. Put the key direct source links for each audio segment in the episode description itself, grouped under the story title and, when useful, its verified timestamp. Include the original post and the specific primary work discussed when both are useful; avoid generic homepages and any source the audience isn't authorized to see. Mirror those groups on the companion page and link that page and transcript from the episode description. Don't rely on the show-level About panel or automatic timed links. If the target player strips link formatting, try visible full URLs and verify the result; keep the companion page as a fallback. Use the same access scope for the feed, companion material, cover and MP3. [Apple transcript guidance](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts)
3. Stage RSS 2.0 with the show's title, description, language, author, category, explicit flag, link and cover. Include episode title, description, date with timezone, measured duration, and a persistent GUID. Use one distinct HTTPS enclosure per episode with the final file's exact byte length and correct media type (MP3 is `audio/mpeg`). Preserve GUIDs across rebuilds, moves and re-renders. Use versioned asset names for replacements so cached files can be distinguished. Parse the XML, resolve its asset references against the staged files, and compare lengths, types and art dimensions before upload. If a destination is undecided, use reserved `.invalid` URLs and label the package a local draft. Replace and revalidate them before serving. [Apple RSS requirements](https://podcasters.apple.com/support/823-podcast-requirements)
4. Check voice, music, source permissions and applicable synthetic narration disclosures against the intended route. For an unlisted Apple feed set `<itunes:block>yes</itunes:block>` to signal catalog exclusion. Enforce access at the host. Treat the entire bearer URL as a secret, including URLs for assets that contain it. Keep it out of public notes, repo files, screenshots, logs and validators that receive the URL. Use a private route for the listener's copy. [Apple content guidelines](https://podcasters.apple.com/support/891-content-and-subscription-guidelines)

## When a highlight is requested

Cut a self-contained passage from the approved master, keeping any caveat that changes its meaning. Record the time range on that cut. Supply a transcript or captions and a descriptive link to the episode. Verify the destination and any start time as the intended listener. Share only with approval for the clip and its audience.

## On an authorized release

Tie approval to the reviewed cut, audience, feed and signed-in hosting account. For scheduled releases, include the exact date, time and time zone in that approval. Resolve any unapproved changes to billing, plan, DNS or access before making them.

Stage and verify assets privately. Until release, check that only authorized reviewers can open the draft feed, pages and media, even by direct URL. A future RSS date alone cannot prevent early access. Stage locally if the host cannot restrict access.

At the approved time, make the verified assets available to the intended audience and switch the feed last, or release atomically. If an upload or check fails, preserve the last working feed. On retry, inspect what already exists and reuse the episode GUID.

| Check | Evidence to collect privately |
| --- | --- |
| Feed and artwork | Fetch the served RSS over HTTPS and parse it. Follow its notes and transcript links. Retrieve and inspect the cover at the URL in the feed. For an unlisted feed, check that missing or wrong access tokens deny access to the feed **and** its assets. |
| Enclosure | At the URL actually in RSS, HTTPS HEAD returns success with the correct type and full byte length. A bounded GET with `Range: bytes=0-1` returns 206, `Content-Range: bytes 0-1/N`, and exactly the first two bytes of the final MP3, with `N` equal to its length. An advertised range header alone is insufficient. |
| Listener | In the chosen player, follow the show by URL, inspect show art and episode metadata, start playback, seek forward, tap a primary source link for each story from the episode details, and open the companion notes and transcript. If testing updates, use the next separately approved release to check refresh and, if enabled, notifications. [Apple's follow-by-URL test](https://podcasters.apple.com/support/828-test-your-podcast) |

Report what played, what was verified only over HTTP, and what remains for a listener to check. If player access is unavailable, give the owner a short private follow-and-seek test. A directory submission or a share of the unlisted URL requires its own authorization.
