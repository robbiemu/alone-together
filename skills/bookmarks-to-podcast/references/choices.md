# Voice, rights, and hosting choices

## Choose a local narrator

Audition on the device that will render the episode. Keep a private record of the runtime version, model repository and immutable revision, voice ID or preset, pronunciation settings, license version and intended distribution. Check the runtime, weights, voice or reference recording, and rights to the generated audio. A permitted model download still uses local inference. Obtain consent for a real person's voice.

- **Portable starting point.** Kokoro with `af_heart` is a candidate for an audition. The published model card identifies Apache 2.0. Check the exact components of the installation and the selected voice. [Kokoro model card](https://huggingface.co/hexgrad/Kokoro-82M) · [Voice list](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md)
- **Personal, noncommercial option.** On compatible Apple Silicon hardware, audition local Breeze TTS 2 if its terms fit the intended use. Under the self-hosted research and noncommercial license, commercial use of generated speech requires a separate written license, even if the creator owns the output. Keep the license that accompanied the selected weights. Check permissions for any use of its output in model training. [Breeze TTS 2 license, §§3, 5 and 7.3](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE)

## When the audience or distributor changes

Recheck the intended use against the recorded terms. Look for sponsorship or ads baked into the master, dynamically inserted ads from the host, and ads the listening platform can serve independently of the creator's monetization switch. Read the platform's license grant, including its right to sublicense, redistribute or promote the audio. The owner must be able to grant the rights the destination requests. Keep synthetic-narration disclosures in the audio and metadata as required. Check music, artwork and source excerpts separately.

Keep the affected release local or on its already-cleared route while rights are unresolved. Obtain applicable rights or audition a cleared replacement on the same passage. Re-render all affected narration, remix with cleared cues, listen again, update credits, transcript, offsets and enclosure metadata, and retain each episode's GUID. Get approval for the replacement release on its intended route. Previously downloaded copies may persist.

## Choose how people listen

A local file finishes a pilot. For sharing, confirm an unlisted URL, authenticated feed or public distribution and the target player. Anyone who obtains an unlisted URL can use or forward it. Test the chosen access method in that player. Following a URL in Apple Podcasts and submitting a show to its catalog are separate actions.

Use a host the owner authorizes. One option for an unlisted feed is a **private Standard R2 bucket behind Workers Free**. Where read exposure needs a cap, route every asset request through the Worker. Authorize the path before storage access, allow at most one R2 read per admitted request (including HEAD or range GET), close public bucket endpoints and other bypasses, and fail closed on quota exhaustion. A probe followed by a second read defeats that bound. The allowance is shared with other Workers. Storage, writes and other clients can still cost money. Check the selected account, plan, billing prerequisites and usage before proposing changes. Apply the same access, budget and HTTPS media checks at an alternative host. [Worker limits](https://developers.cloudflare.com/workers/platform/limits/) · [R2 pricing](https://developers.cloudflare.com/r2/pricing/) · [Cloudflare billing policy](https://developers.cloudflare.com/billing/understand/billing-policy/)
