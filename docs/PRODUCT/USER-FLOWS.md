# DEVORA — Core User Flows

**Status:** Proposed flows for MVP design.

These flows describe intended behavior, including important failure and permission cases. They should be translated into wireframes and acceptance criteria before implementation.

## 1. Account creation and onboarding

1. Visitor opens the public landing page.
2. Visitor chooses to create an account.
3. User completes the selected authentication method.
4. User chooses a unique username and display name.
5. User may add an avatar, biography, language, skills, and interests.
6. User is shown relevant people, groups, and topics to explore.
7. User enters the home feed.

Requirements:
- Keep optional profile fields optional.
- Explain why information is requested.
- Handle username conflicts clearly.
- Support email verification and recovery.
- Do not block access because a user has not completed every profile field.

Failure cases:
- Invalid credentials or expired verification.
- Username already taken.
- Network interruption.
- Authentication callback failure.

## 2. Publish a community post

1. User opens the post composer.
2. User chooses a content type or writes a standard post.
3. User adds text and optional supported media.
4. User previews the post.
5. User publishes.
6. The post appears in the appropriate feed and on the author's profile.

Requirements:
- Validate length and attachment constraints.
- Show upload progress and recoverable failures.
- Prevent accidental duplicate submissions.
- Provide edit/delete controls according to policy.
- Support reporting and moderation.

## 3. Ask a question and receive help

1. User creates a question post.
2. User adds enough context to make the question understandable.
3. User may associate relevant topics.
4. Other users discover and respond.
5. Author can reply, mark a response as helpful (if this feature is approved), or continue the discussion.

The product should encourage useful context and respectful answers without making beginners feel unwelcome.

## 4. Discover and join a group

1. User opens Explore or Groups.
2. User searches or browses groups.
3. User opens a group page.
4. User reviews its purpose, rules, visibility, and recent public activity.
5. User selects Join for a public group or Request to join for a private group.
6. The system updates membership state.
7. If approval is required, moderators can approve or decline.
8. User can access group content according to membership and role.

Important states:
- Already a member.
- Request pending.
- Request declined.
- Group full or unavailable (if limits exist).
- User blocked or banned.
- Group archived.

## 5. Create and manage a group

1. Signed-in user opens Create group.
2. User enters a name, description, category, and visibility.
3. User reviews the group rules and moderation expectations.
4. User creates the group.
5. Creator becomes owner.
6. Owner can appoint moderators and manage membership.
7. Group begins with a clear empty state that helps the owner welcome members.

Requirements:
- Enforce group role permissions server-side.
- Prevent owners from accidentally orphaning a group.
- Log important moderation actions.
- Provide a report path for group content and behavior.

## 6. Publish a project

1. User opens Projects and selects Create project.
2. User enters name, summary, description, category, and technologies.
3. User selects project status.
4. User indicates whether collaboration is open.
5. User may add repository, demo, and media links.
6. User publishes.
7. Project becomes discoverable according to its visibility.

Requirements:
- Validate external URLs.
- Make project ownership clear.
- Do not imply GitHub ownership or verification unless actually checked.
- Provide edit and archive controls.

## 7. Request to collaborate

1. User discovers a project marked open to collaboration.
2. User reviews project goals and requested roles.
3. User submits a request with a short message and relevant context.
4. Project owner receives a notification.
5. Owner accepts, declines, or asks for clarification.
6. On acceptance, the contributor is added with an explicit role.
7. Both sides can see the collaboration status.

Requirements:
- Avoid duplicate pending requests.
- Let users withdraw their own requests.
- Restrict request management to authorized project roles.
- Notify users of decisions without exposing private details.

## 8. Start a private conversation

1. User opens another person's profile or an allowed interaction surface.
2. User selects Message, if messaging is permitted.
3. Existing conversation opens or a new conversation is created.
4. User sends a text message.
5. Recipient receives an in-app notification.
6. Either user can block or report the conversation.

Requirements:
- Define messaging permissions and anti-spam limits before launch.
- Enforce participant-only read access.
- Blocking must prevent further contact as defined by policy.
- Never expose message content in public feeds or search.

## 9. Report content or a user

1. User opens the report action.
2. User selects a reason and may provide context.
3. Report is submitted privately.
4. The system confirms receipt without promising a specific outcome.
5. Authorized moderators review the report.
6. Moderator records an action or closes the report.
7. Relevant parties receive only appropriate status information.

Requirements:
- Restrict report details to authorized reviewers.
- Prevent reported users from seeing the reporter's identity by default.
- Provide escalation and audit history for moderator actions.

## 10. Account and privacy controls

Users should be able to:
- Edit profile information.
- Configure notification preferences.
- Manage blocking.
- Understand profile visibility.
- Request account deletion and understand its consequences.

Deletion behavior, retention exceptions, and export options must be defined before public launch.

---

**Design rule:** each flow must include success, loading, empty, validation, permission, and error states—not only the happy path.