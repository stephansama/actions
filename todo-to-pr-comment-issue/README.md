# 📝 todo-to-pr-comment-issue

<!-- BADGE start -->

<!-- BADGE end -->

[![🧪 Test todo-to-pr-comment-issue](https://github.com/stephansama/actions/actions/workflows/test-todo-to-pr-comment-issue.yml/badge.svg)](https://github.com/stephansama/actions/actions/workflows/test-todo-to-pr-comment-issue.yml)

A GitHub Action that finds TODO-style comments added in a pull request. It lists them in a single PR comment, and once the changes are merged it opens a GitHub issue for each one, so nothing left for later gets forgotten.

---

## ✨ Features

- Scans only the lines a pull request adds, not the whole codebase
- Posts one PR comment with a table of every TODO found and updates it on each push instead of adding new comments
- Creates a labelled (`todo`) issue for each TODO when the changes land on your default branch, with a link to the exact line
- Detects `//`, `/*` and `#` comments, with a configurable keyword list
- Skips removed files, minified files (`*.min.js`, `*.min.ts`, ...) and build output (`dist/`, `build/`, `.next/`)

---

## 🚀 Usage

Run the action on both `pull_request` (to comment) and `push` to your default branch (to create issues). It needs permission to write issues and pull requests.

[example-todo-to-pr-comment-issue.yml](../.github/workflows/examples/example-todo-to-pr-comment-issue.yml)

```yaml
name: todo-to-pr-comment-issue example
on:
  pull_request:
  push:
    branches: [main]
permissions:
  issues: write
  pull-requests: write
jobs:
  example:
    runs-on: ubuntu-latest
    steps:
      - uses: stephansama/actions/todo-to-pr-comment-issue@v1
        with:
          github_token: ${{secrets.GITHUB_TOKEN}}
```

---

## 🌱 What It Does

- **On `pull_request`:** reads the PR's changed files, collects every added line that matches a keyword, and creates or updates the PR comment identified by `comment_marker`. If nothing is found, the comment says so.
- **On `push`:** compares the pushed commit with the previous one and opens an issue for each new TODO. Set `create_issues: false` to only log how many were found. The first push to a branch has no previous commit to compare, so it is skipped.
- Any other event logs a warning and does nothing.

A comment such as `// FIXME: handle empty input` is reported with the keyword `FIXME` and the description `handle empty input`.

---

<!-- ACTION start -->

### 🧰 Inputs

| 🏷️ Name        | Required | ⚙️ Default                                           | 📝 Description                                                                    |
| -------------- | -------- | ---------------------------------------------------- | --------------------------------------------------------------------------------- |
| github_token   | yes      |                                                      | GitHub token for API calls                                                        |
| keywords       | no       | `TODO,FIXME,FIX,BUG,HACK,WARN,WARNING,XXX,PERF,TEST` | Comma-separated list of TODO-style keywords to detect                             |
| comment_marker | no       | `<!-- todo-to-pr-comment-issue -->`                  | HTML comment used to find and update the existing PR comment (idempotency anchor) |
| create_issues  | no       | `true`                                               | Whether to create GitHub issues for TODOs on merge                                |

<!-- ACTION end -->
