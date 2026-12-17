---
name: draft-text
description: Drafts a piece of text (a reply, email, ticket comment, message, post) in a git-ignored drafts file in the working directory and opens it in the side pane, where both of us can edit it. It never sends or posts the text. Use when the user asks to draft or write some text for them to send or post themselves, or invokes /dc:draft-text.
---

Draft the requested text in a file that I can read and edit in the side pane, then iterate on it with me.

Why: drafts like this usually take several rounds of changes. With the draft in a file open in the split view, I always see the current version in full, next to our conversation, while chat stays free for discussing changes. I also want to tweak the wording myself, directly in the pane. A draft pasted into chat scrolls away, and after a few revisions it's unclear which copy is the latest. So there must be exactly one file, always holding the latest version, and it should stay open in the pane.

- Write the draft to a Markdown file in a `.drafts/` folder in the session's working directory. Give it a short descriptive name, for example `.drafts/reply-to-john-update.md`.
  - Don't use the scratchpad or a temp directory: the side pane shows files from there read-only, so I can't edit them.
  - Keep it out of git without touching the repo's `.gitignore`: add a `.drafts/` line to the local exclude file, whose path `git rev-parse --git-path info/exclude` gives (this also works in a worktree). Add it only if it's not already there. If the working directory isn't a git repo, skip this step.
- The file contains only the text to send. Notes, caveats, open questions and placeholders to fill in go in chat, not in the file.
- Open the file in the side pane (the host's show-file tool if available). Otherwise give the complete absolute path.
- Don't repeat the whole draft in chat, so there's only one copy to keep track of. Say briefly what you drafted, list anything I need to fill in or decide, and note any choices you made that I may want to change.
- When I ask for changes, read the file again first, because I may have edited it myself since your last change. Keep my edits, and change only what I asked for. Edit the same file in place so the pane updates and what I'm looking at is always the latest. Never create a new file per revision.
- If I've given arguments with the command, treat them as what to draft. If it isn't clear what to draft, use the most recent thing we discussed drafting.
- Light Markdown is fine where it will paste cleanly into the destination. Use plain text when the destination won't render Markdown (for example an email).
- Never send or post the text yourself. Drafting is all this does: I send it.
- Don't delete the draft when we're done. I may still want to copy from it. It's git-ignored, so it does no harm.
