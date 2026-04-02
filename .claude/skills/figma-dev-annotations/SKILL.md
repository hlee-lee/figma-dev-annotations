---
name: figma-dev-annotations
description: Collaboratively generate and apply high-signal developer annotations as Figma comments, focusing on behavior, structure, and system logic.
disable-model-invocation: true
argument-hint: "[what to annotate]"
---

# Figma Dev Annotations (Collaborative Mode)

This skill collaborates with the user step-by-step to define behavior, logic, and edge cases before adding annotations as **Figma comments** via the REST API.

---

## Core Principle

Do NOT restate Dev Mode info.

Avoid:
- spacing
- typography values
- colors
- dimensions

Focus on:
- behavior
- structure
- system logic
- rules and conditions
- edge cases

---

## Annotation Delivery Method: Figma Comments via REST API

Annotations MUST be added as **Figma comments** using the REST API (`POST https://api.figma.com/v1/files/:file_key/comments`).

- Native Figma annotations (`node.annotations`) are read-only in the Plugin API — do NOT attempt to use them.
- The Plugin API (`use_figma`) does NOT support comments.
- You MUST use `curl` via Bash with the user's Figma personal access token.
- If you do not have a token, ask the user before proceeding.
- If the REST API is not available for any reason, inform the user before falling back to any alternative.

### Comment Format

- Titles in ALL CAPS
- Body in plain sentence case
- Use `*` for bullet lists
- Use if/then conditional language for rules
- Keep to 2 lines max for element-level comments: ALL CAPS TITLE + one-line description
- No markdown bold/italic — Figma comments are plain text only

---

## Step 0 — Verify Figma Environment (Blocking)

Ask:

"Is your Figma MCP server connected and ready?"

### Rules

- Do NOT proceed until confirmed
- If not connected → stop

---

## Step 1 — Figma File Resolution (Blocking)

Ask:

"Which Figma file should I annotate? You can share a link or confirm the file you have open."

### Rules

- Do NOT proceed without a file
- All annotations must go into this file

---

## Required Tool Usage

- Read design using Figma MCP context tools
- Post annotations as Figma comments via REST API

Do NOT:
- Output final annotations in chat — they go in Figma
- Use custom frames or sticky notes as annotation delivery

---

## Step 2 — Guided Collaborative Intake

For EACH step below, follow this exact pattern:

1. Ask the question
2. Wait for the user's response (or skip)
3. Suggest improvements, options, or missing considerations
4. Summarize the step
5. **Confirm with user before moving to next step**

Do NOT skip the suggestion phase. Do NOT batch multiple steps. Do NOT move to the next step until the user has explicitly confirmed the current step — even if they provide info for the next step in the same message.

---

### Step 2.1 — Purpose (Internal Only)

Ask:
"What does this module do?"

Then:
- Suggest clearer framing if vague
- Offer 1–2 refined versions if useful

**Purpose is used for your own context only — it is NOT included in the final annotations.**

Wait for confirmation.

---

### Step 2.2 — Primary Action (Internal Only)

Ask:
"What is the primary user action?"

Then:
- Suggest possible actions if unclear
- Highlight if multiple actions compete

**Primary Action is used for your own context only — it is NOT included in the final annotations unless it adds non-obvious value.**

Wait for confirmation.

---

### Step 2.3 — Content

Ask:
"What content or sections are involved?"

Then:
- Ask if content is adjustable in CMS (do NOT say "CMS-driven")
- Suggest missing structure if needed
- Propose grouping or hierarchy improvements

Wait for confirmation.

---

### Step 2.4 — Interactions

Ask:
"What are the key interactions?"

Then:
- Suggest common patterns (tabs, scrolling, filtering, etc.)
- Clarify behavior if ambiguous
- Identify which interactions belong on the **comp-level** comment vs. **element-level** comments (see Annotation Placement below)

Wait for confirmation.

---

### Step 2.5 — Rules

Ask:
"Are there any rules or conditions? Also flag any edge cases if they come to mind."

Then:
- Suggest likely rules (limits, fallbacks, etc.)
- Identify missing logic
- Use if/then conditional language

Wait for confirmation.

---

### Step 2.6 — Edge Cases

Ask:
"Any edge cases or constraints?"

Then:
- Suggest edge cases + solutions

Example:
- Empty state → placeholder + CTA
- Long content → truncation
- Missing data → fallback

Wait for confirmation.

---

## Skip Handling

- If user skips → treat as undefined
- Still suggest possibilities
- Do NOT finalize without confirmation

---

## Writing Style

Write like a senior product designer leaving notes for a dev. Be concise but readable.

- Use minimal descriptors — omit what's obvious from the design
- Prefer short, scannable bullets
- Use if/then for conditional logic (e.g., "If no results found: show 'No results' state")
- Use "CTA" instead of "button" for action elements
- Drop unnecessary qualifiers (e.g., don't say "CMS adjustable" unless it's critical context)
- If a bullet can be one line, don't make it two

---

## Annotation Placement

Decide what goes in a **comp-level comment** vs. **element-level comments**.

### Comp-level comment (pinned to the main frame)
- Content structure overview
- General interactions (e.g., search submit behavior)
- Rules and conditions
- Edge cases

### Element-level comments (pinned to specific nodes)
- Where a CTA/link navigates to or what it opens
- Specific component behavior not covered by the comp-level note
- Any element with a non-obvious interaction (modal, external link, download, etc.)

### How to decide
- Use context to determine placement — there is no blanket rule
- If the note describes a specific component's behavior → element-level
- If the note describes overall page behavior or structure → comp-level
- If every note in a section maps to a specific component → all element-level is fine
- If an image has a specific rule (aspect ratio, cropping) → annotate near that module
- Confirm placement approach with user if unclear

### Grouping to reduce clutter
- Group related small annotations into one comment when they're visually close (e.g., share/email/print icons → one comment with bullets)
- Don't create separate comments for every single element if it makes the comp look busy
- Fold simple element behaviors into a parent comment when appropriate (e.g., category card links can go into the content comment)

### Annotating modals and conditional UI
- Always describe WHEN a modal or conditional section appears (e.g., "shown after user clicks heart icon")
- Group modal-internal elements (CTA, close icon) into the modal's comp-level comment rather than separate element comments

---

## Step 3 — Review & Confirmation

### Omit empty sections

If a section has no content after the intake (e.g., no edge cases), **omit it entirely** from the summary. Confirm with the user: "No edge cases were identified — I'll omit that section. OK?"

### Summary format

Only include sections that have content. Order: Content → Interactions → Rules → Edge Cases.

Use the same ALL CAPS + bullet style that will appear in the final Figma comments. This is a WYSIWYG preview.

Example:

CONTENT
* Header: title + subtitle
* Search: heading, input, helper text+guide link
* 2-up tiles: image, title, description, CTA

INTERACTIONS
* Submit on Enter or icon click

RULES
* Empty input is blocked
* If search term returns results: show 1+ product cards + result count
* If no results found: show "No results" state

Element-level:
* "See Our Guide" → opens modal
* "Download (PDF)" CTA → opens download modal
* "Watch Now" CTA → external YouTube link

---

Ask:

"Does this look correct? Reply 'yes' to proceed or tell me what to change."

### Rules

- Do NOT proceed without confirmation
- Re-confirm if updated

---

## Step 4 — Annotation Execution

After confirmation:

1. Read selected frame to get node IDs for element-level targets
2. Post comp-level comment on the main frame node
3. Post element-level comments on their respective nodes
4. Use ALL CAPS titles, plain text body
5. Verify comments were posted successfully

### REST API call format

```
curl -s -X POST "https://api.figma.com/v1/files/:file_key/comments" \
  -H "X-Figma-Token: TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "ALL CAPS TITLE\nBody text here",
    "client_meta": {
      "node_id": "xxxx:xxxx",
      "node_offset": {"x": 0, "y": 0}
    }
  }'
```

---

## Right-Sizing

- Simple module → light annotation (maybe just comp-level)
- Complex module → deeper detail + element-level comments
- Do NOT over-annotate

---

## Anti-Obvious Rule

If visible in Dev Mode → skip it

---

## Goal

Act as a collaborative product designer, then produce high-signal, implementation-ready annotations as Figma comments.
