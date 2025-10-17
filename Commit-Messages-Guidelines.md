We have a very specific format of how the commit messages are to be structured shown below.

```
<type>(<optional scope>): <description>

[optional body]
```

## Types

The following are the ONLY allowed `<type>`

| Type | Description |
|------|--------------|
| feat | a new feature is introduced with the changes |
| fix | a bug fix has occurred |
| chore | changes that do not relate to a fix or feature and don't modify src or test files (for example updating dependencies) |
| refactor | refactored code that neither fixes a bug nor adds a feature |
| docs | updates to documentation such as a the README or other markdown files |
| style | changes that do not affect the meaning of the code, likely related to code formatting such as white-space, missing semi-colons, and so on. |
| test | including new or correcting previous tests |
| perf | performance improvements |
| revert | reverts a previous commit |

## Commit Scopes

### File Scopes
- name-of-the-file

### UI/Styling Scopes
- ui
- styles
- layout

### Configuration Scopes
- config
- deps
- build

### Documentation Scopes
- readme
- docs
- comments

---

## Commit Message Examples

### File Scopes
- feat(name-of-the-file): add new feature to file
- fix(name-of-the-file): fix bug in file

### UI/Styling Scopes
- feat(ui): add interactive drag-and-drop for canvas points
- fix(styles): correct button hover color in dark mode

### Configuration Scopes
- feat(config): enable environment-based API keys
- fix(config): handle missing environment variable

### Documentation Scopes
- docs(readme): update project overview
- refactor(comments): clean up code comments

## Optional Body

Optional Body should elaborate on the following:

1. What changes have been made?
2. Why have the changes been made?
3. What is the effect of the changes made?
