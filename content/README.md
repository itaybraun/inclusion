# Inclusion Content

This folder is the source of truth for expert-written advisor content.

## Structure

- `advisors/<advisor-id>/advisor.json` identifies the advisor.
- `advisors/<advisor-id>/categories.json` defines the browsable question categories.
- `advisors/<advisor-id>/questions.json` contains the curated question catalog.
- `advisors/<advisor-id>/questions/<question-id>/answer.md` contains the editable rich answer for that question.
- `advisors/<advisor-id>/questions/<question-id>/answer-he.md` may contain a localized Hebrew answer.
- `advisors/<advisor-id>/questions/<question-id>/answer-ar.md` may contain a localized Arabic answer.
- `questions.json` stores localized question text and an `answerFiles` map keyed by language (`en`, `he`, `ar`).
- Questions may include a localized `shortQuestion` object for compact sidebar labels; the full `question` text remains the reading-panel title.
- `schema/` documents validation rules.

Markdown is the primary answer format because it supports headings, lists, bold text, links, and images while remaining easy for experts to edit. HTML may be permitted only for a deliberate rich-content extension, such as supported media embeds, with strict allow-list sanitization.

By default, only `published` content should be included in the public website and search index. Ari's ASD Guide is an explicit exception: it is accessible as a draft preview without an automatic expiry. Its questions and answers remain marked as drafts and must not be presented as expert-reviewed or published. The current Hebrew content is marked for human review; missing translations are omitted rather than silently replaced with English.
