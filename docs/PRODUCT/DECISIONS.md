# DEVORA — Product Decision Log

This document records decisions, assumptions, and questions that affect product or architecture. Update it when a decision is made; do not silently treat a proposal as final.

## Confirmed direction

| Topic | Current decision |
|---|---|
| Product concept | Hybrid community and collaboration platform |
| Audience | Open to anyone interested in technology; no professional experience requirement |
| Account model | Individual account is the starting identity |
| Groups | Users can create groups and join multiple groups using their individual account |
| Main value | Help people discover one another, learn, communicate, share, and collaborate |
| Product philosophy | “Don't just learn to code. Build with people who code.” |
| Working brand | DEVORA |
| Tagline | Connect. Learn. Build. |
| Visual direction | Carefully crafted, minimal, professional; dark theme as initial default |
| Proposed stack | Next.js, React, TypeScript, Tailwind CSS, Supabase, PostgreSQL |

## Open product decisions

| ID | Question | Why it matters | Status |
|---|---|---|---|
| D-01 | Follow model or mutual connections? | Changes profile actions, feed, privacy, and notifications | Open |
| D-02 | Chronological feed, ranked feed, or both? | Changes user expectations and feed architecture | Open |
| D-03 | Which post types ship in the first release? | Controls composer complexity and moderation workload | Open |
| D-04 | Are private groups request-to-join only, invite-only, or configurable? | Changes membership flows and permissions | Open |
| D-05 | Can anyone message anyone, or are messages restricted by relationship/settings? | Major anti-spam and safety decision | Open |
| D-06 | Which project roles and collaboration states are needed? | Defines project membership and request lifecycle | Open |
| D-07 | What moderation capacity exists for the first launch? | Determines launch scope and operational safety | Open |
| D-08 | Which languages are supported at launch? | Affects copy, localization, and moderation | Open |

## Engineering decisions to record

For each major technical choice, document:
- Context and problem.
- Options considered.
- Decision.
- Trade-offs.
- Security and cost implications.
- Date and owner.

## Change policy

A decision is not final merely because it appears in a draft. Update this log when the product owner confirms it. If a decision changes, preserve the old entry with a short explanation rather than erasing the history.