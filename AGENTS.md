# CCA-F Study Vault

Obsidian vault of study notes for the Claude Certified Architect – Foundations (CCA-F) exam. Start at `Home.md`.

## Layout
- `Concepts/`: one topic per note.
- `Domains/`: the 5 exam domains. Each task statement is a heading listing the notes that cover it.
- `Scenarios/`: the 6 exam scenarios, plus `Exam-Scenarios.md` on telling them apart.
- `Reference/`, `Resources/`: technology reference; exam guide and links.
- `Courses-by-Anthropic/`: Anthropic's courses, listed in `Courses-by-Anthropic-Overview.md`, one subfolder per course with notes.
- `Courses-by-Anthropic/Building-with-the-Claude-API-Course/`: Anthropic's Building with the Claude API course, one `Claude-API-*.md` note per chapter (prompt evaluation and prompt engineering share one), listed in the hub `Building-with-the-Claude-API-Course-Overview.md`. Each starts with links to the previous chapter, the hub and the next. New course material goes in its chapter's note.
- `assets/`: every image, PDF and HTML diagram, including the official exam guide.
- `Study-Tracker.base`, `Exam-Map.canvas`, `Exam-Tips.md`: views built from the notes.

## Writing
- The notes are a refresher to read in minutes before the exam, so keep everything short. A slide carries its own detail: write only what it leaves out.
- When a slide or the course text is no longer true (a limit, a default, a parameter the current model rejects), add one line under it on what changed ("has moved since the slide: …"), checked in the current docs.
- End each section with one line on what the exam asks about it, linking its task or scenario. Material the exam guide doesn't cover gets a not-in-exam badge instead. A likely exam trap also gets an exam tip.

## Conventions
- File names use dashes, never spaces.
- Link with `[[wikilinks]]`. Link a task as `[[Domain-N-…#N.M <task statement>|Task N.M]]` and a scenario as `[[Scenario-N-…|Scenario N]]`.
- A new concept note gets properties `type: concept`, `domain`, `tasks`, `tags`, `aliases`, `confident: false`, and a line under each of its task headings in the domain note.
- An exam tip is a `> [!tip] Exam tip` callout followed by a `^exam-tip` line, embedded in `Exam-Tips.md`. A second tip in the same note takes `^exam-tip-2`.
- A not-in-exam badge is a one-line `> [!not-in-exam] Not in the exam: <what>` callout, styled small and yellow by `.obsidian/snippets/study-vault.css`. It goes right under the heading (and its `---`) when the whole section is out of scope, otherwise where the out-of-scope part is.
- A pasted image (a course slide or screenshot) is copied unedited into `assets/` as a PNG (convert WebP or JPG), named with dashes and a topic prefix (`Tool-Use-…`, `RAG-…`). Embed it with a relative Markdown image link, not `![[…]]`, whose alt text says what the image shows: `![What the slide shows](../../assets/RAG-Vector-Database.png)`, with one `../` per folder between the note and the vault root.
- An interactive HTML diagram gets a PNG snapshot with the same name, embedded like any image, with a link to the HTML under it. Obsidian can't run HTML inside a note, so the link opens it in the browser.
- Obsidian is often open. After editing files in `.obsidian/`, reload it with "Reload app without saving".
