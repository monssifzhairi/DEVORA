# DEVORA — MVP Scope and Roadmap

**Status:** Proposed. Scope must be checked against available development time and operating costs.

## 1. MVP objective

Ship a dependable first version that lets an individual:
1. Create and manage an account.
2. Discover people, groups, and projects.
3. Publish and discuss community content.
4. Create and join groups.
5. Publish a project and request to collaborate.
6. Communicate safely with other users.

The MVP should prove that DEVORA helps people move from discovery to meaningful interaction.

## 2. Priority definitions

- **P0 — Required for the first usable release.**
- **P1 — Valuable, but can follow the first release if needed.**
- **Later — Explicitly outside the initial MVP.**

## 3. Proposed scope

| Area | Priority | MVP capability |
|---|---|---|
| Authentication | P0 | Sign up, sign in, sign out, verification, recovery |
| Individual profile | P0 | Username, display name, bio, avatar, interests |
| Feed | P0 | Paginated feed and post detail |
| Posts | P0 | Text posts and questions |
| Comments | P0 | Comments and replies with moderation |
| Reactions | P0 | One clear reaction model |
| Explore | P0 | Search people, groups, and projects |
| Groups | P0 | Create, public join, private join request, roles |
| Projects | P0 | Publish, discover, edit, collaboration status |
| Collaboration | P0 | Request, accept, decline, withdraw |
| Reporting | P0 | Report content and users; moderator review path |
| Messaging | P1 | One-to-one text conversations |
| Notifications | P1 | Core in-app activity notifications |
| Bookmarks | P1 | Save posts and projects |
| Media posts | P1 | Images after upload/security rules are ready |
| Polls and video | Later | Revisit after core feed usage is validated |
| Group chat | Later | Revisit after one-to-one messaging |
| GitHub integration | Later | Add only with clear user value and permission design |
| Project workspaces | Later | Separate product capability |
| Real-time co-editing | Later | Not an MVP dependency |
| Voice/video rooms | Later | Not an MVP dependency |
| Hackathons and rankings | Later | Requires community scale and moderation capacity |

The P0/P1 split is a proposal. If the first release must be smaller, reduce scope rather than shipping insecure or incomplete features.

## 4. Delivery phases

### Phase 0 — Product and design foundation
- Confirm product decisions.
- Validate information architecture.
- Define user flows and acceptance criteria.
- Establish visual design system.
- Create responsive wireframes for the core journeys.
- Define data classification and permission matrix.

### Phase 1 — Engineering foundation
- Initialize Next.js application.
- Configure TypeScript, linting, formatting, and tests.
- Configure Supabase environments.
- Establish database migrations and RLS conventions.
- Add error handling, logging, and deployment preview.
- Create reusable accessible UI primitives.

### Phase 2 — Identity and community
- Authentication and onboarding.
- Profiles.
- Feed, posts, comments, reactions.
- Explore people and topics.
- Reporting and moderation basics.

### Phase 3 — Groups and projects
- Group creation, membership, roles, and moderation.
- Project publishing and discovery.
- Collaboration request lifecycle.

### Phase 4 — Communication and launch readiness
- One-to-one messaging if the permission and abuse controls are ready.
- Notifications.
- Accessibility and responsive QA.
- Security review and abuse testing.
- Performance checks and backup/recovery plan.
- Closed beta with a small group of real users.

## 5. Release gates

Do not launch publicly until:
- Authentication and account recovery work.
- Authorization is tested for every private resource.
- RLS policies are reviewed and tested.
- Reporting and moderation have an operational owner.
- Blocking and abuse controls are functional.
- User-facing terms, privacy information, and community guidelines exist.
- Critical flows work on mobile and desktop.
- Error monitoring and backup procedures are in place.

## 6. Success criteria

Evaluate:
- New-user activation.
- Weekly returning users.
- Questions receiving useful replies.
- Groups with recurring participation.
- Projects receiving collaboration requests.
- Accepted collaboration requests.
- Reports handled within an operational target.
- Reliability of sign-in, posting, and messaging.

Do not optimize for raw post volume or follower counts at the expense of community quality.

## 7. Scope control

Every new feature proposal should answer:
1. Which user problem does it solve?
2. Which existing journey does it improve?
3. Is it necessary for MVP?
4. What are its moderation, privacy, security, and operating costs?
5. How will success be measured?

---

**MVP principle:** finish a small, trustworthy product before expanding into a large feature list.