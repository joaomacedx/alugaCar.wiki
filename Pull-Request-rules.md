# **Types of Pull Request**

  - _Pull requests will only be approved upon development of test cases related to the feature, I recommend using Test Driven Development methodology to ensure cohesion and quality in the development cycle._

## **1. 🐞 fix**

Fixes a system issue.

## **2. ✨ feat**

Adds new functionality to the system.

## **3. ⚡ perf**

Change to optimize system performance.

---

## **🔖 Other Supported Types**

### **4. 📦 build**

Changes that affect the system build process, such as adding libraries and dependencies, version changes, etc.

*Example:* add/remove/update npm; changes in NUGET;

### **5. 💚 chore**

Code quality of life changes. It does not affect the system itself, but the quality of development. This can happen via the addition of linter, prettier, automation tools, etc.

*Example:* Change in lint rules; add prettier; add more file extensions to .gitignore; add swagger; add storybook; etc

### **6. ♾️ ci**

Changes related to the Continuos Integration (CI) flow.

*Example:* Circle, Travis, BrowserStack, etc.

### **7. 📚 docs**

Adds documentation to the code base.

Example: Documentation of a function; inner source documentation; changes to the project's README;

### **8. ♻ refactor**

Maintenance of the code base that does not change the behavior of the system.

*Example*: Rewriting part of the code to improve readability; apply a code review;

### **9. ↩ revert**

Reverts a system change.

*Example*: Cherry-pick reverting system to a previous version

### **10. 🎨style**

CODE STYLE changes that do not generate any system changes (such as adding or deleting spaces and blank lines, line breaks). They are applied in general by rules of LINTER or Prettier code automatically, or change in the naming pattern of the team, etc.

*Example*: Change the style-guide; change lint convention and apply in code; fix indentations; remove white spaces; remove comments;

### **11. 🎯 test**

Changing test codes.

*Example*: Creation of unit and integration tests;

### **12. 🚧 WIP**

Code in progress. should be avoided when possible.

### **13. 🌐 Intl**

Internationalization and localization changes, such as adding support for a new language, or changes to existing dictionaries.

*Example*: Change in localization records of a language; creation of a new translation dictionary; deletion of no longer used records;

- -

## **❗ BREAKING CHANGE**

Breaking Chances are versioning related changes. Unlike types, a BREAKING CHANGE is a modifier added to the pull request's type. It must be used whenever a change generates incompatibility with a previous version, whatever its origin.

As a modifier, it can appear in both the header and the footer. It should appear in both as:

- Emoji `❗` before the default emoji of the type;
- exclamation point after the type/scope pair;
- Footer explaining the incompatibility, following the pattern: `❗ BREAKING CHANGES: <description>`

*Example:*

```
❗✨feat(api/user)!: Changes User GET endpoint return contract

- Adds the fields: "email", "user_type"
- Removes the field: "is_read_only"
- Renames the "creation_timestamp" field to "creation_date" for standardization

❗ BREAKING CHANGES: change in the contract can lead to breaking logic based on it.