# Random Expert server repository

## Code style.

Use 4-space indent in python files.
Use 2-space indent in json files.
Define functions and methods argument types explicitly.

## Version control system

We use [gitflow workflow](https://ru.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

### Commit message format

```text
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### Type

Must be one of the following:

* build: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
* ci: Changes to our CI configuration files and scripts (example scopes: Circle, BrowserStack, SauceLabs)
* docs: Documentation only changes
* feat: A new feature
* fix: A bug fix
* perf: A code change that improves performance
* refactor: A code change that neither fixes a bug nor adds a feature
* style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* test: Adding missing tests or correcting existing tests

### Scope

The following is the list of supported scopes:

* config
* ldf
* template
* schemas
* core
* processing
* services
* logs-reading
* utils
* tests
* tools