# Work-item — Gmail connection and data controls

## Purpose

Allow the user to authorize Gmail read-only access and control future detection and stored imported data.

## Acceptance criteria

- The user can explicitly connect Gmail.
- The app requests read-only access only.
- The app never sends, alters, or deletes Gmail messages.
- New email detection starts only after successful authorization.
- The user can disconnect Gmail.
- Disconnecting Gmail stops future detection without deleting existing imported expenses.
- The user can separately delete imported email data.
- Deleting the app account removes income, expenses, categories, goals, and associated email-derived data.
- Connection state is synchronized between web and mobile.

## Missing before implementation

- Backend/provider configuration.
- Exact deletion timing and operational backup/retention behavior.
- Authentication, sessions, encryption, secrets, access controls, and audit requirements.
- Test, accessibility, performance, and deployment targets.
