# DEVORA — Technical Foundation

**Status:** Proposed architecture, not yet implemented.

This document sets engineering principles and a starting stack. It should be refined as requirements, costs, and deployment constraints become clearer.

## 1. Proposed stack

- **Application:** Next.js (App Router) + React + TypeScript.
- **Styling:** Tailwind CSS with a documented design-token layer.
- **Database:** PostgreSQL through Supabase.
- **Authentication:** Supabase Auth.
- **File storage:** Supabase Storage with private-by-default policies where appropriate.
- **Realtime:** Supabase Realtime only for features that need it.
- **Deployment:** Vercel or another compatible host, selected after evaluating limits and cost.
- **Source control:** GitHub.

Do not add extra services or dependencies without a concrete requirement.

## 2. High-level architecture

The browser renders the Next.js application. Trusted server-side code handles operations that require secrets, authorization checks, validation, or orchestration. Supabase provides PostgreSQL, authentication, and storage.

Key rules:
- Never expose service-role keys to the browser.
- Treat client-side checks as UX only; enforce authorization on the server and in RLS.
- Use the authenticated user's identity from a trusted session, not a user ID supplied by the client.
- Keep privileged operations in server-only modules.
- Validate all input at the boundary.
- Use database constraints for invariants that must always hold.

## 3. Suggested application organization

A possible starting structure:

```text
src/
  app/
    (marketing)/
    (auth)/
    (app)/
    api/
  components/
    ui/
    layout/
    features/
  features/
    auth/
    profiles/
    feed/
    groups/
    projects/
    messaging/
    notifications/
  lib/
    supabase/
    validation/
    permissions/
    utils/
  styles/
  types/

supabase/
  migrations/
  seed/

docs/
  PRODUCT/
  ENGINEERING/
```

This is a starting point, not a requirement to create empty folders prematurely. Organize around clear feature boundaries and avoid oversized generic folders.

## 4. Database domains

Potential relational domains:
- Identity: auth users, profiles, profile interests, skills.
- Relationships: follows or connections (pending product decision), blocks.
- Community: posts, post media, comments, reactions, bookmarks, reports.
- Groups: groups, memberships, invitations or join requests, moderation actions.
- Projects: projects, project technologies, project memberships, collaboration requests.
- Communication: conversations, participants, messages.
- Notifications: notifications and user preferences.

Use UUID primary keys unless a well-justified alternative is selected. Include created/updated timestamps where useful. Add indexes for actual query patterns, not speculatively.

## 5. Authorization and RLS

RLS is mandatory for user-specific and private data.

Examples of rules to design and test:
- A user can edit their own profile, not another user's profile.
- Private group content is readable only by authorized members and moderators.
- Only authorized group roles can change group settings or moderate members.
- Project owners and explicitly authorized collaborators can manage project membership.
- Collaboration requests are visible only to the requester and authorized project managers.
- Conversation messages are readable only by conversation participants.
- Users can create and manage their own reports, while report review is restricted to authorized moderators.
- Block rules must be considered in messaging and discovery queries.

Do not assume that hiding a button protects a resource. Test direct API and database access.

## 6. Data and migration practices

- Use version-controlled SQL migrations.
- Never rely on manual dashboard edits as the only record of schema changes.
- Review destructive migrations carefully.
- Use separate development and production environments.
- Keep seed data synthetic; never commit real user data.
- Document rollback or recovery expectations for risky changes.

## 7. API and server actions

Choose server actions, route handlers, or direct Supabase access based on the security and caching needs of each operation.

For every write:
1. Authenticate the caller.
2. Validate and normalize input.
3. Authorize the operation.
4. Apply rate limits where abuse is possible.
5. Perform the write.
6. Return a minimal, typed result.
7. Log operational failures without leaking private data.

Avoid creating an API layer that merely duplicates Supabase without adding validation, authorization, or domain logic.

## 8. Storage safety

- Define allowed MIME types and maximum file sizes.
- Do not trust file extensions alone.
- Use randomized storage object names.
- Define public vs private buckets deliberately.
- Apply ownership and access policies.
- Consider image processing and metadata stripping.
- Prevent executable or unexpected content from being served as trusted media.

## 9. Testing strategy

- Unit tests for validation and domain logic.
- Integration tests for database policies and server operations.
- End-to-end tests for sign-up, posting, joining a group, collaboration requests, and messaging.
- Explicit negative tests for unauthorized access.
- Responsive and accessibility checks for core pages.

Security tests should include attempts to access another user's private records and another group's private content.

## 10. Observability and operations

Before public launch:
- Capture application errors.
- Monitor critical user journeys.
- Track basic performance.
- Define backup and restore procedures.
- Establish incident and moderation response ownership.
- Avoid logging passwords, tokens, private message bodies, or unnecessary personal data.

## 11. Environments and secrets

- Keep local, preview, and production configuration separate.
- Store secrets in the hosting provider's secret manager.
- Commit only example environment variable names, never real values.
- Rotate credentials if they are exposed.
- Document required variables in an .env.example without values.

## 12. Engineering quality bar

A feature is ready only when it has:
- Typed interfaces and clear ownership.
- Validation and authorization.
- RLS coverage where database access is involved.
- Loading, empty, error, and permission states.
- Responsive and accessible UI.
- Tests for important success and failure paths.
- Documentation for non-obvious decisions.

---

**Engineering principle:** security and product behavior are part of the architecture, not cleanup work for later.