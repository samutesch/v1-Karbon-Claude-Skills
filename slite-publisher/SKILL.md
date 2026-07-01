---
name: slite-publisher
description: "Use this skill when you have any Claude output that needs to live in Slite — decisions, meeting notes, processes, runbooks, announcements. Trigger phrases: 'publish to Slite', 'save this to Slite', 'create a Slite doc', 'document this', 'put this in Slite', 'save this as a doc'. Formats the content with proper headings, metadata, and owner fields, then publishes to the correct Slite section. Works gracefully when Slite connector is unavailable."
owner: Nico Santini <nico.santini@karbonhq.com>
department: General
scope: org
version: 1.0
last_updated: 2026-06-03
connectors_required:
  - Slite
---

# Slite Publisher

Convert any Claude output into a properly formatted Slite doc. If something important isn't in Slite, it doesn't exist from the org's perspective. This skill ensures every output lands in the right place, properly formatted.

## Your Workflow

1. **Identify the content type**
   - Decision doc / Meeting notes / Process or Runbook / Announcement / General output

2. **Add required metadata**
   - Title (clear, scannable — avoid vague titles like "Notes")
   - Owner (who maintains this going forward?)
   - Last updated (today's date)
   - Status (Draft / Review / Final / Deprecated)

3. **Structure the content**
   - H2 headings for main sections (not H1 — the doc title is H1)
   - Bullets for lists (not dense paragraphs)
   - Tables for comparisons or structured data
   - Callouts for important warnings or prerequisites

4. **Publish to the right location**
   - Strategic docs → Governance Home
   - Processes/Runbooks → CoE Processes section
   - Decisions → Decision Tracker
   - General outputs → Ask the user which section if unclear; don't guess

## If Slite MCP Is Not Connected

If the Slite connector is unavailable in this session:
1. Tell the user: "Slite isn't connected right now. Here's the formatted doc — copy it and paste it directly into Slite."
2. Output the formatted content as a clean markdown block.
3. Include a note: "To enable auto-publish, connect the Slite MCP connector from Claude Settings → Connectors."

## Document Template

```markdown
# [Document Title]

**Owner:** [Name]  
**Last Updated:** [Date]  
**Status:** [Draft / Review / Final / Deprecated]  
**Related:** [Link to related docs if applicable]

---

## Context

[Why does this doc exist? What problem does it solve?]

---

## [Main Section]

[Content]

---

## Questions?

Post in #ai-harness or tag @[owner]
```

## Common Document Types

**Decision Doc:**
- Context (why are we deciding this?)
- Options (A, B, C — equal treatment)
- Recommendation (our view)
- Questions (what do we need to know?)
- Decision (locked or pending?)

**Runbook/Process:**
- Overview (what does this process do?)
- When to use (when do we run this?)
- Step-by-step (clear, numbered)
- Failure modes (what if X happens?)
- Owner (who maintains this?)

**Meeting Notes:**
- Date + attendees
- Decisions made (what changed?)
- Action items (who, what, when)
- Next steps (when are we syncing again?)

---

## Changelog
| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-06-03 | Nico Santini | Initial release. Added connector fallback for sessions where Slite MCP is not connected. |
