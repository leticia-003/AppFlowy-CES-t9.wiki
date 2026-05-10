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
