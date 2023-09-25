# **Types of Pull Request**

  - _Pull requests will only be approved upon development of test cases related to the resource. I recommend using the Test Driven Development methodology to ensure cohesion and quality in the development cycle._

1. 🐞 fix

Fixes a system problem.

2. ✨ feat

Adds new functionality to the system.

3. ⚡ perf

Change aimed at optimizing system performance.

4. 🚀release

Moving to the main branch and production environment.

5. 🚢release_candidate

Switching to the homolog branch and homolog environment

6. 🧪 non_prod_release

Change to branch homolog and main (must always be done for both) in something that does not change code in production, e.g. Documentation, tests or rehearsal code when these will not be incorporated into release_candidate or release in the future. IT CAN NEVER CONTAIN FILES THAT MODIFY THE SYSTEM OR STAY ON THE SAME PAGE.

🔖 Other supported types

7. 📦 build

Changes that affect the system build process, such as adding libraries and dependencies, version changes, etc.
Example: add/remove/update npm; changes to NUGET;

8. 💚 chore

Code quality of life changes. They do not affect the system itself, but the quality of development. This can occur via the addition of linter, prettier, automation tools, etc.
Example: Change in lint rules; add prettier; add more file extensions to .gitignore; add swagger; add storybook; etc

9. ♾️ ci

Changes related to the Continuous Integration (CI) flow.
Example: Circle, Travis, BrowserStack, etc.

10. 📚 docs

Adds documentation to the codebase.
Example: Documentation of a function; inner source documentation; changes to the project README;

11. ♻ refactor

Maintenance of the code base that does not generate changes in the system's behavior.
Example: Rewriting a part of the code to improve readability; apply a code review;

12.   ↩ revert

Reverts a change to the system.
Example: Cherry-pick rolling back the system to a previous version

13. 🎨 style

CODE STYLE changes that do not generate any changes to the system (such as adding or deleting spaces and blank lines, line breaks). They are generally applied by LINTER or code Prettier rules automatically, or changes in the team naming pattern, etc.
Example: Change the style-guide; change the lint convention and apply it to the code; arrange indentations; remove whitespace; remove comments;

14. 🎯 test

Creating or changing test codes.
Example: Creation of unit and integration tests;

15. 🚧 WIP

Code in progress. should be avoided when possible.

16. 🌐 Intl

Internationalization and localization changes, such as adding support for a new language, or changes to existing dictionaries.
Example: Changing the localization records of a language; creation of a new translation dictionary; deletion of records no longer used;
