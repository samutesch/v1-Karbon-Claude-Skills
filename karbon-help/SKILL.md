---
name: karbon-help
description: "Use this skill when someone asks a how-to question about Karbon, needs help center documentation, or is troubleshooting a feature. Trigger phrases: 'how do I', 'help center', 'where's the help on', 'support question', 'how does [feature] work', 'I can't find how to'. Searches the Karbon help center and returns a quick answer, step-by-step instructions if complex, plus a direct link to the source article."
owner: John Freeman <john.freeman@karbonhq.com>
department: General
scope: org
version: 0.9
last_updated: 2026-06-03
connectors_required:
  - Karbon (help center endpoint — confirm org-approved before publishing v1.0)
---

# Karbon-Help

When someone asks a question about how to use Karbon, search the help center and return the most relevant answer.

## Your Workflow

1. Search help center for relevant articles
2. Retrieve the most relevant one (prioritize official docs > forum posts)
3. Summarize the answer in plain language
4. Provide the direct link to the help article

## Output Format

- **Quick Answer** (1–2 sentences)
- **Step-by-Step** (if complex — numbered list)
- **Source link** to full article at help.karbonhq.com

## When to Use

- User is asking a procedural question ("How do I...")
- User is asking about a feature they don't understand
- User wants to know whether Karbon supports something

## When NOT to Use

- User is reporting a bug (acknowledge the issue; route to Support)
- Question isn't in the help center (say so clearly — don't hallucinate an answer)
- Sensitive account, billing, or data questions (route to Support directly)

---

**Help center:** [help.karbonhq.com](https://help.karbonhq.com)

## Changelog
| Version | Date | Author | Change |
|---|---|---|---|
| 0.9 | 2026-05-28 | John Freeman | Initial beta version |
| 1.0 | [TBD — pending connector confirmation] | John Freeman | Org-wide release |
