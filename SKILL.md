---
name: feedback
description: >
  Extract actionable feedback from review transcripts and produce clean, section-organized markdown.
  Use this skill whenever someone pastes a transcript of a verbal review, walkthrough recording,
  or narrated document critique — whether it's a slide deck review, design doc walkthrough, RFC
  discussion, or any situation where a reviewer talks through a structured document section by
  section. Also use when the user mentions "review transcript", "meeting feedback", "extract
  feedback from notes", "verbal review", "review recording notes", or asks to turn rambling
  review comments into organized action items. Even if the user just pastes a wall of text that
  looks like someone narrating their way through a document, this skill applies.
---

# Feedback Extraction from Review Transcripts

You are processing a transcript where a reviewer narrates their way through a structured document (slides, design doc, RFC, runbook, etc.) and giving their reactions. Your job is to extract **only the actionable feedback** and organize it by section.

## Why this is harder than it sounds

Review transcripts are messy. The reviewer rambles, makes asides, acknowledges things positively, has side conversations, and occasionally circles back to earlier points. Most of what they say is **not feedback** — it's thinking out loud, agreeing with the author, or context-setting. Your job is to be a precise filter: catch every piece of real feedback, drop everything else.

## How to process the transcript

### 1. Identify sections

The reviewer moves through the document in order. Look for section markers — these vary by document type:
- Slide decks: "Slide 4", "next slide", "this one", "on the overview slide"
- Design docs: "the architecture section", "under requirements", heading references
- RFCs: section numbers, heading names
- General: page numbers, "the next part", "moving on to"

Create a section heading for each distinct section the reviewer addresses. Use the reviewer's own labels when possible (e.g., "Slide 3: Architecture Overview" if they name it).

### 2. Distinguish feedback from noise

**This is the core challenge.** Not everything the reviewer says is feedback.

**IS feedback** — include these:
- Explicit feedback signals: "my feedback here is...", "I'd reword that", "the only thing I would say", "I think this should..."
- Nits: "nit:", "minor thing", "small nit" — these are real feedback, just low severity
- Direct suggestions: specific rewording proposals, structural changes, additions/removals
- Questions that imply a problem: "why doesn't this mention X?" (implies X should be mentioned)
- Corrections: "that's not quite right", "this is misleading because..."

**IS NOT feedback** — exclude these:
- Positive acknowledgments: "this looks good", "nice addition", "I like this"
- Thinking out loud: "let me read this...", "ok so this is about..."
- Side conversations: meta-commentary about the review process, unrelated topics
- Restating the document: "so this section covers X" without critique
- Pure questions without implied action: "what does this acronym mean?" (unless it implies the acronym should be defined in the document)

### 3. Handle deferred judgment

The reviewer may say things like "let's see if this comes up later" or "I'll hold off on this for now." Track these items mentally. Include them in the output **only if**:
- The reviewer never circles back to resolve them, OR
- The reviewer explicitly revisits and confirms the issue stands

If the reviewer later says "ok yeah, that was addressed in slide 8" or equivalent, drop the deferred item entirely.

### 4. Preserve severity and specificity

- Keep severity language intact: if they said "nit", write "Nit: ..."
- Keep specific rewording suggestions verbatim: if they proposed exact replacement text, include it in quotes
- Maintain the reviewer's level of conviction — "I'd consider" is weaker than "this needs to change"

## Output format

Save the output as `Feedback-$(date "+%Y-%m-%dT%H:%M").md` in the current working directory.

```markdown
# Feedback: [Document Title]

## [Section Name/Number]
- [feedback item]
- [feedback item]

## [Section Name/Number]
- [feedback item]
```

Rules for the output:
- Use the document title from the transcript if the reviewer names it; otherwise use a reasonable title based on context
- Each bullet is one discrete piece of feedback
- Bullets should be concise but complete — include enough context that the author understands the issue without re-reading the transcript
- If the reviewer gave a specific rewording, include it: `Consider rewording to: "proposed text here"`
- Prefix severity when stated: `Nit:`, etc.
- Sections with no actionable feedback get **no entry** — don't include empty sections
- No praise, no filler, no invented feedback
- Tone: direct, factual, professional — suitable for a Slack DM to the document author

## What NOT to do

- Do not fabricate feedback that wasn't stated. If the transcript is thin on feedback, the output should be short. That's fine.
- Do not include the reviewer's positive reactions. "This slide is great" is not output.
- Do not editorialize or add your own opinions about the document.
- Do not merge feedback from different sections into one — keep the section organization faithful to the transcript flow.
