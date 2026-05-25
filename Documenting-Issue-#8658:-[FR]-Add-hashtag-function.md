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

<img width="944" height="956" alt="image" src="https://github.com/user-attachments/assets/dd5c23b6-5645-42b5-aae7-960b570e9e4f" /><br>


### New files

- `hashtag_block_keys.dart` defines the keys and structure used to store hashtags in the editor including the helper to build hashtag attributes.
- `hashtag_block.dart` handles the visual rendering of hashtags as styled inline elements inside the editor (for example `#tag`).
- `hashtag_transaction_handler.dart` registers hashtag support in the transaction system acting as a minimal placeholder for future logic.
- `hashtag_reference.dart` implements the core logic of hashtags including suggestions and insertion behaviour when a user selects a tag.
- `hashtag_actions_command.dart` connects the `#` character to the inline actions system triggering the hashtag menu when typed.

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

#### 3. Inline action handler

Implemented `HashtagReferenceService` (in `hashtag_reference.dart`):

- Provides static suggestions (`todo`, `bug`, `idea` and others)
- Handles selection logic

#### Key fix (cursor issue)

```dart
..replaceText(...)
..insertText(node, start + 1, ' ')
..afterSelection = Selection.collapsed(...)
```

This ensures that the hashtag is inserted, space is added and the cursor is repositioned.

#### 4. Rendering
- `editor_style.dart`
  - Added support for hashtag attribute
  - Rendered using WidgetSpan


#### 5. Text export
- `text_delta_extension.dart`

Added support for converting internal representation to readable text:
```dart
if (op.text == HashtagBlockKeys.hashtagChar) {
  text += '#$name';
}
```

#### 6. Markdown/parser
- `custom_paragraph_node_parser.dart`

Ensures hashtags are preserved when exporting: `text += '#$name';`


#### Design considerations

Hashtags are purely textual semantic markers and do not reference entities (pages or users). This keeps implementation simple, performance lightweight
and UX intuitive.

## UML and behaviour flow (conceptual)

**Before fix:** User types `#` -> No action triggered

<img width="1897" height="250" alt="Captura de ecrã 2026-04-13 212119" src="https://github.com/user-attachments/assets/496ef821-aca3-4068-8495-21ea7a951e37" /> <br>

**After fix:** User types `#` -> Menu opens -> User selects tag -> Inline block inserted -> Cursor continues after tag

<img width="1300" height="553" alt="Captura de ecrã 2026-04-13 212154" src="https://github.com/user-attachments/assets/afa95995-8e49-4ccc-8ee4-8a290cf4d028" /> <br>

### Sequence diagram

<img width="947" height="527" alt="image" src="https://github.com/user-attachments/assets/4cf53823-444d-4dfa-b0ea-d0ede0771426" />

### Activity diagram

<img width="991" height="866" alt="image" src="https://github.com/user-attachments/assets/5dbb00f2-bbe1-469c-8a95-7c7a5fdd8d50" />



## Challenges

During the implementation, one of the main challenges was that the editor architecture was already strongly connected to the existing `@mention` feature. Mentions were designed to reference pages, dates, reminders and other entities while hashtags needed to behave as simpler textual semantic markers. Because of this, the solution had to reuse the editor’s inline action infrastructure without coupling hashtags directly to the mention system.

Another challenge was the transaction system. Some parts of the editor transaction handling were mainly designed around mention blocks which meant that hashtag support had to be introduced carefully. For the initial version, the hashtag transaction handler was kept minimal, allowing the feature to work without adding unnecessary backend or synchronization complexity.

A specific issue appeared after inserting a hashtag: the user could not continue typing naturally after the inserted inline block. This happened because the hashtag was inserted as a special inline element, leaving the cursor positioned too close to the block. The fix was to manually insert a space after the hashtag and move the cursor after that space.

There was also a possible conflict with the existing `#` shortcut used by the editor to create headings. Since `#` already has meaning in markdown style editing the hashtag feature had to be implemented through the inline actions system in a way that did not break the existing heading shortcut behaviour.

## Testing

The feature was tested manually by inserting several different hashtags through the new `#` menu and verifying that each selected hashtag appeared correctly inside the editor. The tests also included writing text before and after hashtags to confirm that normal typing continued to work after insertion. Copy behaviour was also tested.

The expected behaviour was achieved when hashtags appeared correctly in the editor, the cursor moved to the correct position after insertion and the editor continued working without crashes, freezes or unexpected text editing issues.


## Result

The final result is a functional hashtag system for the AppFlowy editor. The feature allows users to type `#`, open a hashtag suggestion menu, select a tag, insert it as an inline element and continue typing normally afterwards.

The implementation is independent from the existing mention system, which keeps the behaviour of `@` and `#` clearly separated. This makes the feature easier to maintain and avoids mixing hashtags with page references, date references or reminders.

The solution introduces changes to the existing codebase while still providing a clear extension point for future improvements. In the future, this implementation can be expanded with dynamic tag suggestions, tag search and filtering.


## Links to AppFlowy's repository
**Issue:** https://github.com/AppFlowy-IO/AppFlowy/issues/8658

<img width="942" height="491" alt="image" src="https://github.com/user-attachments/assets/a4921888-137e-4fca-925c-70ddd087f702" /><br>


**Pull request:** https://github.com/AppFlowy-IO/AppFlowy/pull/8667

<img width="942" height="493" alt="image" src="https://github.com/user-attachments/assets/f29ef640-66b4-4de3-b5b9-f874abbc8341" /><br>


# Project Maintainability Status

Based on the experience of implementing the hashtag feature (#8658), the overall maintainability of the AppFlowy project can be considered **Good (B / 4 out of 5)**. The project has a modular architecture and a relatively organized editor system which made it possible to extend existing functionality without major structural changes. However, some areas of the codebase are strongly coupled to previous implementations, especially around the mention and transaction systems which increases the effort required to introduce new inline features.

| Artefact | Rating | Assessment |
|---|---|---|
| Documentation | 3/5 | The project documentation provides a general understanding of the architecture but there is limited detailed documentation about the editor internals and inline action system. Understanding how mentions, shortcuts and transactions interacted required inspecting multiple files manually. |
| Source Code Structure | 4/5 | The codebase is generally modular and organized, especially in the editor plugin structure. |
| Code Readability | 4/5 | Most files use clear naming conventions and consistent architecture. However, some systems are tightly coupled to mentions, making it harder to generalize functionality for new inline elements. |
| Extensibility | 4/5 | The editor architecture supports extensions through plugins, handlers and shortcuts. Creating a new hashtag system was possible without large structural changes. |
| Community Support | 3/5 | The GitHub repository is active and issues/pull requests are well managed. However, the comunication with moderators is made though Discord and it takes some days or even weeks for them to reply and some moderators don't even reply. |
| Testing Infrastructure | 3/5 | While the project contains tests, the hashtag feature mainly required manual testing because there were limited examples of automated tests for similar inline editor behaviours. |

## Main maintainability observations

One positive aspect of the project is the modular editor plugin architecture. The existence of components such as inline actions, shortcuts and renderers made it possible to reuse existing patterns when implementing hashtags. This reduced the amount of code that needed to be introduced and minimized the impact on the rest of the editor.

However, maintainability is affected by the strong coupling between some systems and the existing `@mention` feature. Several parts of the transaction and inline logic were designed specifically around mentions instead of generic inline entities. Because of this, introducing hashtags required understanding internal dependencies that were not immediately obvious.

Another challenge was the lack of detailed internal documentation for the editor flow. Understanding how shortcuts, inline menus, rendering and transaction updates interacted required navigating through multiple files and experimenting directly with the codebase.

## Suggested improvements

- Improve documentation of the editor architecture, especially the flow between shortcuts, inline actions and transaction handlers.
- Generalize mention-specific logic into reusable inline entity abstractions.
- Add automated tests for inline editor behaviours such as cursor movement and inline insertion.
- Provide extension development guidelines for contributors implementing new editor plugins.
- Reduce coupling between transaction handling and mention-specific data structures.


