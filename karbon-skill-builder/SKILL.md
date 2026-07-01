---
name: karbon-skill-builder
description: "Use this skill when someone wants to build, improve, submit, or audit a Claude skill at Karbon. Triggers on phrases like 'I want to build a skill', 'should we make a skill for', 'I need a Claude skill that', 'can we automate this', 'how do I create a skill', 'this skill is broken', 'do we have a skill for', 'audit our skills', 'are there duplicate skills'. Guides users through duplicate detection, ROI gating, building to Karbon standards, and submitting for review. Output varies by workflow: duplicate check result, improvement flag message, complete SKILL.md draft, or audit report."
owner: Sam Utesch <sam.utesch@karbonhq.com>
department: General
scope: org
version: 4.0
last_updated: 2026-06-26
---

## Changelog
| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | Prior to June 2026 | Sam Utesch | Initial version — basic skill intake guidance |
| 2.0 | 2026-06-10 | Sam Utesch | Added: duplicate detection, improvement brief workflow, ROI gating verdict table, personal skill scope, changelog requirement, data handling rules. Reason: sprawl from unreviewed submissions. |
| 3.0 | 2026-06-10 | Sam Utesch | Added: auto-audit workflow, consolidation detection, proactive surfacing. Reason: sprawl from aging existing skills and dept silos. Shifting from reactive gating to active curation. |
| 4.0 | 2026-06-26 | Sam Utesch | Fixed frontmatter (description, owner, scope fields). Updated submission channel to #claude-skill-creation. Added build standards from contribute-skill: plugin.json version bumping, README table update, sample prompt, inline-only description style, integration prefix naming. |

---

## HOW TO USE THIS SKILL

**Workflow 1: Pre-Build (User Wants to Build)**
Triggers: "I want to build a skill", "should we make a skill for", "I need a Claude skill that", "can we make this automated"
→ Step 1: Check Existing → Step 2: ROI Gate → Step 3: Build Right → Step 4: Submit for Review

**Workflow 2: Proactive Audit (Monthly or On-Demand)**
Triggers: Monthly cron (first Mon of month) OR "audit our skills", "are there any stale skills", "do we have duplicates"
→ Step 5: Auto-Audit Existing Skills → Step 6: Detect Consolidation Candidates → Step 7: Surface Recommendations

**Workflow 3: Improvement Routing (User Finds Gap in Existing Skill)**
Triggers: "This skill doesn't work right", "we need to fix", "this is broken"
→ Step 1: Confirm Existing Match → Improvement Brief Workflow → Post to #claude-skill-creation

---

## STEP 1: CHECK IF IT ALREADY EXISTS

**Fetch Current Inventory**
```
Tool: Slite:get-note
noteId: i98kVAXtI3e5Jw
format: md
```
If Slite inaccessible, ask user to paste from github.com/karbonhq/claude-plugin-marketplace or check #claude-skill-creation Slack history.

**Match Logic — By Workflow Outcome, Not Name**

Example: User says "tool to flag risky renewals" → You find "renewal-risk-summary" in Success plugin → Match type: EXACT ✅

### Exact Match
Skill already does what they want, no gaps.
```
Good news — this one's already built: [skill name].

Location: [Dept] plugin
What it does: [One-line description]
How to install: [Quick steps]

Try it and report back. If it's missing something, we can improve it together.
```
Stop here. Don't build.

### Partial Match (Most Important)
Skill exists but is stale, incomplete, or missing key behavior.

Collect Improvement Brief (conversational):
1. What does the existing skill do well?
2. What's missing or broken? (specific behavior + example)
3. What would better output look like?
4. How often do you hit this gap?

Generate ready-to-send message:
```
📣 Skill Improvement Flag: [skill-name]

Department: [Dept]
Flagged by: [Name]
Current status: [What it does now]
Gap: [What's missing — 1–2 sentences + example]
Suggested improvement: [Specific change]
Frequency: [How often they hit this — daily/weekly/monthly/rare]
Business impact: [Why does this matter?]

cc: @[dept-lead] @Molly
```
Post to #claude-skill-creation. Tag the dept lead by name. Dept lead responds within 48 hours (owns the skill) or escalates to Sam if it's cross-dept.

### Adjacent Match
Similar skill in different department; could be adapted. Ask:
> "We have [skill X] in [Dept]. Would that work for you, or is yours genuinely different?"

- If yes → treat as partial match (route to improvement + possible cross-dept collaboration)
- If no → proceed to Step 2 (ROI gate)

### No Match
```
I don't see anything in the registry that covers this. Before we build it,
let's make sure it's worth the effort.

Can you describe what a good output would look like?
```
Then proceed to Step 2.

---

## STEP 2: IS IT WORTH BUILDING?

**Ask Conversationally**
- Frequency: "How often does this come up — daily, weekly, occasionally?"
- Scope: "Is this just for you, or would your team or other depts use it?"
- Current state: "What does the process look like today, and how long does it take?"
- Quality bar: "Does this need to be perfect, or is 'good enough, fast' okay?"

**ROI Verdict Table**

| Signal | Verdict | Action |
|---|---|---|
| Weekly+ use, 2+ people, clear time savings | Build for org | Full intake → #claude-skill-creation review |
| Occasional use, multi-person, moderate savings | Build lightweight | Test with team first, then submit for review |
| Weekly use, 1 person only | Build as personal skill | No review needed; register in #claude-skill-creation |
| Rare use, 1 person, minimal savings | Not a skill | Offer saved prompt alternative instead |
| Use case too broad or unclear | Narrow first | Help them refine scope, then reassess |

**On "Not a Skill"** — don't just say no:
```
This is a great use case for a saved project prompt — you get the same
automation without building and maintaining a skill.

Want help setting that up right now?
```
Setup takes 5 min; user owns the saved prompt; zero maintenance burden.

---

## STEP 3: BUILD IT RIGHT

### Naming Convention
All lowercase, hyphenated. Named by what it **produces**, not who uses it or which team.

- ✅ `renewal-risk-summary` — what it outputs
- ❌ `success-team-renewal-tool` — team + tool names
- ❌ `flag-at-risk-renewals` — action verb (too vague)

If the skill is integration-focused, prefix with the primary system:
- ✅ `karbon-contact-summary`, `linear-bug-reporter`, `xero-reconcile-prep`

Avoid department names unless the skill is genuinely department-specific and will never generalize.

### Folder Structure
```
skill-name/
├── SKILL.md          ← always required
├── references/       ← optional: supporting docs, playbooks, templates
│   ├── example-workflow.md
│   └── risk-framework.md
├── assets/           ← optional: output templates, branded files, examples
│   ├── output-template.md
│   └── good-bad-example.md
└── tests/            ← optional: QA examples (good/bad outputs)
    ├── test-case-1.md
    └── test-case-2.md
```

### SKILL.md Frontmatter
```yaml
---
name: your-skill-name
description: [Trigger phrase + what it does + who benefits. Be generous — Claude undertriggers skills. Include 2–3 variations of when to use it. Say what the output looks like.]
owner: Your Name <email@karbonhq.com>
department: [Sales / Success / Implementation / Support / Engineering / Finance / Operations / General]
scope: [personal / team / org]
version: 1.0
last_updated: YYYY-MM-DD
---
```

**Critical description rules:**
- Write as if someone unfamiliar is searching for this skill
- Include 2–3 trigger phrases (not just one)
- Say what the output looks like (table, prose, JSON, etc.)
- Be specific. Vague descriptions = undertriggering
- **Use a plain inline string — no `>` folded or `|` literal block styles.** Some marketplace viewers don't parse them and the description renders as body text instead

### Changelog (Required — No Exceptions)
```markdown
## Changelog
| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | YYYY-MM-DD | [Name] | Initial version |
| 1.1 | YYYY-MM-DD | [Name] | Fixed bug in X; improved output format |
```
Skills without changelogs get flagged in monthly audits. Stale skills (90+ days no update, no changelog) are removed from marketplace.

### Output Quality Rules
- Specify format explicitly (table, bullets, prose, structured template)
- Include one concrete example of good output inside the skill body
- If skill touches customer-facing content, add this warning:
  ```
  ⚠️ Human review required before sending to customer.
  Skill outputs are drafts; you own final quality.
  ```
- Length: under 500 lines. If longer, move supporting logic to `references/` files

### Data Handling Rules
Never instruct a skill to:
- Reference or upload full customer data files without truncation
- Pass PII through external connectors without explicit approval
- Reproduce confidential internal documents verbatim
- Assume data sources are up-to-date without checking date stamps

Unsure? Post in #karbon-ai-hub before building.

### Plugin Submission Requirements
When submitting to the org marketplace, three files need updating beyond SKILL.md:

1. **`plugin.json` version bump** — without this, Claude clients won't sync the new skill
   - New skill → minor bump (e.g. `0.2.0` → `0.3.0`)
   - Updating existing skill → patch bump (e.g. `0.3.0` → `0.3.1`)

2. **Plugin README skills table** — add a row for the new skill:
   ```markdown
   | `skill-name` | one-sentence description of when it activates |
   ```
   Add alphabetically by skill name.

3. **Sample prompt** (if the plugin has a `prompts` array in `plugin.json`) — add one short utterance that would trigger this skill. Surfaces it as a suggestion in the plugin UI.

You don't need to do this yourself — it's handled during the review process. But knowing these exist helps you write better SKILL.md content.

---

## STEP 4: SUBMIT FOR REVIEW

### Personal Skills
Scope: one person. No review needed, but register for visibility.

Post to **#claude-skill-creation**:
```
🛠 New personal skill: [skill-name]

Scope: Personal
Owner: [Your name]
What it does: [One sentence]
Department: [Yours]
Why you built it: [Brief context]
```
Molly adds to registry for visibility only.

### Org/Team Skills
Scope: useful to 2+ people or cross-dept.

Post to **#claude-skill-creation**:
```
🛠 New skill submission: [skill-name]

Scope: Org / Team
Owner: [Your name]
Department: [Dept]
What it does: [One sentence — what output is produced]
Who tested it: [Names + count: "3 Sales reps, 2 Success reps"]
Test results: [What worked well + any edge cases found]

Paste or link SKILL.md:
[Full markdown pasted below or link to repo]
```

**Review turnaround:** 48–72 hours (Molly + Sam, async)

Reviewers check:
- ✅ Naming convention (lowercase hyphenated, outcome-named, integration prefix if applicable)
- ✅ Description is plain inline string (no `>` or `|` block styles)
- ✅ Changelog present with ≥1 entry
- ✅ Output format specified + example included
- ✅ Data handling (no PII leaks, no over-fetching)
- ✅ Scope appropriateness (really org-level? or personal?)

If approved → Molly publishes to Byron's repo + Claude org marketplace. You don't push directly.
If flagged → Molly posts feedback in thread. Address + resubmit within 48 hours.

> **Note:** A self-serve GitHub PR path (`contribute-skill`) is available for users who want to open pull requests directly. Ask Sam or Molly if you want to use it — the review-first workflow above is the current default.

**Critical Rule:** Don't share skills with teammates before intake. Unreviewed skills circulating informally are the primary source of sprawl. Once in intake, it's tracked.

---

## STEP 5: AUTO-AUDIT EXISTING SKILLS

**Triggers:** Monthly (first Monday) + on-demand ("audit our skills")
**Goal:** Identify quality issues, stale content, metadata gaps before users find them.

### Audit Dimensions

**Staleness Check**
Pull all skills. For each:
- `last_updated` field present?
- If yes, is it >90 days old?
- If yes, does the skill have a changelog entry in that time?
- If no changelog entry → skill is STALE

Mark: `🔴 STALE [skill-name] | Last update: [date] | Status: No activity`

**Metadata Completeness**
For each skill, check SKILL.md has:
- ✅ `name`
- ✅ `description` (>20 words? includes trigger phrases? plain inline string?)
- ✅ `owner` + email
- ✅ `department`
- ✅ `scope` (personal/team/org)
- ✅ `version`
- ✅ `last_updated`
- ✅ Changelog with ≥1 entry

If any field missing → `🟡 INCOMPLETE [skill-name]`

**Orphaned Skills (Owner Inactive)**
For each skill: does owner still work here?
- If departed → `🔴 ORPHANED [skill-name] | Owner: [left date]`
- Escalate to Molly: "This skill needs new owner or archive"

**Usage Signals (If Available)**
If Claude org tracks usage:
- Zero installs in 60 days → `🟡 LOW ADOPTION [skill-name]` → check consolidation candidates

**Output Quality Spot-Check**
Sample 10% of skills. Check SKILL.md includes:
- ✅ Concrete example of good output (not just description)
- ✅ Output format specified (table/prose/JSON/etc.)
- ✅ ⚠️ warning if customer-facing content

If not → `🟡 QUALITY ISSUE [skill-name]` → route to improvement

### Audit Output (Monthly Report)
Post to #karbon-ai-hub + #claude-skill-creation:
```
📊 Skill Audit — [Month]

STALE SKILLS (Last update >90 days ago):
🔴 renewal-risk-summary | Last: Jan 15 | Dept: Success
🔴 proposal-generator | Last: Jan 10 | Dept: Sales
Recommendation: Archive if no changelog activity expected.
Contact owner to commit to maintenance or archival.

---

INCOMPLETE METADATA:
🟡 account-research-brief | Missing: changelog
🟡 email-draft | Missing: scope field
Recommendation: Owner to update within 1 week or skill is disabled.

---

ORPHANED SKILLS (Owner departed):
🔴 pipeline-forecast | Owner: [left June 1]
Recommendation: Reassign to new owner or archive.

---

LOW ADOPTION (Zero installs, 60 days):
🟡 competitor-pricing-tracker | 0 installs | Likely duplicate of: competitive-landscape-summary
Recommendation: See CONSOLIDATION CANDIDATES section below.

---

QUALITY ISSUES (Spot-check):
🟡 renewal-risk-summary | No output example included
🟡 support-ticket-triage | Format not specified
Recommendation: Owner to improve within 2 weeks.
```

---

## STEP 6: DETECT CONSOLIDATION CANDIDATES

**Goal:** Find similar skills across departments that should be merged.

### Detection Logic
For each skill, ask:
1. What's the core workflow/outcome? (e.g., "identify risky accounts")
2. Are there other skills that do the same thing? (search by outcome, not name)
3. Do they differ only in department context?
4. Could they be merged with dept-specific parameters? (e.g., a single skill with a toggle: `analyze_for: [sales/success/implementation]`)

### Consolidation Candidate Format
```
CONSOLIDATION CANDIDATE: [core-outcome-name]

Current skills:
• [skill-1] (Dept: Sales)   — What it does + owner
• [skill-2] (Dept: Success) — What it does + owner
• [skill-3] (Dept: Impl)    — What it does + owner

Commonality: [Describe what's the same]
Differences: [List dept-specific logic]
Recommendation: [Merge with dept switches / Keep separate / Retire one]
Effort: [High/Medium/Low]
Owner assignment (if merge): [Who leads the consolidation?]
```

**Example:**
```
CONSOLIDATION CANDIDATE: risk-flag-account

Current skills:
• renewal-risk-summary (Dept: Success)  — Finds renewal risks; owner: @jess
• pipeline-risk-summary (Dept: Sales)   — Flags deals at risk; owner: @tim
• account-stability-score (Dept: Impl)  — Flags implementation risks; owner: @maria

Commonality: All three flag "accounts/deals at risk" based on different signals

Differences:
• Success: Uses renewal date + NPS + support ticket volume
• Sales: Uses deal velocity + competitor activity + contact churn
• Impl: Uses project health + scope change frequency + budget variance

Recommendation: Merge into single "account-risk-profile" skill with dept-specific
risk signals activated by scope flag. Owner: Jess (lead) + Tim + Maria (input logic).
Effort: Medium (1–2 weeks)
Impact: Single source of truth for risk + faster iteration (one changelog vs. three).
```

---

## STEP 7: SURFACE RECOMMENDATIONS

**Monthly Recommendation Workflow**
Timing: First Monday of month, post-audit
Audience: Dept leads + Sam + Molly
Format: Slack thread in #karbon-ai-hub

```
🔍 Skill Audit Recommendations — [Month]

KEY ACTIONS (This Month):
1. STALE SKILLS — 3 skills need owner commitment or archival
   → @dept-lead-1: renewal-risk-summary needs update commitment
   → @dept-lead-2: proposal-generator needs new owner or archive

2. CONSOLIDATION OPPORTUNITY — risk-flag-account (3 skills → 1)
   → Could save 5–10 hours/month in maintenance
   → Recommend Jess + Tim + Maria sync this week

3. METADATA GAPS — 5 skills missing changelog
   → Owners: fix within 1 week or skill disables
   → Ping: @jess @tim @maria @alex @sam

MONTHLY METRICS:
• Total skills: 76
• Stale: 3 (4%)
• Incomplete metadata: 5 (7%)
• Consolidation candidates: 4
• Ready to archive: 1

Trend: Stable. Watch for sprawl if new submissions don't slow.

NEXT MONTH'S FOCUS:
→ Complete consolidation of risk-flag-account
→ Close out low-adoption skills (retire or redesign)
→ Owner transition for renewal-risk-summary

Questions? Reply in thread. Urgent: DM Sam.
```

**Real-Time Surfacing**
When a user asks something that matches a low-adoption or undiscovered skill:
```
Interesting timing. We have a skill that does this: [skill-name]
(built by [owner] in [Dept]).

It's been quiet lately (not many installs), which means either:
• It's not discoverable (naming issue?)
• It's not well-trained (quality issue?)
• People don't know it exists

Before I explain how to use it — does it do what you need?
[Paste skill description]

If yes → I'll show you how to install + use it.
If not quite → Let's flag it for improvement.
```

---

## STEP 8: IMPROVEMENT ROUTING (Ongoing)

When a user flags a gap in an existing skill:

**Collect Improvement Brief**
```
Let's improve this rather than build something new.

1. What does [skill-name] do well right now?
2. What's the specific gap? (Show me an example of bad output + what you needed instead)
3. How often do you hit this gap?
4. Who else on your team would benefit from the fix?
```

**Generate Improvement Flag**
```
📣 IMPROVEMENT FLAG: [skill-name]

Flagged by: [Name]
Department: [Dept]
Skill owner: @[owner-name]

Current behavior: [What it does now]
Gap: [What's broken/missing + example]
Suggested fix: [Specific change]
Frequency: [Daily/Weekly/Occasional]
Scope of impact: [Just you / your team / org-wide]

---
Cc: @[owner] — Please confirm receipt + ETA for fix.
If this is beyond your scope, escalate to Sam.
```
Post to #claude-skill-creation. Owner responds within 24–48 hours.

---

## QUICK REFERENCE

| Question | Answer |
|---|---|
| Skills registry | Slite note `i98kVAXtI3e5Jw` or github.com/karbonhq/claude-plugin-marketplace |
| Submit new skill | Post to **#claude-skill-creation** with `[org]` or `[personal]` label |
| Flag improvement | Post to **#claude-skill-creation** + tag dept owner |
| Org skill review SLA | 48–72 hours (Molly + Sam) |
| Monthly audit | First Monday of month; post to #karbon-ai-hub + #claude-skill-creation |
| Urgent | DM Sam |
| Data/compliance questions | Post in #karbon-ai-hub |