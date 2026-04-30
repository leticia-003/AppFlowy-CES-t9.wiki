# Add Hashtag Feature (#8658)

## Issue description and requirements

The application currently supports inline actions using the `@` character (mentions) but lacks support for hashtags (`#`), which are widely used for categorization and quick tagging in modern editors.

The absence of hashtags limits the ability to organize content semantically, quickly reference topics and improve user productivity when structuring notes.

### Requirements

- As a user I want to type `#` and see hashtag suggestions.
- As a user I want to select a hashtag and insert it inline.
- As a user I want to continue typing after inserting a hashtag.
- As a user I want hashtags to be visually distinct from normal text.
- As a user I want hashtags to be preserved when copying or exporting text.


<img width="1897" height="250" alt="Captura de ecrã 2026-04-13 212119" src="https://github.com/user-attachments/assets/496ef821-aca3-4068-8495-21ea7a951e37" />

## Design of the Fix

The solution follows the architecture already used for `@mentions` but introduces a **separate and simplified system** for hashtags to avoid coupling with page references or backend logic.

Key design decisions:
- Implement hashtags as **inline blocks**, similar to mentions.
- Use a dedicated attribute (`hashtag`) instead of reusing mention logic.
- Create a separate inline action trigger (`#`) independent of `@`.
- Keep the system lightweight (no backend dependency).

### Behaviour design

- Typing `#` opens a suggestion menu.
- Selecting a tag inserts a styled inline element.
- A space is automatically inserted after the hashtag.
- Cursor moves after the inserted hashtag → user can continue typing.

## Source Code Changes

### New files

- `hashtag_block_keys.dart`
- `hashtag_block.dart`
- `hashtag_transaction_handler.dart`
- `hashtag_reference.dart`
- `hashtag_actions_command.dart`

### Modified Files

#### 1. Editor integration

- `editor_page.dart`
  - Added `hashtagActionsService`
  - Passed service to shortcut builder
  - Added disposal of service

#### 2. Shortcut registration

- `character_shortcuts.dart`
  - Added new shortcut:
    ```dart
    hashtagActionsCommand(...)
    ```

### 3. Inline action handler

Implemented `HashtagReferenceService` (in `hashtag_reference.dart`??????):

- Provides static suggestions (`todo`, `bug`, `idea` and others)
- Handles selection logic

#### Key fix (cursor issue)

```dart
..replaceText(...)
..insertText(node, start + 1, ' ')
..afterSelection = Selection.collapsed(...)
```

This ensures that the hashtag is inserted, space is added and the cursor is repositioned.

### 4. Rendering
- `editor_style.dart`
  - Added support for hashtag attribute
  - Rendered using WidgetSpan


### 5. Text export
- `text_delta_extension.dart`

Added support for converting internal representation to readable text:
```dart
if (op.text == HashtagBlockKeys.hashtagChar) {
  text += '#$name';
}
```

### 6. Markdown/parser
- `custom_paragraph_node_parser.dart`

Ensures hashtags are preserved when exporting: `text += '#$name';``


#### Design considerations

Hashtags are purely textual semantic markers and do not reference entities (pages or users). This keeps implementation simple, performance lightweight
and UX intuitive.

## UML and behaviour flow (conceptual)

**fazer o uml!!!!**

**Before fix:** User types `#` -> No action triggered

<img width="1897" height="250" alt="Captura de ecrã 2026-04-13 212119" src="https://github.com/user-attachments/assets/496ef821-aca3-4068-8495-21ea7a951e37" /> <br>

**After fix:** User types `#` -> Menu opens -> User selects tag -> Inline block inserted -> Cursor continues after tag

<img width="1300" height="553" alt="Captura de ecrã 2026-04-13 212154" src="https://github.com/user-attachments/assets/afa95995-8e49-4ccc-8ee4-8a290cf4d028" /> <br>

