# Add `@all` Mention For Notifications (#8652)

## Issue description and requirements

The application already supports inline actions using the `@` character, including page references, dates and reminders. However, it does not provide a quick way to mention all workspace members at once.

This makes it harder to notify everyone about an important update inside a document, especially in collaborative workspaces where users may want to call the attention of all members in a single action.

### Requirements

- As a user I want to type `@` and see an `@all` option.
- As a user I want to select `@all` and insert it inline.
- As a user I want the inserted `@all` to behave like a mention token.
- As a user I want `@all` to remain visible after reopening the document.
- As a user I want plain-text conversion/export to preserve `@all`.
- As a user I want to be able to test the feature even if I am the only member in the shared workspace.

<img width="1510" height="447" alt="Captura de ecrã 2026-05-10, às 12 44 01" src="https://github.com/user-attachments/assets/1798b9eb-571f-415d-be08-83f570faa76f" />

## Design of the Fix

The solution follows the existing inline mention architecture already used by the editor. Instead of creating a completely separate system, the fix extends the current `@mention` flow with a new mention type dedicated to all workspace members.

Key design decisions:
- Reuse the existing inline `@` actions system.
- Add a new mention type: `allMembers`.
- Store metadata directly in the mention attributes.
- Keep the feature available only for non-local/shared workspaces.
- Allow the option to appear even when the workspace has only one member, to support manual testing.

### Behaviour design

- Typing `@` opens the existing inline actions menu.
- If the workspace is shared/cloud, an `@all` option is included.
- Selecting `@all` inserts a styled inline mention token.
- The mention is serialized in the document model with workspace and member metadata.
- Plain-text conversion returns `@all` instead of the internal placeholder character.