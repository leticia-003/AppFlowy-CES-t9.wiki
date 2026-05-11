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

<img width="1920" height="990" alt="Captura de ecrã 2026-05-10, às 12 39 19" src="https://github.com/user-attachments/assets/c7629d90-c291-43ad-ba83-45c0c52a0158" />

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

## Source Code Changes

<!-- Insert git diff screenshot here -->

### New files

- `mention_all_members_block.dart`  
  Handles the visual rendering of the `@all` inline mention inside the editor.

- `all_members_notification.dart`  
  Implements the inline action handler responsible for showing the `@all` option, fetching workspace members and inserting the mention into the document.

### Modified Files

#### 1. Mention model integration

- `mention_block.dart`
  - Added new mention type:
    ```dart
    allMembers
    ```
  - Added new mention keys:
    - `workspace_id`
    - `member_count`
    - `member_emails`
    - `label`
  - Added helper:
    ```dart
    buildMentionAllMembersAttributes(...)
    ```
  - Added rendering branch for the new `allMembers` mention type.

#### 2. Editor integration

- `editor_page.dart`
  - Registered the new inline action handler:
    ```dart
    AllMembersNotificationService(context)
    ```

#### 3. Inline action handler

Implemented `AllMembersNotificationService` (in `all_members_notification.dart`):

- Detects the current workspace using `UserWorkspaceBloc`
- Ignores local workspaces
- Fetches workspace members using `UserBackendService`
- Shows `@all` in the `@` menu
- Inserts a serialized mention when selected

#### Key insertion logic

```dart
..replaceText(
  node,
  start,
  end,
  MentionBlockKeys.mentionChar,
  attributes: MentionBlockKeys.buildMentionAllMembersAttributes(
    workspaceId: workspaceId,
    memberEmails: memberEmails,
  ),
)
```
This ensures the editor inserts a real inline mention token instead of plain text.

#### 4. Rendering
editor_style.dart
Added support for the new mention type in the inline renderer
Ensures the mention gets a stable key and is rendered via WidgetSpan

#### 5. Text export / readable text conversion
text_delta_extension.dart
Added support for converting the internal representation to readable text:

```
} else if (mentionType == MentionType.allMembers.name) {
  final label = mention?[MentionBlockKeys.label] ?? 'all';
  text += '@$label';
}
```
This guarantees that plain-text output preserves @all.

#### 6. Testing adjustment
A final adjustment was made in the handler logic so @all is shown even when the shared workspace contains only one member:

```
if (members.isEmpty) {
  return InlineActionsResult(title: 'Notifications', results: const []);
}
```
This replaced the stricter condition that previously required more than one member.

#### Design considerations
Unlike page mentions or reminders, @all is not a reference to a single entity. It represents a collective mention action for the current workspace. Because of that, the implementation stores workspace-level metadata and a list of member emails directly in the mention attributes, while still fitting into the current editor mention system.

## UML and behaviour flow (conceptual)
**Before fix:** User types @ -> Existing menu opens -> No @all option available
<img width="1920" height="990" alt="Captura de ecrã 2026-05-10, às 12 39 19" src="https://github.com/user-attachments/assets/4f1630ec-c419-498b-ab47-65e8bb5fb780" />


**After fix:** User types @ -> Menu opens -> @all appears -> User selects it -> Inline mention inserted -> Mention preserved in document
<img width="1283" height="872" alt="Captura de ecrã 2026-04-11, às 21 16 37" src="https://github.com/user-attachments/assets/e00b983c-a835-4441-9b48-740df8ea449b" />


### Activity diagram

## Challenges
During the implementation, one of the main challenges was that this branch did not contain a full existing person-mention system ready to extend. The editor already supported @ actions for pages, dates and reminders, but not a built-in “mention all members” flow. Because of this, the feature had to be introduced by extending the current mention architecture carefully without breaking the existing inline actions.

Another challenge was identifying the correct place to integrate the feature. The mention rendering logic, inline actions menu and document serialization are split across different editor files, so the implementation had to update several layers consistently: menu registration, mention attributes, mention rendering and plain-text conversion.

A practical testing challenge also appeared: at first, @all only showed when the workspace had more than one member. That made the feature hard to validate manually in a shared workspace containing only one user. To solve this, the condition was relaxed so the option still appears as long as the workspace is shared/cloud and has at least one member.

A final limitation is architectural: this branch supports the editor-side @all experience, but it does not include the complete backend notification pipeline for actually sending notifications to every member. The frontend part is functional, but server-side notification behaviour depends on code outside this implementation.

## Testing
The feature was tested manually by opening a shared/cloud workspace document and typing @ inside the editor. The tests verified that:

@all appears in the inline actions menu
selecting @all inserts a single inline mention token
the mention renders correctly in the editor
reopening or continuing to edit the document keeps the mention visible
plain-text conversion preserves the value as @all
Static validation was also performed with:

flutter analyze --no-pub
The expected behaviour was achieved when @all appeared in shared workspaces, was inserted correctly as an inline mention and remained stable in the editor without crashes or syntax issues.

## Result
The final result is a functional @all mention option integrated into the AppFlowy editor. Users can type @, select @all and insert a dedicated inline mention token that is rendered correctly and preserved in the document representation.

The implementation reuses the existing mention system instead of introducing a separate parallel architecture, which keeps the change consistent with the current editor design. The solution also supports manual validation in single-member shared workspaces, which made testing more practical.

This fix provides a clean extension point for future work. If full notification delivery for all members is added later on the backend side, the editor already stores the necessary workspace/member metadata to support that evolution.

## Links to AppFlowy's repository
Issue: https://github.com/AppFlowy-IO/AppFlowy/issues/8652

Pull request: https://github.com/AppFlowy-IO/AppFlowy/pull/8660
