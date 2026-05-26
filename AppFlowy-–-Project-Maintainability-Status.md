## Overview

This section presents our overall assessment of the maintainability status of the AppFlowy project, based on our experience while analysing and working on the selected issues. The goal of this task is not to evaluate the project in abstract terms, but rather to reflect on how easy or difficult it was to understand, modify, test, and contribute to the codebase during real maintenance and evolution activities.

In general, our experience with AppFlowy was positive, but not without friction. The project is clearly active, has a large codebase, and follows a reasonably structured development approach. At the same time, some aspects of the setup process, internal navigation through the codebase, and cross-cutting connections between UI, shortcuts, and editor behavior made the work more time-consuming than expected for relatively small issues.

Overall, based on our experience while working on the selected issues, we would assess AppFlowy as a project with overall good maintainability, but with some areas where small improvements could significantly reduce onboarding effort and implementation cost.

---

## Evaluation scale

For this assessment, we used a **Likert scale from 1 to 5**, where:

- **1** = very poor
- **2** = poor
- **3** = acceptable
- **4** = good
- **5** = very good

---

## Maintainability assessment by knowledge artefact

| Artefact | Score | Assessment |
|----------|-------|------------|
| Documentation | 3/5 | Acceptable |
| Source code structure and readability | 4/5 | Good |
| Build and setup process | 2/5 | Poor |
| Testing support | 4/5 | Good |
| Issue tracking and task clarity | 4/5 | Good |
| Community support and contribution workflow | 4/5 | Good |

---

## 1. Documentation – **3/5**

The documentation was useful at a general level, especially for understanding what AppFlowy is, how the project is positioned, and how contributions are supposed to be submitted. It was also possible to find guidance about contributing, coding conventions, and development setup.

However, from a maintenance point of view, the documentation was not always enough to reduce the time needed to understand where specific features were implemented. For example, even for relatively small editor-related issues, it was not immediately obvious which files were responsible for shortcuts, editor commands, menu rendering, and related tests. This meant that part of the effort had to be spent manually navigating the codebase and searching through files.

Another difficulty is that the project combines several layers and technologies, especially Flutter, Dart, Rust, generated files, and internal editor abstractions. The documentation explains the project at a high level, but it does not always support fast feature-level navigation for a maintainer trying to change a very specific behavior.

### Why we gave this score
We considered the documentation acceptable because it supports initial onboarding and contribution, but not always detailed enough for quick maintenance work in specific parts of the system.

### Suggested improvements
- Add feature-oriented documentation for major modules, especially the editor
- Include small architecture maps linking responsibilities to files or folders
- Add contribution notes for common types of changes, such as shortcuts, menus, and editor commands
- Improve setup documentation for platform-specific development, especially desktop builds

---

## 2. Source code structure and readability – **4/5**

The source code was, overall, one of the strongest aspects of the project. Once the relevant files were found, the logic was usually understandable and reasonably well separated. For example, in the issue related to duplicating blocks through a keyboard shortcut, the implementation could be organized cleanly across:
- a shortcut registration file
- a dedicated duplication command handler
- a UI-related file for displaying the shortcut in the menu
- integration tests for validating the behavior

This separation of responsibilities made the actual fix easier to reason about. In particular, the command-based architecture of the editor helped because it allowed the new behavior to be introduced without hacking around the UI or creating a fragile workaround.

That said, AppFlowy is still a large project, and some file names or file locations are not always intuitive at first glance. In a few cases, understanding where a behavior was rendered or triggered required more trial and error than expected. So the structure is good, but discoverability within that structure could still improve.

### Why we gave this score
We found the code generally well organized and maintainable once the relevant area was located, but the size and internal layering of the project still create some navigation overhead.

### Suggested improvements
- Improve naming consistency in some UI and action-related files
- Add clearer module boundaries in editor-related folders
- Include short comments or developer notes in key extension points
- Create a lightweight “where things live” guide for common maintenance tasks

---

## 3. Build and setup process – **2/5**

This was the weakest aspect of our experience.

Setting up the project locally and getting it to build correctly required significantly more effort than expected, especially for desktop development. Several problems appeared during the environment setup, including dependency mismatches, Flutter version issues, toolchain inconsistencies, and build errors that were not directly related to the actual issues being fixed.

Even after the environment was mostly working, rebuilding the application was still heavy and time-consuming. For a project of this size this is understandable to some extent, but from a maintainability point of view it increases the cost of experimentation, debugging, and validation. Small code changes can end up requiring a fairly long rebuild cycle, which slows down iterative maintenance work.

This aspect had a real impact on the overall effort involved in tackling the issues.

### Why we gave this score
The setup process worked in the end, but the amount of friction involved was too high for a maintainer trying to quickly start contributing.

### Suggested improvements
- Stabilize and simplify the documented setup process
- Explicitly document the expected tool versions
- Improve guidance for Windows desktop contributors
- Separate common contributor flows from full production build flows
- Reduce the amount of work needed for small local test cycles, if possible

---

## 4. Testing support – **4/5**

The project provides a good foundation for validating behavior, especially through automated tests. In our experience, this was particularly useful because it allowed the implemented changes to be validated more confidently, instead of relying only on manual UI checks.

For the shortcut-related issue, integration tests could be added for both single-block duplication and multi-block duplication. This was a strong positive sign from a maintainability perspective, because it means that the project supports regression prevention and encourages changes to be verified in a structured way.

The only reason we did not give a 5/5 is that the testing ecosystem is still tied to the same setup/build complexity mentioned earlier. So while the testing support itself is good, its practical use is somewhat affected by the heavier development environment.

### Why we gave this score
The project supports meaningful automated validation and makes it possible to write regression tests for editor behavior, which is a very important maintainability factor.

### Suggested improvements
- Document how to run the most relevant test suites more clearly
- Add examples for common integration test patterns
- Make it easier to run only the tests relevant to one issue
- Improve the developer experience around local test execution

---

## 5. Issue tracking and task clarity – **4/5**

The GitHub issue tracker was generally helpful. Many issues were clearly titled, and some included a good description of the current behavior, expected behavior, steps to reproduce, and impact. This made it easier to choose issues that were appropriate for a software maintenance and evolution assignment.

In particular, issues that described user interaction problems or editor improvements were usually concrete enough to understand what needed to be done. The existence of labels such as `shortcuts`, `editor`, or `new feature` also helped narrow down relevant issues.

Still, not all issues were equally detailed. Some were vague, too broad, or difficult to assess in terms of effort. This is common in large open-source projects, but it still affects maintainability because a maintainer needs to spend time filtering what is realistic to work on.

### Why we gave this score
The issue tracker is active, reasonably organized, and often useful, but the quality of issue descriptions is somewhat uneven.

### Suggested improvements
- Encourage more consistent issue templates
- Ask users to include steps to reproduce whenever possible
- Separate beginner-friendly issues more clearly
- Add difficulty or scope tags for contributors

---

## 6. Community support and contribution workflow – **4/5**

The contribution workflow is well aligned with standard open-source practices. The project uses GitHub issues and pull requests in a way that is familiar and manageable. It is also clear that the project expects external contributions and has contribution guidelines in place.

From our perspective, this is a positive maintainability factor because it means that contributions can realistically be proposed, discussed, and reviewed in a structured way. The project is active, there are maintainers involved, and there is a visible contribution process.

The only reason we did not assign the maximum score is that, as external contributors, there is still some dependency on maintainers for assignment, confirmation, and review timing. That is normal in an open-source setting, but it still affects the practical cost of contributing.

### Why we gave this score
The workflow is clear, standard, and contributor-friendly, but still depends on maintainer availability and project responsiveness.

### Suggested improvements
- Keep issue triaging active
- Respond quickly to contributor intent-to-work comments
- Mark beginner-friendly issues more visibly
- Add more examples of successful past contributions

---

## Overall maintainability assessment

Taking all factors into account, we would assess the overall maintainability of AppFlowy as:

# **4/5 – Good maintainability**

AppFlowy is a live and active open-source project with a structured codebase, useful automated testing support, and a contribution workflow that makes real maintenance work possible. These are strong indicators of a maintainable software product.

The main weakness we experienced was the setup and build process, which increases the effort required even for relatively small changes. Documentation is also helpful but could be more feature-oriented, especially for maintainers trying to trace concrete behaviors through the code.

Even so, once the environment is working and the relevant files are identified, the project becomes much easier to work with. That was the case in our issues: after the initial friction, the actual implementation work was usually manageable and the structure of the code supported clean changes and proper validation.

---

## Final reflection

From a software maintenance and evolution perspective, AppFlowy is a good example of a project that is maintainable in its internal structure, but not always easy in its external onboarding experience.

In other words, the project seems easier to maintain **after** a contributor has already crossed the setup barrier and understood the internal organization. This means the core engineering quality is reasonably strong, but the maintainability experience for new contributors could still be improved.

Our overall experience suggests that AppFlowy is a solid project for maintenance and evolution work, especially because:
- it is active
- it has real issues to work on
- it supports testing
- it accepts external contributions
- its code structure allows focused fixes

At the same time, improving setup simplicity and developer-oriented documentation would reduce maintenance cost even further and make the project more accessible to future contributors.