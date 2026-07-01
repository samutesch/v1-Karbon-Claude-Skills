# v1 Karbon Claude Skills

Org-wide Claude skills for Karbon's AI harness. Pre-publication review package — June 2026.

## Skills

| Skill | Folder | Owner | Deploy | Status |
|---|---|---|---|---|
| Karbon Skill Builder | `karbon-skill-builder/` | Sam Utesch | Force-install | ✅ Ready |
| Karbon Brand Guidance | `karbon-brand-guidance/` | Ian Clazie | Self-serve | ✅ Ready |
| Karbon Copywriting Guidelines | `karbon-copywriting-guidelines/` | TBD (resolve: Ian vs. Zach) | Self-serve | ⚠️ Owner unresolved |
| Karbon-Help | `karbon-help/` | John Freeman | Self-serve | ⚠️ Connector unconfirmed |
| Slite Publisher | `slite-publisher/` | Nico Santini | Force-install | ✅ Ready |

## Open Items Before Publication

1. **Karbon Copywriting Guidelines** — confirm canonical owner (Ian Clazie or Zach Cochran) and update `owner` field in SKILL.md
2. **Karbon-Help** — confirm Karbon help center connector is org-approved for all 374 users; John Freeman to sign off; bump to v1.0

## Structure

Each skill follows the Karbon skill standard:
```
skill-name/
├── SKILL.md          ← metadata + instructions (required)
├── assets/           ← bundled files (Brand Guidance only)
│   ├── logos/
│   └── backgrounds/
└── references/       ← supporting docs (if applicable)
```

## Contacts

- **Project lead:** Sam Utesch
- **Engineering:** Nico Santini
- **Ops:** Molly Ronovsky
- **Questions:** #ai-harness or #claude-skill-creation
