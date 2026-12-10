# DEVORA — Information Architecture

**Status:** Proposed structure for product and UX planning.

This document describes the conceptual page structure. It is not a commitment to ship every route in the first MVP.

## 1. Global application shell

### Desktop
- Primary navigation: Home, Explore, Groups, Projects.
- Utility navigation: Messages, Notifications.
- Account menu: Profile, Settings, Sign out.
- Main content column with optional contextual side panels.
- Search should be accessible without taking over the entire interface.

### Mobile
- Compact header with brand and key actions.
- Bottom or compact navigation for the highest-frequency destinations.
- Secondary destinations reachable without hiding core actions.
- Content-first layouts; avoid shrinking desktop sidebars into unusable columns.

## 2. Public website

| Route | Purpose |
|---|---|
| / | Public landing page and product introduction |
| /about | Mission, principles, and community explanation |
| /guidelines | Community expectations and safety |
| /privacy | Privacy information |
| /terms | Terms of service |
| /auth/sign-in | Sign in |
| /auth/sign-up | Create an individual account |
| /auth/callback | Authentication callback |

Public pages should explain the product clearly and lead into account creation without pretending the platform already has a large community.

## 3. Authenticated application

| Route | Purpose |
|---|---|
| /home | Community feed and publishing entry point |
| /explore | Search and discovery hub |
| /people/[username] | Public profile |
| /groups | Group discovery and user's groups |
| /groups/new | Create a group |
| /groups/[slug] | Group overview and discussion feed |
| /groups/[slug]/members | Group membership directory, subject to visibility |
| /groups/[slug]/settings | Group settings for authorized roles |
| /projects | Project discovery |
| /projects/new | Create a project |
| /projects/[slug] | Project details and collaboration information |
| /projects/[slug]/edit | Edit a project for authorized users |
| /messages | Conversation inbox |
| /messages/[conversationId] | Individual conversation |
| /notifications | Notification center |
| /bookmarks | Saved posts and projects |
| /settings/profile | Edit profile |
| /settings/account | Account and security settings |
| /settings/privacy | Privacy and interaction controls |
| /settings/notifications | Notification preferences |

Routes are illustrative. Route names and public/private boundaries should be finalized alongside the implementation.

## 4. Explore information model

Explore should provide one coherent entry point with clear content types:
- People.
- Groups.
- Projects.
- Topics or discussions.

Search results must show the type and context of each result. Filters should be relevant to the selected type rather than mixing unrelated controls.

## 5. Profile information hierarchy

1. Identity: name, username, avatar, concise bio.
2. Interests and skills.
3. Projects and contributions.
4. Community activity.
5. Interaction actions, governed by privacy and relationship rules.

Do not expose private contact details or private activity on public profiles.

## 6. Group information hierarchy

1. Group identity and purpose.
2. Join state and primary action.
3. Rules and visibility.
4. Recent discussions.
5. Members and roles.
6. About and settings (settings only for authorized members).

Private group content and member data must never leak through search previews, metadata, or cached responses.

## 7. Project information hierarchy

1. Project title, summary, status, and owner.
2. Problem or goal.
3. Technologies and category.
4. Collaboration status and requested roles.
5. Contributors.
6. Repository/demo links, when provided.
7. Updates and discussion.

## 8. System states

Every major route needs:
- Loading state.
- Empty state with a useful next action.
- Error state with recovery guidance.
- Permission-denied state.
- Not-found state.
- Offline or reconnecting behavior where relevant.

## 9. Navigation principles

- Keep the primary destinations stable.
- Make the current location obvious.
- Do not put every feature in the main navigation.
- Preserve context when moving from a feed item to its detail page and back.
- Use descriptive labels; avoid icon-only navigation without accessible names.
- On mobile, prioritize the actions users need most often.

---

**Next:** validate these structures with simple wireframes before implementing route components.