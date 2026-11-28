# Private local episode history

Use this layout when history is enabled. Each adopter chooses a local, unsynced root outside Git. Keep the index, scripts and notes on that device. Confirm the intended path resolves there, including any symlinks. Keep history off cloud drives, hosted analysis or speech services, remote editors, and artifact libraries. A profile supplies a path. The run determines which reads and writes are authorized.

```text
<local archive>/
  history.md
  ep-0001/
    cut-001/
      script.txt
      notes.md
    cut-002/
      script.txt
      notes.md
```

**Before writing.** For a first episode, start from its sources. For a later episode, consult only the recent hooks and sign-offs and any particular earlier cut needed to check prior coverage or a callback. A document title or source link can locate a cut delivered to the intended audience. Check the segment itself to establish which idea listeners heard. Compare locally, using a local viewer or local text processing that keeps excerpts on the device. Check both the wording and the idea behind the hook. Keep a recurring sign-off when it works. Use the prior notes to distinguish an earlier suggestion from a result established by the new evidence.

For history comparisons, use only synthetic examples in tool output, prompts or editorial exercises. A local check can report a status such as “opening repeats” or “callback unverified.” Keep actual phrases, summaries from the archive, file contents and private links out of tool output and model context. If the local comparison cannot be done, use the current material on its own. For an undesignated, unreadable or missing archive, skip the history check and report that limit. Create an archive only at a specifically authorized local destination.

**After an approved or delivered cut.** Assign one stable local episode ID, e.g. `ep-0001`, and use it for revisions. Save the exact accepted narration used for that cut to `script.txt`, and its final listener-facing notes and public source links to `notes.md`. Keep bearer links and credentials out of both. Record a review copy's actual status. Save both files together and verify them locally before linking the cut in the index.

Use a new numbered cut directory when an approved script or its notes change. Preserve every earlier snapshot. Keep one entry per episode in `history.md`, pointing at the latest saved cut. On retry, compare the pair already on disk, reuse an identical snapshot, and reconcile the index if needed. Keep abandoned drafts in the working folder and outside the index. Use one writer per archive.

**Example index entry (fictional).** Use exact lines from the archived script. If a sign-off was omitted, record that. Mark uncertain fields for local author entry.

```markdown
## ep-0001 · cut-001 · delivered locally
[Reviewed script](ep-0001/cut-001/script.txt) · [Listener notes](ep-0001/cut-001/notes.md)

- Hook — “Which bird made the call after dark?”
- Sign-off — “You can hear the comparison in the episode notes.”
- What changed or stayed open — The recording narrowed the call to two species. Identification is still open.
```
