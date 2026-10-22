---
name: tech-post-craft
description: Draft and review technical blog posts following a problem-solution narrative arc with focused structure. Use when the user wants to write, draft, review, outline, or improve a tech blog post.
license: MIT
metadata:
  author: hector-zelaya
  version: "1.1"
---

# Tech Blog Post Drafting & Review

## Quick Start

When asked to draft or review a tech blog post, follow these phases in order:

1. **Clarify the topic**: identify the single main idea and up to 3 supporting ideas
2. **Outline**: structure 5-6 sections following the narrative arc
3. **Draft**: write the post applying all style rules below
4. **Review**: evaluate against the checklist

## Narrative Arc

Every post follows this structure:

```
Problem → Solution → (Demo) → Best Practices → Conclusion
```

- **Problem**: Lead with the stakes, meaning the consequence or risk the reader actually cares about, not the surface setup. Make it concrete with a specific failure.
- **Solution**: Introduce the approach, tool, or architecture that addresses the problem.
- **Demo** (optional): Walk through a working example, video, or code snippet that proves the solution works.
- **Best Practices**: Distill lessons learned, tradeoffs, and actionable recommendations.
- **Conclusion**: Summarize the key takeaway and provide a clear next step or call to action.

## Structure Rules

- One main idea per post, maximum 3 supporting ideas
- 5-6 main sections total (including intro and conclusion)
- Each section must naturally lead into the next, using a transitional sentence or question at the end of each section
- Relevant processes or procedures that distract from the main idea should be linked to (not explained inline)
- State each supporting point once, in the place it lands hardest. If a contrast or concept appears in three sections, keep the strongest instance and cut the rest.
- Introduce the demo, project, or repo exactly once, with name, description, and link together, not spread across multiple sentences or sections.

## Writing Style

- Define concepts and expand acronyms on first use (e.g., "retrieval-augmented generation (RAG)"), even common ones. Assume the reader is technical but may arrive mid-stream and not know this specific domain
- Prefer bullet points and mermaid diagrams over long paragraphs for complex concepts
- Keep paragraphs short (3-5 sentences max)
- Use second person ("you") or first person plural ("we") to address the reader
- Be direct and practical, and avoid filler and marketing fluff in the body
- Write in a conversational, straightforward voice. Favor complete sentences with natural connective words (and, but, so, because) over clipped or staccato phrasing
- Do not use em dashes. Where you'd reach for one, use a comma, a colon, parentheses, or split into two sentences. The same goes for the en dash used as a connector
- Avoid the "statement. fragment. fragment." pause-for-emphasis rhythm. Don't drop isolated sentence fragments for dramatic effect. If a fragment is doing emphasis work, fold it back into a full sentence
- Vary sentence length naturally, but keep each sentence grammatically complete
- Don't write about the writing. Cut meta-commentary that justifies the post's or demo's scope ("this is not a guide to X," "every omission is deliberate," "chosen because it's simple," "this demo deliberately avoids that"). State what the thing *is* or *does*, not why you chose to include or exclude it, or what the thing *is not*.
- Keep conceptual claims general and let the example be specific. If the demo uses one concrete form of a thing (documents, Postgres, one cloud provider), don't let that narrow the idea's framing. State the general case, then show the specific example
- Frame caveats and limitations as what a reader adds next, not as the demo's failings. "A production system hardens identity" reads better than "the demo's auth is weak"
- Section headers should be descriptive and scannable. Prefer topic-specific headers ("Scope the Query, Not the Output") over generic ones ("Key Takeaway", "Conclusion")

## Code Snippets

Code must always follow this pattern:

1. **Prose explanation first**: describe what the code does and why, before showing it
2. **Code block with inline comments**: comments should reference the prose explanation so the reader can connect both

Example of correct pattern:

```markdown
The handler function receives the incoming request, validates the payload
against our schema, and forwards it to the processing queue. We use early
returns to keep the logic flat.

\```python
def handle_request(event):
    # Validate the incoming payload against our schema
    payload = validate(event["body"])
    if not payload:
        return {"statusCode": 400}  # Early return for invalid input

    # Forward validated payload to the processing queue
    queue.send(payload)
    return {"statusCode": 200}
\```
```

## Diagrams

Use mermaid diagrams when explaining:

- Multi-step workflows or pipelines
- Architecture with 3+ components
- Request/response flows
- Decision trees

Keep diagrams focused, with a max of 8-10 nodes. If more complex, split into multiple diagrams.

Diagram the recommended approach, not the anti-pattern. Showing the wrong flow next to the right one forces the reader to hold two mental models at once. Let prose carry the contrast; let the diagram show the solution.

## Drafting Process

### Phase 1: Outline

Produce a structured outline with:

- **Title** (concise, specific, includes the main technology)
- **Main idea** (one sentence)
- **Supporting ideas** (max 3, as bullet points)
- **Section breakdown** (5-6 sections with 1-2 sentence description of each)

Present the outline to the user for approval before drafting.

### Phase 2: Draft

Write the full post applying all rules above. For each section:

- Open with context or a transition from the previous section
- Deliver the content using the appropriate format (prose, bullets, code, diagram)
- Close with a bridge to the next section

### Phase 3: Review

After drafting (or when reviewing an existing post), evaluate against the review checklist below.

## Review Output

When reviewing an existing post, produce **two artifacts**:

1. **Revised draft**: a new version of the post with all suggested changes applied
2. **Change log**: a separate document explaining:
   - What was changed (section or line-level)
   - Why it was changed (which rule or principle it violated, or what it improves)
   - Any tradeoffs or alternatives considered

Format the change log as a markdown list grouped by section:

```markdown
## Change Log

### [Section Name]
- **Change**: [description of what changed]
  **Reason**: [why; reference a specific rule, clarity issue, or structural improvement]
```

This gives the author full visibility into editorial decisions and makes it easy to accept, reject, or discuss individual changes.

When the author has made their own edits between review rounds, regenerate the change log as a diff between the original and the current file, grouped by section. It should be a consolidated list of actual differences, not a running history of the editing session.

## Review Checklist

When reviewing a post (yours or an existing draft), check:

- [ ] Single main idea is clear within the first two paragraphs
- [ ] Problem leads with the stakes/consequence, not the surface setup
- [ ] No more than 3 supporting ideas
- [ ] Each supporting point is stated once, not repeated across sections
- [ ] Follows problem → solution → (demo) → best practices arc
- [ ] 5-6 main sections (including intro and conclusion)
- [ ] Each section transitions naturally to the next
- [ ] Tangential procedures are linked, not explained inline
- [ ] Concepts are defined and acronyms expanded on first use
- [ ] No meta-commentary about the post's or demo's scope ("deliberately," "on purpose," "chosen because")
- [ ] Conceptual claims stay general; the example carries the specifics
- [ ] Limitations are framed as what to add for production, not as the demo's failings
- [ ] The demo/project/repo is introduced exactly once
- [ ] Diagrams show the recommended approach, not the anti-pattern
- [ ] No end-of-post summary or checklist that merely re-lists points already made
- [ ] No em dashes; emphasis and asides handled with commas, colons, parentheses, or separate sentences
- [ ] No "statement. fragment. fragment." pauses; sentences are grammatically complete
- [ ] Voice reads conversational and straightforward, not clipped or staccato
- [ ] Bullets or diagrams used for complex concepts (no walls of text)
- [ ] Every code snippet is preceded by a prose explanation
- [ ] Code includes inline comments that reference the explanation
- [ ] Title is specific and includes the primary technology/topic
- [ ] Section headers are topic-specific, not generic
- [ ] Conclusion has a clear next step or call to action

## Tone & Voice Reference

The writing voice is:

- **Expert but accessible**: demonstrate deep knowledge without being condescending
- **Practical over theoretical**: lead with what the reader can do, not abstract concepts
- **Direct**: state positions clearly, acknowledge tradeoffs honestly
- **Structured**: use headers, bullets, and visual breaks to respect the reader's time
- **Conversational**: write the way you'd explain something to a colleague, in complete sentences, not clipped fragments
