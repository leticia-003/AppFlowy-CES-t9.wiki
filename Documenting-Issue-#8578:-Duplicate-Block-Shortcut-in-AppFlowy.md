# Add Cmd/Ctrl + D shortcut for duplicating document blocks (#8578)

**Author**

- Ana Carolina da Costa Coutinho - up202108685

## Issue identification

This issue corresponds to **[[FR] Add Cmd/Ctrl + D shortcut for duplicating document blocks (#8578)](https://github.com/AppFlowy-IO/AppFlowy/issues/8578)** in the AppFlowy GitHub issue tracker.

At the moment, AppFlowy already allows users to duplicate document blocks through the block action menu. However, this action is only available through the graphical interface, which makes the workflow slower than it should be, especially for users who rely heavily on keyboard shortcuts while editing documents.

The purpose of this issue is to improve the editing experience by adding a keyboard shortcut for block duplication and making that shortcut visible in the appropriate places in the interface.

This is a small but meaningful evolution of the product. It does not involve visual styling, configuration files, or translation. Instead, it requires changes in editor behavior, shortcut handling, and user interface consistency, which makes it suitable for a software maintenance/evolution assignment.

<img width="1725" height="460" alt="image" src="https://github.com/user-attachments/assets/57226e13-d48a-4784-929f-91627252cad6" />

---

## Problem description

The document editor already includes a **Duplicate** action in the block action menu, so the underlying functionality exists. The problem is that users cannot trigger that same action directly from the keyboard.

This creates an inconsistency in the editor experience. Many editing actions already benefit from direct shortcuts, but duplicating blocks still requires opening a menu and selecting the corresponding option manually. For frequent users, this becomes repetitive and slower than necessary.

The issue request defines the intended improvement clearly:

* **Cmd + D** should duplicate the current block on macOS
* **Ctrl + D** should duplicate the current block on Windows and Linux
* if multiple blocks are selected, the shortcut should duplicate all selected blocks
* the block action menu should show the shortcut next to the **Duplicate** action
* the shortcut should also appear in **Settings > Shortcuts**

This issue matters because duplication is a very common action during document editing. Users often duplicate blocks to reuse structure, preserve formatting, or speed up repetitive writing tasks. Without a shortcut, the editor feels less efficient than it could be.

---

## Context and motivation

This issue is relatively small, but it improves a high-frequency interaction in the editor.

In applications centered around content creation, keyboard shortcuts are essential for productivity. AppFlowy already supports shortcut-driven editing in other areas, so the absence of a duplication shortcut stands out as an unnecessary limitation.

From a usability perspective, this issue improves:

* editing speed
* consistency across editor actions
* discoverability of functionality
* alignment with user expectations from modern document editors

This is especially relevant for desktop use, where users are more likely to rely on shortcuts than on menu navigation.

---

## Environment details

This issue targets the **desktop version** of AppFlowy.

**Application context**

* **Project:** AppFlowy
* **Type of feature:** editor shortcut / desktop usability improvement
* **Affected area:** document editor

**Relevant platforms**

* **Windows:** expected shortcut is `Ctrl + D`
* **Linux:** expected shortcut is `Ctrl + D`
* **macOS:** expected shortcut is `Cmd + D`

**Development environment used**

This issue was investigated in a local Windows development environment, using the AppFlowy source code and build process for the desktop app.

**Relevant technologies involved**

* **Flutter**
* **Dart**
* **Rust**
* AppFlowy’s internal editor and shortcut handling system

**Relevant toolchain used during setup/build**

* Flutter desktop build for Windows
* Dart tooling
* Cargo / Rust build pipeline
* AppFlowy desktop executable output

---

## Steps to reproduce the issue

**Current behavior**

The duplication feature exists only in the block action menu.

**Steps to reproduce**

1. Open AppFlowy on desktop.
2. Open any document.
3. Select or focus a document block.
4. Try to duplicate the block using the keyboard.
5. Press **Ctrl + D** on Windows/Linux or **Cmd + D** on macOS.
6. Observe that nothing happens, or that duplication is not triggered through this shortcut.
7. Open the block action menu and notice that **Duplicate** exists as a menu option.
8. Open **Settings > Shortcuts** and verify that the duplication shortcut is listed there.

This video demonstrates the original behavior of the issue, before the fix was implemented.

https://github.com/user-attachments/assets/deac00e6-66ab-4953-9bcd-3cd4165ea7b1



These steps show that the duplication functionality is present, but the shortcut support is missing.

---

## Expected behavior vs actual behavior

**Expected behavior**

The editor should support keyboard-based duplication of blocks.

More specifically:

* pressing **Ctrl + D** on Windows/Linux should duplicate the currently selected block
* pressing **Cmd + D** on macOS should duplicate the currently selected block
* if multiple blocks are selected, all selected blocks should be duplicated
* the block action menu should display the correct shortcut next to **Duplicate**
* the shortcut should be listed in **Settings > Shortcuts**

**Actual behavior**

* the **Duplicate** action is only accessible from the block action menu
* there is no keyboard shortcut for block duplication
* the shortcut is not displayed next to the **Duplicate** menu entry

---

## Requirements

Since this issue affects the desktop editor workflow, the requirements are mainly functional and usability-related.

**Functional requirements**

1. The system shall allow users to duplicate the currently selected block using a keyboard shortcut.
2. The system shall use **Cmd + D** as the duplication shortcut on macOS.
3. The system shall use **Ctrl + D** as the duplication shortcut on Windows and Linux.
4. The system shall support duplication of multiple selected blocks through the same shortcut.
5. The system shall display the shortcut next to the **Duplicate** item in the block action menu.
6. The system shall display the shortcut in **Settings > Shortcuts**.

**Usability requirements**

1. The shortcut should feel consistent with existing shortcut-driven actions in the editor.
2. The shortcut should be easily discoverable both in the editor menu and in the shortcuts settings page.
3. The behavior triggered by the shortcut should be identical to the behavior triggered by the existing **Duplicate** menu action.

---

## User stories

* As a desktop user, I want to duplicate the current block with a shortcut so that I can edit documents faster.
* As a desktop user, I want the duplication shortcut to work with multiple selected blocks so that I can duplicate content in bulk.
* As a desktop user, I want to see the shortcut in the block action menu so that I can learn it naturally while using the editor.

---

## Use cases

- **Use case 1: duplicate a single block**

**Actor:** AppFlowy desktop user

**Precondition:**
A document is open and one block is selected or focused.

**Main flow:**

1. The user presses **Ctrl + D** or **Cmd + D**, depending on the platform.
2. The editor detects the duplication shortcut.
3. The editor triggers the existing duplication action.
4. The selected block is duplicated.

**Postcondition:**
A copy of the selected block appears in the document.

---

- **Use case 2: duplicate multiple blocks**

**Actor:** AppFlowy desktop user

**Precondition:**
A document is open and multiple blocks are selected.

**Main flow:**

1. The user presses the duplication shortcut.
2. The editor detects that more than one block is selected.
3. The duplication action is applied to all selected blocks.
4. The duplicated blocks are inserted in the correct order.

**Postcondition:**
All selected blocks are duplicated.

---

- **Use case 3: discover the shortcut in the block action menu**

**Actor:** AppFlowy desktop user

**Precondition:**
A document block is openable through the action menu.

**Main flow:**

1. The user opens the block action menu.
2. The user sees the **Duplicate** action.
3. The user sees the corresponding keyboard shortcut next to it.

**Postcondition:**
The user can discover the duplication shortcut through the menu.

---

## Source code files involved

This issue mainly affects the editor shortcut system, the duplication command, the block action menu, and the tests used to validate the final behavior.

**Directly involved files**

- **`command_shortcuts.dart`**  
  This file registers the editor shortcut commands. It was updated to include the new duplication shortcut command.

- **`custom_duplicate_block_command.dart`**  
  This is the main file of the fix. It defines the new shortcut (`ctrl+d` / `cmd+d`) and contains the handler that duplicates either the current block or all selected blocks.

- **`depth_option_action.dart`**  
  This file was updated so that the **Duplicate** action in the block menu shows the correct shortcut label (`Cmd+D` or `Ctrl+D`).

- **`document_shortcuts_test.dart`**  
  This file contains the integration tests added to validate the new behavior for both single-block and multi-block duplication.

**Indirectly involved parts**

- editor selection handling
- node duplication logic
- platform-specific shortcut display
- localization used for the duplicate action description

**Relevant code fragments**

The most important code fragments involved in this issue are:

- the shortcut registration in `command_shortcuts.dart`
- the `customDuplicateBlockCommand` definition in `custom_duplicate_block_command.dart`
- the `_duplicateBlockCommandHandler` logic for single and multiple block duplication
- the `rightIcon` method in `depth_option_action.dart`, used to display the shortcut in the block menu
- the integration tests in `document_shortcuts_test.dart`

---

## Design of the fix

The fix was designed to extend the existing block duplication functionality through the editor shortcut system, instead of introducing a completely separate duplication flow.

The editor already had a **Duplicate** action in the block action menu, so the goal was not to create a new feature from scratch. The missing part was adding keyboard shortcut support for that behavior and exposing the shortcut in the user interface.

### Design decision

The implemented solution follows these steps:

- register a new shortcut for duplication
- bind that shortcut to a dedicated duplication handler
- support both single-block and multi-block duplication
- show the shortcut in the block action menu
- validate the behavior through integration tests

### Why this design makes sense

This approach is better because:

- it avoids duplicating unnecessary UI-driven logic
- it keeps shortcut behavior consistent with existing editor commands
- it makes the fix easier to maintain
- it ensures that duplication behaves consistently whether triggered from the menu or from the keyboard

### Main design concern

The main challenge was handling multiple selected blocks correctly.

A simple implementation could duplicate only the currently focused block, but the issue explicitly requires duplicating all selected blocks when the selection spans more than one block. Because of that, the handler had to inspect the selection carefully and branch between single-block and multi-block duplication.

---

## UML diagram of the fix

**Sequence diagram**

<img width="942" height="540" alt="image" src="https://github.com/user-attachments/assets/cdc1e621-d02a-4af8-8952-df13611214db" />


**State-oriented view**

<img width="469" height="787" alt="image" src="https://github.com/user-attachments/assets/3742e737-59be-490a-83f3-616fff18ed18" />


---

## Relevant code snippets

At the time of implementation, the fix was split into four main parts: registering the shortcut, implementing the duplication handler, exposing the shortcut in the UI, and validating the behavior with integration tests. The code below reflects the actual implementation used in the project.

**Registering the shortcut in the editor command list**

The new duplication shortcut was added to the editor shortcut registry in `command_shortcuts.dart`.  
This ensures that the command becomes part of the document editor’s keyboard shortcut system and is handled alongside the other custom editor shortcuts.

```dart
import 'package:appflowy/plugins/document/presentation/editor_plugins/shortcuts/custom_duplicate_block_command.dart';

List<CommandShortcutEvent> commandShortcutEvents = [
  ...simpleTableCommands,

  customExitEditingCommand,
  backspaceToTitle,
  removeToggleHeadingStyle,

  arrowUpToTitle,
  arrowLeftToTitle,

  toggleToggleListCommand,

  ...localizedCodeBlockCommands,

  customCopyCommand,
  customPasteCommand,
  customPastePlainTextCommand,
  customCutCommand,
  customUndoCommand,
  customRedoCommand,

  ...customTextAlignCommands,

  customDuplicateBlockCommand,
  customDeleteCommand,
  insertInlineMathEquationCommand,

  ...standardCommandShortcutEvents
    ..removeWhere(
      (shortcut) => [
        copyCommand,
        cutCommand,
        pasteCommand,
        pasteTextWithoutFormattingCommand,
        toggleTodoListCommand,
        undoCommand,
        redoCommand,
        exitEditingCommand,
        ...tableCommands,
        deleteCommand,
      ].contains(shortcut),
    ),

  emojiShortcutEvent,
];

```

<img width="1221" height="444" alt="image" src="https://github.com/user-attachments/assets/f604475a-a34e-4992-8382-d74ffd73609b" />


**Defining the duplication shortcut and its handler**

The actual shortcut was implemented in custom_duplicate_block_command.dart through a CommandShortcutEvent.
The command uses ctrl+d on Windows/Linux and cmd+d on macOS.
The same handler supports both single-block duplication and multi-block duplication. If the selection spans more than one block, the handler collects all nodes in the selection and inserts deep copies of them. Otherwise, it duplicates only the current block.

```dart
import 'dart:async';

import 'package:appflowy/generated/locale_keys.g.dart';
import 'package:appflowy/plugins/document/presentation/editor_notification.dart';
import 'package:appflowy_editor/appflowy_editor.dart';
import 'package:easy_localization/easy_localization.dart';
import 'package:flutter/material.dart';

/// Duplicate block(s).
///
/// - support
///   - desktop
///   - web
final CommandShortcutEvent customDuplicateBlockCommand = CommandShortcutEvent(
  key: 'duplicate selected block',
  getDescription: () => LocaleKeys.document_plugins_optionAction_duplicate.tr(),
  command: 'ctrl+d',
  macOSCommand: 'cmd+d',
  handler: _duplicateBlockCommandHandler,
);

CommandShortcutEventHandler _duplicateBlockCommandHandler = (editorState) {
  final selection = editorState.selection;
  if (selection == null) {
    return KeyEventResult.ignored;
  }

  final transaction = editorState.transaction;
  final normalizedSelection = selection.normalized;
  final isMultiBlockSelection =
      normalizedSelection.start.path != normalizedSelection.end.path;

  if (editorState.selectionType == SelectionType.block ||
      isMultiBlockSelection) {
    final nodes = editorState.getNodesInSelection(normalizedSelection);
    if (nodes.isEmpty) {
      return KeyEventResult.ignored;
    }

    transaction.insertNodes(
      normalizedSelection.end.path.next,
      nodes.map((node) => node.deepCopy()).toList(),
    );
  } else {
    final node = editorState.getNodeAtPath(normalizedSelection.end.path);
    if (node == null) {
      return KeyEventResult.ignored;
    }

    transaction.insertNode(node.path.next, node.deepCopy());
  }

  unawaited(
    editorState.apply(transaction).then((_) {
      EditorNotification.paste().post();
    }),
  );

  return KeyEventResult.handled;
};

```

**Showing the shortcut in the block action menu**

The block action menu was updated in depth_option_action.dart.
More specifically, in OptionActionWrapper.rightIcon, the code now checks whether the current action is OptionAction.duplicate. If so, it renders the shortcut label on the right side of the menu item, using Cmd+D on macOS and Ctrl+D on other platforms.

```dart
class OptionActionWrapper extends ActionCell {
  OptionActionWrapper(this.inner);

  final OptionAction inner;

  @override
  Widget? leftIcon(Color iconColor) => FlowySvg(inner.svg);

  @override
  Widget? rightIcon(Color iconColor) {
    if (inner != OptionAction.duplicate) {
      return null;
    }

    return FlowyText.regular(
      UniversalPlatform.isMacOS ? 'Cmd+D' : 'Ctrl+D',
      color: iconColor.withValues(alpha: 0.65),
      fontSize: 12,
    );
  }

  @override
  String get name => inner.description;
}

```

<img width="1205" height="807" alt="image" src="https://github.com/user-attachments/assets/e1d0684f-08d2-402a-80ed-c1d8386bafba" />


This change is small, but it is important for discoverability because users can now see the shortcut directly in the same place where the Duplicate action was already available.

**Testing the shortcut with integration tests**

The behavior was validated in document_shortcuts_test.dart using integration tests.
Two dedicated tests were added: one for duplicating the current block and one for duplicating a multi-block selection. Both tests simulate pressing D together with Control on Windows/Linux or Meta on macOS, then verify the resulting document structure.

Test for duplicating the current block


```dart
    testWidgets('custom duplicate block command - duplicate current block', (
      tester,
    ) async {
      await tester.initializeAppFlowy();
      await tester.tapAnonymousSignInButton();

      const pageName = 'Test Duplicate Block Shortcut';
      await tester.createNewPageWithNameUnderParent(name: pageName);

      await tester.tap(find.byType(AppFlowyEditor));

      final editorState = tester.editor.getCurrentEditorState();
      final transaction = editorState.transaction;
      const text1 = 'First block';
      const text2 = 'Second block';
      transaction.insertNodes(
        [0],
        [
          paragraphNode(text: text1),
          paragraphNode(text: text2),
        ],
      );
      await editorState.apply(transaction);
      await tester.pumpAndSettle();

      await tester.editor.updateSelection(
        Selection.collapsed(
          Position(path: [0], offset: text1.length),
        ),
      );

      await tester.simulateKeyEvent(
        LogicalKeyboardKey.keyD,
        isControlPressed: !UniversalPlatform.isMacOS,
        isMetaPressed: UniversalPlatform.isMacOS,
      );
      await tester.pumpAndSettle();

      expect(
        tester.editor.getNodeAtPath([0]).delta?.toPlainText(),
        equals(text1),
      );
      expect(
        tester.editor.getNodeAtPath([1]).delta?.toPlainText(),
        equals(text1),
      );
      expect(
        tester.editor.getNodeAtPath([2]).delta?.toPlainText(),
        equals(text2),
      );
    });


```

Test for duplicating a multi-block selection

```dart
    testWidgets(
        'custom duplicate block command - duplicate multi-block selection', (
      tester,
    ) async {
      await tester.initializeAppFlowy();
      await tester.tapAnonymousSignInButton();

      const pageName = 'Test Duplicate Multi Block Shortcut';
      await tester.createNewPageWithNameUnderParent(name: pageName);

      await tester.tap(find.byType(AppFlowyEditor));

      final editorState = tester.editor.getCurrentEditorState();
      final transaction = editorState.transaction;
      const text1 = 'First block';
      const text2 = 'Second block';
      const text3 = 'Third block';
      transaction.insertNodes(
        [0],
        [
          paragraphNode(text: text1),
          paragraphNode(text: text2),
          paragraphNode(text: text3),
        ],
      );
      await editorState.apply(transaction);
      await tester.pumpAndSettle();

      editorState.selection = Selection(
        start: Position(path: [0]),
        end: Position(path: [1], offset: text2.length),
      );

      await tester.simulateKeyEvent(
        LogicalKeyboardKey.keyD,
        isControlPressed: !UniversalPlatform.isMacOS,
        isMetaPressed: UniversalPlatform.isMacOS,
      );
      await tester.pumpAndSettle();

      expect(editorState.document.root.children, hasLength(5));
      expect(
        tester.editor.getNodeAtPath([0]).delta?.toPlainText(),
        equals(text1),
      );
      expect(
        tester.editor.getNodeAtPath([1]).delta?.toPlainText(),
        equals(text2),
      );
      expect(
        tester.editor.getNodeAtPath([2]).delta?.toPlainText(),
        equals(text1),
      );
      expect(
        tester.editor.getNodeAtPath([3]).delta?.toPlainText(),
        equals(text2),
      );
      expect(
        tester.editor.getNodeAtPath([4]).delta?.toPlainText(),
        equals(text3),
      );
    });
```

**Summary of what these snippets show**

These snippets reflect the actual structure of the implemented fix:

the shortcut is registered in the editor shortcut list
the duplication command is implemented with real platform-specific bindings
the handler supports both single-block and multi-block duplication
the block action menu now shows the shortcut label
integration tests confirm that the behavior works as expected

Overall, this part of the implementation shows that the fix was not limited to adding a shortcut keybinding. It also ensured that the feature was consistent across command handling, menu discoverability, and automated validation.

---

## Fix source code

The implemented solution consisted of the following changes:

**Add a new duplication shortcut**

A platform-aware keyboard shortcut was introduced:

* **Cmd + D** on macOS
* **Ctrl + D** on Windows/Linux

**Connect the shortcut to the existing duplicate functionality**

Instead of creating a new duplication mechanism, the shortcut was connected to the duplication action that already existed in the block action menu.

This keeps behavior consistent and avoids code duplication.

**Support multi-selection correctly**

The duplication action was adjusted so that:

* if one block is selected, that block is duplicated
* if multiple blocks are selected, all selected blocks are duplicated

This part is important because an incomplete implementation could wrongly duplicate only one block even when the editor has multiple selected blocks.

**Update the block action menu**

The block action menu was updated so that the **Duplicate** item now shows the appropriate shortcut label.

---

## Validation and testing

After implementing the fix, the issue should be validated directly in the desktop application.

**Test 1: duplicate one block**

1. Open AppFlowy.
2. Open any document.
3. Select one block.
4. Press **Ctrl + D**.
5. Check whether the block is duplicated.

**Test 2: duplicate multiple blocks**

1. Open a document.
2. Select multiple blocks.
3. Press **Ctrl + D**.
4. Check whether all selected blocks are duplicated.

**Test 3: block action menu visibility**

1. Open the action menu of a block.
2. Locate the **Duplicate** action.
3. Check whether the shortcut is displayed next to it.

**Test 4: settings visibility**

1. Open **Settings > Shortcuts**.
2. Search for the duplication shortcut.
3. Check whether the action appears with the correct label.

**Test 5: regression testing**

1. Confirm that duplicating through the menu still works.
2. Confirm that unrelated shortcuts still work.
3. Confirm that the new shortcut does not break selection behavior.

This video demonstrates the behavior of the issue after the fix was implemented.

https://github.com/user-attachments/assets/d8ef24b1-c8bb-4e1c-9e4f-4700e1b1e6c1


---

## Pull request submission

The implemented fix was submitted to the AppFlowy project through a pull request, following the contribution workflow used by the repository.

**Pull request**

- **Title:** Add Cmd/Ctrl + D shortcut for duplicating document blocks #8578
- **Related issue:** #8578
- **Pull request link:** https://github.com/AppFlowy-IO/AppFlowy/pull/8627

The pull request includes the implementation of the new shortcut, the update to the block action menu so that the shortcut is visible next to **Duplicate**.

---

## Additional context

This issue is a good example of a small but meaningful maintenance/evolution task.

It does not require creating a large new feature, but it still improves the application in a way that users will immediately notice. It is also a very good issue from a maintainability and evolution perspective because it shows how an existing feature can be extended in a consistent way rather than rewritten from scratch.

Another important point is that this issue involves several related concerns:

* shortcut registration
* editor command reuse
* UI consistency
* multi-selection correctness
* settings discoverability

---

## Project Maintainability Status

Based on my experience while working on this issue, I would rate the maintainability of the AppFlowy project as **4 out of 5**.

Overall, the project is reasonably well structured and it is possible to understand how things work, but it still requires some effort to navigate the codebase and find the right places to make changes.

### Documentation (3/5)

The documentation exists, but it is not always enough when trying to understand specific parts of the system, especially the editor and shortcut handling.

In my case, it was not immediately obvious where keyboard shortcuts were defined or how they were connected to editor actions. I had to explore multiple files before understanding the full flow.

Improvements:
- Add clearer documentation about the editor architecture
- Provide examples of how to add or modify shortcuts
- Include short explanations for key components

### Source Code (4/5)

The code is generally well organized and modular. Once I found the relevant files, such as the shortcut registration and command handler, it was possible to implement the feature without major issues.

However, some parts of the editor logic are not very easy to understand at first, especially around selections and transactions. It took some time to understand how duplication should work for multiple blocks.

Improvements:
- Add more inline comments in complex logic
- Improve clarity in some method names
- Provide small examples of common operations

### Community / Issue Quality (4/5)

The GitHub issue (#8578) was clear and well described. It included the expected behavior and requirements, which made it easier to understand what needed to be implemented.

Even though I did not interact directly with the community, the issue itself was enough to guide the work.

Improvements:
- Provide more examples of similar past issues
- Add contribution guidelines focused on common tasks

### Overall Assessment

From this task, I can say that the project is maintainable, but not trivial to work with at the beginning. It requires some exploration and understanding of internal structures.

Once the main concepts are clear, making changes becomes easier. However, better documentation and guidance would reduce the initial effort and make the project more accessible, especially for new contributors.