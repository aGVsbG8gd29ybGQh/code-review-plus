# Code Review Plus - Intelligent Code Review Assistant

<div align="center">

![Plugin Icon](images/pluginIcon.svg)

**Dedicated to making code reviews easier**

An IntelliJ IDEA plugin that helps you review code efficiently with session management, incremental review, AI-powered review, automated rules, and a comment system

[![Version](https://img.shields.io/badge/version-2026.5.7-blue.svg)](https://plugins.jetbrains.com/plugin/29361-code-review-plus)
[![IDEA Version](https://img.shields.io/badge/IDEA-2025.2+-orange.svg)](https://www.jetbrains.com/idea/)

</div>

---

## Table of Contents

- [Why Code Review Plus](#why-code-review-plus)
- [Core Features](#core-features)
- [Free & Paid](#free--paid)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [User Guide](#user-guide)
- [Auto Review Rules [Premium]](#auto-review-rules-premium)
- [AI Review [Premium]](#ai-review-premium)
- [AI Auto-Fix [Premium]](#ai-auto-fix-premium)
- [Report Export & Import](#report-export--import)
- [Plugin Settings](#plugin-settings)
- [Best Practices](#best-practices)
- [FAQ](#faq)
- [License & Feedback](#license--feedback)

---

## Why Code Review Plus

Common pain points during code reviews:

- **Interrupted mid-review** — you come back and can't remember what you've already checked
- **New commits on the branch** — unsure if your previous review still holds, so you start over
- **Issues found but lost in follow-up** — tracked in scattered notes, fixed or not remains unclear
- **Noise from trivial changes** — import reordering, formatting, blank lines mixed with real logic, forcing you to verify each one manually

Code Review Plus addresses these from four directions:

**Automated review — filter noise, surface deep issues**: Auto review rules skip import adjustments, whitespace changes, and other noise in one click. AI Review runs three expert agents in parallel to automatically detect coding defects, security vulnerabilities, and database risks — issues that would otherwise take hours to find manually.

**Persistent progress — no interruptions, no omissions**: Every code block's review status is saved locally and restored instantly after IDEA restarts. Whether you review in batches or step away mid-session, you always know exactly where you left off.

**Incremental updates — pinpoint what actually changed**: When new commits land on the branch, click refresh. The system identifies which code truly changed — already-reviewed blocks keep their status, only new and modified code needs another look. No starting over.

**Trackable comments — no issue slips through**: Each comment carries a Pending / No Action Needed / Resolved status and persists through branch updates. Export a report and the developer works through every comment one by one, closing the review loop completely.

### Who Should Use This

**Developers**: Self-review before submitting. Use auto review to strip format noise and AI Review to catch security risks and coding issues before delivery — fix problems before reviewers even see them, eliminating unnecessary back-and-forth.

**Reviewers**: Let AI and auto rules do the first pass — common issues are flagged automatically. You focus only on the code that truly requires judgment. Review time drops significantly. Progress is always saved, comments are trackable, and a one-click report export completes the collaboration loop.

---

## Core Features

### Session Management

Select a review branch and a base branch to create a review session. The plugin calculates all differences between the two branches, listing changed files and code blocks.

- Session data is automatically saved locally and restored after IDEA restarts
- Multiple review sessions can be managed simultaneously within the same project
- Review data is isolated between different projects
- Projects checked out with `git worktree` are supported: when `.git` is a file pointing at the worktree's gitdir, the project is still recognized as a Git repository; starting a review from a linked worktree defaults the source branch to the branch checked out in that worktree
- Rename a session at any time: right-click it in the list, or click the session name above the branch info in the statistics panel. A cancelled, empty, or unchanged input is not submitted

### Status Tracking

Mark a review status for each code change block (Diff Block):


| Icon | Status | Meaning | Use Case |
|:----:|--------|---------|----------|
| <img src="images/gutterCheckBoxSelected_gray_1.svg" width="16" height="16"> | Unreviewed | Not yet processed | Default status, awaiting review |
| <img src="images/gutterCheckBoxSelected_green.svg" width="16" height="16"> | Passed | Code looks good | Confirmed as expected |
| <img src="images/warning.svg" width="16" height="16"> | Issues | Needs attention | Found issues or needs discussion |
| <img src="images/lightning_green.svg" width="16" height="16"> | Auto Passed | Code looks good | Confirmed by auto review rules |
| <img src="images/lightning_orange.svg" width="16" height="16"> | Auto Issues | Needs attention | Flagged by auto review rules |

The first three statuses are set manually: click the icon next to the line number in the Diff view to cycle through them (Unreviewed → Passed → Issues → Unreviewed). The last two are set by auto review rules and cannot be changed manually. Block-level statuses are automatically aggregated to the file level, giving you an at-a-glance view of each file's overall review status.

### Incremental Review

After new commits on the branch, click the refresh button. The system recalculates differences and intelligently matches them against the previous review state:


| Scenario | Behavior |
|----------|----------|
| Code unchanged | Preserves previous review status and comments |
| Code modified | Resets to Unreviewed, comments become floating |
| New code | Marked as Unreviewed |
| Deleted code | Automatically cleaned up |

This means you don't have to start over — just continue reviewing the changed parts.

Newly added Java/Kotlin source files can be automatically split into multiple DiffBlocks by method, constructor, and inner class — each method becomes an independent review unit. Similarly, pure-addition hunks in modified files (left side has no changes) can also be split by method closure boundaries, enabled by the same setting. Enable this in Settings.

When the local review branch has new commits, the plugin can auto-refresh the session without requiring a manual button click. Enable this in Settings as well.

### Comment System

Add text comments to code in the Diff view to record issues and improvement suggestions.

**Comment numbering**: Each comment is automatically assigned a unique sequential number (e.g., C1, C2, C3) within a session. Comment numbers are displayed in the Comment List, gutter icon tooltips, and exported reports for easy reference and communication. Tree view nodes now show the comment number directly instead of the name.

**Comment priority**: Each comment can be assigned a priority level, helping developers distinguish must-fix critical issues from optional suggestions. Priority icons are shown in both the comment list and code gutter for quick visual identification of comment severity.

| Icon | Priority | Meaning |
|:----:|----------|---------|
| <img src="images/comment_mandatory.svg" width="16" height="16"> | Mandatory | Affects service stability or data integrity — must be fixed before release |
| <img src="images/comment_recommended.svg" width="16" height="16"> | Recommended | May affect service in edge cases — recommended to fix before release |
| <img src="images/comment_advisory.svg" width="16" height="16"> | Advisory | Code style or best-practice suggestion — no stability impact, address at your discretion |

Priority can be set when adding a comment and changed afterward. Issues submitted by AI Review are automatically assigned a priority based on their severity.

**Comment statuses**:


| Icon | Status | Meaning |
|:----:|--------|---------|
| <img src="images/comment_orange.svg" width="16" height="16"> | Pending | Issue that needs the developer's attention |
| <img src="images/comment_light_green.svg" width="16" height="16"> | No Action Needed | Confirmed no changes required |
| <img src="images/comment_green.svg" width="16" height="16"> | Resolved | Issue has been fixed |

**Floating comments**: When a comment's associated code block changes after a branch update, the comment is preserved but marked as "floating". You can still view the original code as it was when the comment was created.

**Comment icons in source editors**: With "Show comment icons in source editors" enabled and the current branch matching the review session, the plugin shows the session's comment icons in the gutter of source files. Click an icon to open the comment details; right-click to mark status, delete, or sync. Icons are mapped between the session snapshot and the current document, so dirty files, unsaved edits, and session refreshes keep them on the right line; they are hidden when the branch does not match or the comment's anchor line has been deleted. Off by default.

### Remote MR/PR Review [GitLab & GitHub]

Turn an existing GitLab Merge Request or GitHub Pull Request into a local review session, then sync comments back to the remote — closing the review loop end to end.

**Create a session from a remote MR/PR**: Click **+** in the toolbar → `From Remote MR/PR...`, pick a Git remote → browse and select one open MR/PR → the plugin fetches the branches, computes the diff, and creates a session bound to the remote. The session records remote metadata (MR/PR number, project, URL) and stays linked to it.

**Pull remote comments**: On session creation and on refresh, the plugin automatically pulls the MR/PR's inline comments, maps them to local DiffBlocks by file + line, and shows the remote author (`@author`). Comments that don't match any block become floating comments. Pull is deduplicated by remote comment ID, so no duplicates are created.

**Sync comments to the remote**: New local comments can be uploaded to the remote MR/PR with one click:

- **Sync all**: Toolbar **Export / Sync** dropdown → `Sync Comments...` — pulls the latest remote comments first, then uploads local ones not yet synced
- **Sync single**: Click the sync button in the comment list or comment detail to upload that comment as an inline comment
- **Delete linkage**: When deleting a local comment, optionally check "sync delete remote comment" to remove the remote one too

Line numbers are recomputed against the refreshed diff on upload; floating comments (whose block has disappeared) are skipped. Remote comment IDs keep the sync idempotent, so repeated operations never create duplicates.

**Platform support**: GitLab (gitlab.com and self-hosted) and GitHub (github.com). Connections and tokens are configured in `Settings` → `Tools` → `Code Review Plus` → `Remote Platform`, with fine-grained token support; tokens are stored securely in IDEA PasswordSafe.

### Auto Review [Premium]

Automatically mark code block statuses based on predefined rules. For example:

- A code block with only whitespace changes → automatically marked as "Passed"
- A new `import *` statement added → automatically marked as "Issues"
- Hardcoded secrets detected → automatically marked as "Issues"

Auto review helps you skip trivial changes and focus on code that truly needs attention. Rules can be freely enabled and disabled in settings.

### AI Review [Premium]

Powered by **AI CLI + MCP Server / Skill** architecture, AI Review lets AI autonomously perform code review. The plugin launches a local HTTP API Server, and AI CLI subprocesses connect via MCP tool calls or Skill invocations to retrieve diff content, read source files, and submit findings — no human intervention required.

Three expert agents run in parallel, covering different dimensions:

- **Code Quality Review Expert**: Detects null pointer risks, resource leaks, swallowed exceptions, concurrency hazards, missing enum fallbacks, serialization compatibility, logging anti-patterns, and more
- **Security & Stability Review Expert**: Detects missing XSS/CSRF protection, SQL/command/path traversal/XXE/SSRF injection, auth bypass, privilege escalation, hardcoded secrets, sensitive data exposure, and more
- **Database Review Expert**: Detects N+1 queries, large table queries without pagination, leading-wildcard LIKE, function calls on indexed columns, unconditional full-table updates/deletes, oversized IN lists, and more

AI Review supports **full session review** (all unreviewed blocks) and **partial review** (right-click selected files). Progress is streamed in real time to an output dialog with one tab per expert.

Advantages of using AI Review within the plugin:
1. Building on auto review — a large portion of diffs have already been marked as auto-passed. When the AI retrieves content, these blocks are excluded, reducing the volume of code the AI needs to process.
2. Comments created before AI Review starts are passed to the AI. The AI uses this information to avoid re-flagging already-discovered issues while helping surface additional problems.
3. After review, the AI submits its findings. This makes review artifact management straightforward and provides data support for future re-reviews.

AI Review supports **Claude Code CLI** (Anthropic), **Codex CLI** (OpenAI), and **OpenCode V2** (the `opencode` CLI) — switch freely in settings, or mix and match for review vs. fix. AI agents communicate with the plugin via CLI Skills or the MCP protocol (OpenCode uses MCP only). A countdown timer in the output panel shows real-time remaining review time. The review tree distinguishes folder types (module roots, source roots, test source roots) with their own icons for a clearer directory structure.

> **Prerequisites**: Install and configure the CLI tool of your choice. See the [AI Review](#ai-review-premium) section for details.

### Report Export & Import

Export review results as an HTML report containing review progress, code diffs, and all comments. The report can be sent to the branch developer, who can import it directly into their own IDEA to view the reviewer's comments and fix issues one by one.

Recommended collaboration workflow: **Reviewer flags issues → Exports report → Developer imports report → Reviews comments and fixes → Notifies reviewer to confirm**, forming a closed-loop review process.

---

## Free & Paid

Code Review Plus uses a Freemium model: **Auto Review and AI Review require a license**. All other features (session management, status tracking, incremental review, comment system, remote MR/PR review, report export & import, etc.) are free to use.

Our commitment: **existing free features will always remain free, with no license restrictions added in the future**. You can use them with confidence.

Premium features come with a 30-day trial period automatically activated upon installation from JetBrains Marketplace. After the trial expires, you can purchase a license on the Marketplace to continue using them. If you'd like an extended trial period, please contact us by email with your reason, and we'll consider providing a free license.

---

## Installation

### System Requirements

- IntelliJ IDEA 2025.2 or later (Community and Ultimate editions supported)
- Git plugin (built into IDEA, no separate installation needed)
- OS: Windows / macOS / Linux

### Install from JetBrains Marketplace (Recommended)

1. Open IDEA, go to `Settings` → `Plugins`
2. Select the `Marketplace` tab
3. Search for **Code Review Plus**
4. Click `Install`, then restart IDEA

We recommend always installing through the Marketplace and keeping the plugin up to date. The Marketplace will automatically notify you of updates, ensuring you're using the most stable version.

### Manual Installation

1. Download the plugin `.zip` file
2. Open IDEA, go to `Settings` → `Plugins`
3. Click the gear icon → `Install Plugin from Disk...`
4. Select the downloaded `.zip` file, then restart IDEA

### About Version Downgrading

**Do not downgrade to an older version.** The plugin's database schema evolves with each version upgrade. Downgrading may cause the plugin to fail to start and result in unrecoverable data corruption and loss of review data. If you encounter issues with the current version, please contact us through the feedback channels instead of downgrading.

---

## Quick Start

### 1. Open the Tool Window

After installation, find the **Code Review Plus** icon in IDEA's left sidebar and click it.

You can also open it via the menu: `View` → `Tool Windows` → `Code Review Plus`.

### 2. Create a Review Session

Open the session creation dialog using any of the following methods:

1. **Tool Window**: Click the **+** button in the toolbar → `New Session...`
2. **Menu Bar**: `Tools` → `Code Review Plus` → `Start Review...` (shortcut `Ctrl+Shift+R` / macOS `Cmd+Shift+R`)
3. **Project Context Menu**: `Code Review Plus` → `Start Review...`

In the dialog, select:

- **Review Branch**: The feature branch you want to review
- **Base Branch**: The comparison baseline, typically `master`

Click OK, and the plugin will calculate all differences between the two branches.

**Note**:

- The review branch must contain all commits from the base branch
- If there are uncommitted or unpushed local changes, a warning will be shown but it won't prevent session creation

**Create a session from a remote MR/PR**: Click **+** in the toolbar → `From Remote MR/PR...`, select a Git remote, and pick an open MR/PR to create a session from the remote (see [Remote MR/PR Review](#remote-mrpr-review-gitlab--github)).

### 3. Review Code Blocks

Double-click a file in the file list to open the Diff view. Click the status icon next to the line number to mark each code block:

- Click once: Unreviewed → Passed
- Click again: Passed → Issues
- Click again: Issues → Unreviewed

### 4. Add Comments (Optional)

Right-click in the Diff view and select `Add Comment` to write a comment on the code. Comments are linked to the corresponding code block for easy tracking.

### 5. Refresh Session

When there are new commits on the review branch, click the refresh button in the toolbar. Previously reviewed code blocks will retain their status — you only need to focus on new or modified parts.

### 6. Export Report (Optional)

After completing the review, click the export button in the toolbar to save the review results as an HTML report.

---

## User Guide

### Toolbar


| Button | Function | Description |
|--------|----------|-------------|
| <img src="images/add.svg" width="16" height="16"> | New Session | Create a new review session, import from a report, or create from a remote MR/PR |
| <img src="images/refresh.svg" width="16" height="16"> | Refresh | Incrementally update the current session's diff data |
| <img src="images/Vcs.Branch" width="16" height="16"> | Switch to Review Branch | Check out the session's review branch locally, enabling you to view code and run AI Fix on the correct branch |
| <img src="images/delete.svg" width="16" height="16"> | Delete Session | Delete the current session and all associated data |
| <img src="images/run.svg" width="16" height="16"> | Review Actions | Dropdown menu grouping Auto Review, AI Review, and AI Fix; tooltip shows the current reason when unavailable |
| <img src="images/run.svg" width="16" height="16"> | Auto Review | Run predefined auto review rules on the current session (fast, rule-based) |
| <img src="images/run.svg" width="16" height="16"> | AI Review | Start AI review — Claude Code CLI / Codex CLI / OpenCode V2 reviews all unreviewed blocks autonomously [Premium] |
| <img src="images/show.svg" width="16" height="16"> | Switch View | Toggle between Diff Block List and Comment List |
| <img src="images/filter.svg" width="16" height="16"> | Filter | Filter files by review status or change type |
| <img src="images/export.svg" width="16" height="16"> | Export / Sync | Dropdown: export review results as an HTML report, or sync comments to the remote MR/PR |
| <img src="images/close.svg" width="16" height="16"> | Close Session | Close the current session but preserve data for later |

### Session Search

A search box above the session list filters sessions by **session name**, **review branch**, or **base branch**:

- Case-insensitive substring matching, debounced at 300 ms; `Ctrl/Cmd + F` focuses the box
- A `matched/total` counter is shown on the right; projects with no matches are hidden entirely and the remaining project nodes expand automatically

### Filtering

In **Diff Block List** view, filter by review status: All / Unreviewed / Passed / Issues.

In **Comment List** view, filter by comment status: Pending / No Action Needed / Resolved, or by change type.

### Session Detail Search

The search box above the session detail view matches **file paths**, **comment text**, and **code content** (lowest priority; only in the Diff Block List view).

- Code search looks only at the new side of the session's files. A query shorter than 3 characters after trimming does not trigger it; hits are computed in the background, can be cancelled, and may be marked as partial results.
- The current branch must match the session's review branch. When the workspace commit equals the session snapshot and the file has no local edits, only matching Diff Blocks are shown; otherwise the hit degrades to file-level (the whole file's diff is shown instead of hiding it).
- When you open a matched file or block, every hit is highlighted on the right side of the diff with the same colors as Find in File (up to 1000 hits per file).
- The counter next to the search box explains why code search is unavailable, whether it is still running, whether the result is partial, and whether it fell back to file-level.

### Statistics Panel

The bottom of the tool window displays real-time review progress:

```
Review Progress: 45/120 blocks (37.5%)
  Passed: 40    Issues: 5    Unreviewed: 75
```

Completion formula: (Passed + Issues) / Total × 100%

The top of the statistics panel shows the **current session name** above the **branch info** (`review branch → base branch`). Clicking the session name (with an edit icon; it turns into a link color on hover) opens an input dialog to rename the session — equivalent to right-clicking it in the session list.

The statistics panel features a progress bar with dynamic colors, native IDEA icons, and a hover popup for full statistics when the tool window is narrow.

### Comment Management

**Add a comment**: Right-click in the Diff view → `Add Comment`. Supports selecting multiple lines as the comment range. Maximum 500 characters per comment. Each comment is automatically assigned a number.

**View comments**: Click the comment icon in the Diff view's gutter area to view a single comment's details, or switch to the Comment List view for a consolidated view.

**Search comments**: In the Comment List view's search box, three search modes are supported: enter a comment number (e.g., C1) for exact match, search by file name or path, or search by comment content keywords. Results are a union of all matching modes.

**Status transitions**: Pending → No Action Needed / Resolved. Change status in the comment panel or comment list.

**Batch operations**: In the Comment List view, select multiple comments and right-click to update statuses or delete in bulk.

**Navigate to code**: Double-click a comment in the Comment List to jump to the corresponding location in the Diff view.

**Sync comments**: In remote sessions (GitLab MR / GitHub PR), sync all comments to the remote from the toolbar "Export / Sync" dropdown, or sync a single comment from the comment list / detail (see [Remote MR/PR Review](#remote-mrpr-review-gitlab--github)).

---

## Auto Review Rules [Premium]

Auto review uses predefined rules to batch-mark code block statuses, reducing manual effort. You can click the "Auto Review" button in the toolbar to run on all files, or right-click selected files in the file list to run a partial auto review on specific files only.

### Rule Overview

Rules are grouped into seven categories and shown as a category tree in the settings panel.

| Category | Rule | Description | Default |
|---|---|---|---|
| **Security** | Hardcoded Secret Detection | Password assignments, API keys, tokens (incl. bare `token`), private-key PEM literals; known key formats (AWS/GitHub/Google/Slack/Stripe/JWT) and credentials embedded in connection strings | On |
|  | Prohibit Wildcard Imports (import *) | New `import xxx.*` statements | On |
| **Code Defect** | Concurrency Bug Detection | Shared mutable state in Spring singleton beans (static and instance fields; instance fields exempt under prototype/request/session scopes) | On |
|  | Conditional Null Dereference Detection | Potential null dereference along conditional paths | On |
|  | Precision Trap Detection | Floating-point equality, `BigDecimal` misuse (incl. `new BigDecimal(double, MathContext)`), int multiplication overflow into long, Long fields returned to the frontend without a serialization annotation | On |
|  | Loop Database Query Detection (N+1) | Database calls issued inside loops (`JdbcTemplate` / `EntityManager` / `SqlSession` / `MongoTemplate`, `@Mapper`, Stream and method-reference bounds) | On |
|  | Database Query Condition Degradation Detection | IN conditions without null/empty checks, and Wrapper / Example conditions that are all conditional and may degrade to a full table scan or full-table write; covers MyBatis-Plus, tk.mybatis Example, annotation SQL and Mapper XML | **Off** |
| **Code Quality** | Debug Code Leftover | `System.out`, `printStackTrace`, bare Kotlin `println` | On |
|  | TODO / FIXME Comments | Newly added TODO / FIXME comments | On |
|  | Unused Method/Constant Detection | Dead methods, constants, and `private final` fields | **Off** |
| **Spring Framework** | Spring Circular Dependency Detection | Circular constructor dependencies between beans; edges via `@Import` / `@Bean` / deferred lookup (`ObjectProvider`, `@Lookup`, `getBean(X.class)`) | On |
|  | Spring Injection Issue Detection | Injection style and field visibility | On |
|  | `@Transactional` Misuse Detection | Self-invocation bypass (incl. class-level annotations and inheritance chains), rollback configuration, writes inside `readOnly` | On |
| **Redis** | Redis Cache Breakdown Detection | Hot keys without mutex or null-value caching (a lock must still be held; released locks no longer count as locked) | On |
|  | Redis Missing TTL Detection | `set` calls without an expiry (Spring Data Redis / Jedis / Redisson; Hash-style APIs without TTL overloads are excluded) | On |
|  | Redis Dangerous Command Detection | Blocking, destructive or administrative commands such as `KEYS` / `FLUSHALL` / `CONFIG` / `MONITOR` (destructive ones reported as mandatory) | On |
| **IDE Inspections** | IDE Error Inspection | Runs all IDEA inspections (incl. third-party), error level | On |
|  | IDE Warning Inspection | Same, warning level | **Off** |
|  | IDE Weak Warning Inspection | Same, weak-warning level | **Off** |
| **Auto Pass** | Import Statement Changes | Block contains only `import` additions or removals | On |
|  | Blank Line / Whitespace Changes | Only whitespace, indentation, or blank-line changes | On |
|  | Comment Changes | Only comment additions, removals, or edits | On |
|  | API Doc Annotation Changes | Only Swagger 2.x / OpenAPI 3.0 annotation changes | On |
|  | Spring Injection Field Changes | Only `@Autowired` / `@Resource` / `@Inject` field changes | On |
|  | Rename Only | File renamed or moved with no content change | On |
|  | Document and Test Files | Changes in document files and test directories such as `src/test/` | On |

> Rules marked **Off** are disabled by default and must be enabled in the settings panel.
>
> Note: `LOOP_DB_QUERY` (Loop Database Query Detection) is now on by default as of this release, but this **only affects fresh installs** — the enabled-rules list is persisted configuration, so existing users keep their current on/off state after upgrading.
>
> Note: `DB_CONDITION_DEGRADATION` (Database Query Condition Degradation Detection) is experimental and off by default; dynamic-condition queries are widespread in existing projects, so its false-positive surface needs real-world corpus validation before considering it for the default set.

Full detection scope, false-positive exclusions and rule IDs: [Auto Review Rule List](docs/architecture/autoreview/规则清单.md).

---

### Rule Configuration

Go to `Settings` → `Tools` → `Code Review Plus`, in the Auto Review Settings panel:

- **Global toggle**: Enable/disable the entire auto review feature
- **Categorized tree view**: Rules are grouped by Security / Code Defect / Code Quality / Spring Framework / Redis / IDE Inspections / Auto Pass — toggle each rule with a checkbox
- **Search and filter**: Search by rule name, filter by programming language, or enable/disable all rules at once

### Execution Logic

- Issue rules are executed before pass rules
- Manually marked code blocks are not overridden by auto rules

---

## AI Review [Premium]

AI Review uses AI CLI combined with the plugin's embedded **MCP Server** to perform fully autonomous code review. Three expert agents run in parallel across the code quality, security, and database dimensions, automatically surfacing deep issues that are easy to miss manually.

**Claude Code CLI** (Anthropic), **Codex CLI** (OpenAI), and **OpenCode V2** (the `opencode` CLI) are all supported as AI engines — configure the one that matches your setup, and choose review vs. fix engines independently.

### Prerequisites

Install and configure the CLI tool of your choice:

**Using Claude Code CLI (default)**

Follow the [official Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/getting-started) to install and log in, then verify in a terminal:
```bash
claude --version   # confirms the command is found
claude -p "hi"     # confirms login is valid; should return a normal response
```

**Using Codex CLI**

Follow the [Codex CLI documentation](https://github.com/openai/codex) to install, and ensure `OPENAI_API_KEY` is set in your environment:
```bash
codex --version    # confirms the command is found
```

**Using OpenCode V2**

Install **V2** (V1 is not supported) from the [OpenCode documentation](https://opencode.ai/docs/), then log in to your model provider:
```bash
opencode --version              # should print opencode v2.x.x
opencode auth login             # log in to the provider (e.g. opencode-go)
opencode models                 # confirm the provider/model you plan to use is listed
```

OpenCode settings:
- **Start Command**: defaults to `opencode`. If `opencode` is not on IDEA's `PATH`, enter the absolute path to the binary. Windows Desktop users can point to the bundled sidecar: `%LOCALAPPDATA%\Programs\@opencodedesktop\resources\opencode-cli.exe` (same version as the CLI).
- **Model (required)**: `provider/model`, optionally `provider/model#variant` (e.g. `opencode-go/deepseek-v4.1-flash`). There is no "use default model" switch; an empty model or a model missing from `opencode models` blocks startup with an actionable error.
- OpenCode talks to the plugin over **MCP only**; if the global interaction mode is Skill, the plugin falls back to MCP and tells you once.
- The project-root `AGENTS.md` is loaded for review / fix. The plugin does not modify your `~/.config/opencode` or the project `opencode.json`.
- Sessions may be written to your OpenCode database (the plugin does not isolate the database); clean them up in OpenCode if this matters to you.

**Verify connectivity from plugin settings**

Go to `Settings → Tools → Code Review Plus → AI Settings`, then click the **Validate / Test** button next to the relevant "Start Command" field. The plugin will run a version check to confirm the binary is reachable.

If the command works in terminal but validation fails, IDEA's `PATH` likely differs from your shell's. Set the "Start Command" to the full binary path (e.g., `/usr/local/bin/claude`).

**Valid Premium license**

AI Review is a premium feature and requires a valid Code Review Plus Premium license.

**⚠️ Data Security Notice**

AI Review sends your code's diff content to the model provider behind the AI engine you selected (Claude Code, Codex, or OpenCode). **Before using this feature, ensure it complies with your organization's data security policies**, including but not limited to: code confidentiality agreements and data transfer restrictions. If in doubt, consult your internal security team or legal department first.

### How It Works

```
IDEA Plugin
  │
  ├─ Starts HTTP API Server (localhost:random port)
  │    └─ Provides 3 endpoints: start_review / get_review_blocks / submit_problem
  │
  └─ Starts 3 AI CLI subprocesses in parallel (Claude Code CLI / Codex CLI / OpenCode V2, per settings)
       │
       ├─ [Communication] MCP tool calls or Skill invocations (Claude / Codex support both; OpenCode is MCP-only)
       │
       ├─ Code Quality Review Expert Agent
       ├─ Security & Stability Review Expert Agent
       └─ Database Review Expert Agent
            │
            └─ Each agent calls API endpoints:
                 1. start-review → get the file manifest
                 2. get-review-blocks → get diff content & semantic summaries
                 3. Read/Grep source files → verify findings
                 4. submit-problem → submit confirmed issues
```

Issues found by each agent are automatically committed to the plugin database and trigger a UI refresh. Problem blocks are marked with "Auto Issues" status.

> OpenCode uses a slightly different process model: each review batch starts a private `opencode serve` bound to `127.0.0.1` only (random port + random password), and the three experts reuse it through `opencode run --server`. The plugin waits for the MCP connection to become ready before starting any expert, so the first sessions always see the tools. OpenCode exposes the MCP tools with a `crp_` prefix (e.g. `crp_crp-start-review`); the plugin rewrites the prompts accordingly.

### Review Snapshot & Workspace

AI Review pins the snapshot commit recorded when the session was created: the current branch must match, and `HEAD` must equal the session's `sourceCommit`. If the branch has moved on, the plugin asks you to refresh the session or switch back to the snapshot commit instead of silently reviewing different code.

Uncommitted edits no longer block a review: reviewed files are marked as having uncommitted changes, and the AI reads them from the snapshot with read-only git commands. Clients without shell / git access skip those files and list them in the result. Snapshot, Node.js, unreviewed-block and CLI validation all run in the background, so starting a review never freezes the IDE.

### Usage

#### Full AI Review

Click the **AI Review** button in the toolbar to review all unreviewed code blocks in the current session.

#### Partial AI Review

Right-click one or more file nodes in the file tree and select **AI Review Selected Files** to review only those files.

#### Real-Time Output

Once review starts, a live output dialog appears with three expert tabs (Code Quality, Security & Stability, Database) plus a **Summary** tab. The expert tabs stream each agent's log, with tool calls shown in a compact format (`● start_review()`, `● submit_problem()`); Summary reports the overall result and reason, total duration, and each expert's duration / exit code / output size / dropped lines, MCP tool calls and successful submissions, and provider-reported tokens / cost (`-` when not reported). Every run also writes one `AI_REVIEW_SUMMARY` line to the IDE log for easy copying into a report.

If the dialog is minimized, a notification with a "View Output" action lets you reopen it at any time.

### What Gets Reviewed

AI Review only processes **UNREVIEWED** blocks. Blocks already marked as Passed or Issues are skipped. Use the status filter before starting to confirm which blocks are unreviewed.

### Configuration

Go to `Settings → Tools → Code Review Plus → AI Settings` for global configuration:

**AI Engine Selection**

| Setting | Description | Default |
|---------|-------------|---------|
| Review Engine | CLI tool for AI Review: Claude Code CLI / Codex CLI / OpenCode V2 | Claude Code CLI |
| Fix Engine | CLI tool for AI Auto-Fix: can be set independently from the review engine | Claude Code CLI |

**Claude Code CLI Settings**

| Setting | Description | Default |
|---------|-------------|---------|
| Start Command | Path to the `claude` binary; use full path if it isn't in PATH | `claude` |
| Model | Claude model to use (e.g. `claude-opus-4-5`); leave blank for CLI default | Blank (CLI default) |

**Codex CLI Settings**

| Setting | Description | Default |
|---------|-------------|---------|
| Start Command | Path to the `codex` binary; use full path if it isn't in PATH | `codex` |
| Model | Model to use (e.g. `o4-mini`); leave blank for CLI default | Blank (CLI default) |

**OpenCode V2 Settings**

| Setting | Description | Default |
|---------|-------------|---------|
| Start Command | Path to the OpenCode V2 binary; use full path if `opencode` isn't in PATH. Windows Desktop users can use `%LOCALAPPDATA%\Programs\@opencodedesktop\resources\opencode-cli.exe` | `opencode` |
| Model | **Required**, `provider/model`, optionally `provider/model#variant` (e.g. `opencode-go/deepseek-v4.1-flash`); the model must exist in `opencode models` | Blank (must be filled) |

> The **Test** button on the OpenCode tab runs a four-step end-to-end chain test: version gate → start the MCP server → start the private server and wait for MCP readiness → invoke the prefixed tools via `run --server` → clean up. It is more thorough than the Claude / Codex tests; run it once after first-time setup.

**Shared Settings**

| Setting | Description | Default |
|---------|-------------|---------|
| Enable AI Review | Global on/off switch | Enabled |
| AI Comment Language | Language used for AI-created review comments: `zh` for Chinese, `en` for English | Follows IDE locale |
| Timeout (minutes) | Maximum wait time per session; leave blank for adaptive timeout (5 min per 50 files, min 5 min) | Adaptive |

**Project-Level Settings (Review Expert Settings)**

Project-level settings live in the subpage under global AI Settings: `Settings → Tools → Code Review Plus → AI Settings → Review Expert Settings`. They apply only to the current project and are not shared with other projects.

| Setting | Description | Default |
|---------|-------------|---------|
| Enable Code Quality Review Expert | Enable/disable the code quality review agent; recommended for all projects — covers logic issues, boundary cases, exception handling, and more | Enabled |
| Enable Security & Stability Review Expert | Enable/disable the security & stability review agent; recommended for all projects — covers injection vulnerabilities, memory leaks, infinite loops, sensitive data exposure, and more | Enabled |
| Enable Database Review Expert | Enable/disable the database review agent; recommended for projects using a database — covers slow queries, large result sets, large/long transactions, and more | Enabled |
| Custom Rules | Project-specific coding conventions injected into expert system prompts | Empty |

### Custom Rules

Custom rules are project-level and are maintained in `Settings → Tools → Code Review Plus → AI Settings → Review Expert Settings`. They let teams add extra review requirements for the AI experts, such as team-specific coding conventions, database access constraints, or architectural rules. These rules are injected into all three experts' system prompts simultaneously.

### What Each Expert Reviews

> **Note:** Although each expert's system prompt specifies a primary focus area, the AI is not strictly limited to that category. Because AI behavior is not fully predictable, the boundaries between experts are not perfectly distinct — overlap is possible. For example, multiple experts may independently flag the same issue, and this cannot be completely eliminated.

#### Code Quality Review Expert

Focused on coding standards and code quality, for example:

- **Input validation**: Public method boundary checks, null checks on external service responses, null guards on chained calls, Optional.get() protection
- **Resource management**: Correct closure of locks, connections, and IO streams on all execution paths
- **Exception handling**: No silent swallowing, correct propagation in async contexts, log level matches severity
- **Concurrency**: Non-thread-safe object access, thread usage patterns, idempotency checks
- **Enum/state handling**: Missing default/else branch in switch/if-else blocks
- **Serialization compatibility**: New/old version compatibility when adding/removing fields in RPC or MQ message types

#### Security & Stability Review Expert

Focused on security vulnerabilities and stability risks, for example:

- **Injection prevention**: SQL injection (MyBatis `${}`), command injection, path traversal, XXE, SSRF
- **Auth & access control**: Horizontal privilege escalation (missing ownership validation), auth bypass
- **Data security**: Sensitive data in plaintext logs, sensitive fields exposed in responses
- **Interface protection**: Missing XSS/CSRF defense, insecure deserialization
- **Cryptography**: Weak algorithms (MD5/SHA-1 for password storage), hardcoded secrets

#### Database Review Expert

Focused on database operation issues, for example:

- **N+1 queries**: Database calls inside loops
- **Large table risks**: Unconditional full-table queries/updates/deletes, large table queries without pagination
- **Index invalidation**: Leading-wildcard LIKE (`LIKE '%xxx'`), functions on indexed columns
- **Oversized result sets**: Very large IN lists (typically > 1000 elements)
- **High-frequency interfaces**: `SELECT *` in frequently called endpoints

---

## AI Auto-Fix [Premium]

Once AI Review surfaces issues, you can let AI fix the code directly — no manual search, no line-by-line editing. AI Auto-Fix reads the problem description and line numbers from each comment, then edits the source files on your behalf.

The same AI engines supported by AI Review are available for Auto-Fix: **Claude Code CLI**, **Codex CLI**, or **OpenCode V2**, configured independently in settings.

### How to Use

**Fix all pending issues in the current session**

Click the **AI Fix** button in the toolbar. AI will batch-process all comments in "Pending" status from the current session.

**Fix specific comments only**

Right-click one or more comments in the Comment List and select **AI Fix Selected** to target only those issues.

### How It Works

- Files are processed one at a time (serially); within each file, issues are addressed in line-number order. Fix agents may run project builds, so serial execution avoids build contention — total time is roughly the sum of the per-file times
- Progress streams in real time to an output panel; you can monitor the AI's actions as they happen
- After completion, the file list refreshes automatically — inspect the diff to confirm the changes
- Only local source files are modified; nothing is committed or pushed automatically

### Things to Keep in Mind

- Fix quality depends on comment clarity — **the more specific the description, the better the result**
- Always build and test after AI Fix to confirm the code behaves as expected
- For complex business logic changes, let AI make the first attempt, then review the output carefully before committing

---

## Report Export & Import

The export and import features are designed to bridge the collaboration gap between reviewers and developers. After completing a review, the reviewer exports a report. The developer imports the report into their own IDEA to see all comments and fix issues one by one. Once fixes are committed, the reviewer pulls the latest code and refreshes the review session to confirm whether issues have been resolved.

Of course, you can also simply use reports for archiving or sharing.

### Export Report

1. Open a review session, click the export button in the toolbar
2. In the dialog, select the export scope and location
3. An HTML report is generated

Report contents include:

- Review progress statistics (Passed / Issues / Unreviewed counts and percentages)
- Changed file list and code diffs
- Comment content and statuses

**Export language**: Supports Chinese and English. Configure in `Settings` → `Tools` → `Code Review Plus`.

**Export directory**: Two modes available:

- Relative path mode: Relative to the project root directory (default)
- Fixed path mode: Uses a fixed absolute directory

### Import Report

1. The developer opens the same project in their own IDEA
2. Click the **+** button in the toolbar, select **Import from Report**, then choose the reviewer's exported HTML report file
3. The system automatically parses the report and creates a review session, restoring the reviewer's comments
4. The developer views comments in the Diff view, locating and fixing issues

Importing creates a new session and does not affect locally created sessions.

**Report version compatibility**: reports exported by 2026.5.4 or later (data version 5) require a 2026.5.4+ plugin to import — older plugins reject them with an "update the plugin" message; reports exported earlier (v2–v4) still import normally on newer plugin versions.

---

## Plugin Settings

Go to `Settings` → `Tools` → `Code Review Plus` to configure:


| Setting | Description | Default |
|---------|-------------|---------|
| Export Report Language | Language used for exported reports | English |
| Mark as Issues on Comment | Automatically mark the associated diff block as "Issues" when adding a comment | Off |
| Show Comment Icons in Source Editors | Show review comment icons in the gutter of source files when the current branch matches the review session; no DB/Git/mapping work is done while off | Off |
| Show Diff Block Toolbar | Display a quick action toolbar on the left side of each diff block in the Diff view for fast diff block navigation | Off |
| Review Status Filter Settings | Dropdown for the filter scope: Filter Files (default, show all diff blocks in matching files) or Filter Diffs (show only matching diff blocks; files without a matching diff are hidden too); change-type and path filters still apply at file level | Filter Files |
| Branch Update Check | Automatically detect new remote/local branch commits and show a reminder | On |
| Auto-Refresh on Branch Update | Auto-refresh the session when branch updates are detected, no manual click needed | Off |
| Diff Block Split Optimization | Split newly added Java/Kotlin source files and pure-addition hunks in modified files by method/constructor/inner class for finer review granularity | Off |
| Default Export Directory | Choose between relative path or fixed path | Relative |
| Auto Review Rule Settings | Configure auto review rule toggles and global options | See above |
| AI Settings | Configure global AI engine (Claude Code CLI / Codex CLI / OpenCode V2), model, interaction mode, and shared options | See above |
| Review Expert Settings (project-level subpage) | Configure project-level review expert toggles and custom rules | See above |
| AI Auto-Fix Settings | Configure the fix engine (can differ from the review engine); the toolbar and comment context menu show the Fix button only when this is enabled | Off |
| Remote Platform Settings | Manage GitLab/GitHub connections and tokens (Add / Edit / Remove / Test Connection), fine-grained token support; tokens stored securely in IDEA PasswordSafe | See above |

### Experimental Toolkit

`Tools` → `Code Review Plus` → `Experimental Features...` hosts tools that are still under validation. All are off by default:

- **Copy Code Coordinates**: when enabled, an editor context-menu item copies the current line as `project-relative-path:line`, or the selected code block as `project-relative-path:start-end`. Paths use forward slashes and fall back to an absolute path for files outside the project, so the result can be pasted directly to an AI agent to locate the code.

---

## Best Practices

### Daily Review Workflow

**Recommended reviewer workflow**:

1. **Create session** → Select the feature branch and master/develop branch
2. **Run auto review** → Let rules automatically handle whitespace, import, and other trivial changes (fast, seconds)
3. **Run AI review** → Let AI automatically surface code quality, security, and SQL issues (requires AI CLI)
4. **Review file by file** → Start with unreviewed files, double-click to open the Diff view; focus on what AI didn't flag
5. **Mark status + write comments** → Mark passing code as Passed, flag issues as Issues with comments; set priority on important issues
6. **Refresh periodically** → Refresh when the branch has new commits, focus only on changes
7. **Export report** → After review, export for archiving or send to the developer for import

**Developer self-review workflow (recommended before submitting)**:

1. **Create session** → Select your own feature branch
2. **Run auto review + AI review** → Quickly scan for potential issues
3. **Run AI Auto-Fix** → Let AI fix discovered issues automatically (requires AI Auto-Fix enabled in settings)
4. **Check the results** → Review AI-modified code and confirm the logic is correct
5. **Handle remaining issues** → Manually fix complex issues that AI couldn't resolve automatically

### Large Branch Review Strategy

When there are many changed files:

1. **Run auto review first** to filter out formatting, import adjustments, and other noise
2. **Use the filter** to show only "Unreviewed" files
3. **Review in batches** — review some files at a time, progress is automatically saved
4. **Focus on flagged files** — filter for "Issues" files to handle them as a group

### Collaborating with Developers (Recommended Workflow)

1. After review, **export the report** and send it to the branch developer
2. The developer **imports the report** and views review comments in their own IDEA
3. The developer reviews each comment, fixes issues, and commits new code
4. The developer notifies the reviewer to confirm fixes
5. The reviewer **refreshes the session**, and the system automatically detects code changes
6. Check whether previously flagged code blocks have been fixed, then update statuses

### Efficiency Tips

- **Enable "Mark as Issues on Comment"**: Automatically marks the code block as "Issues" when you write a comment, saving one click
- **Use the Comment List view**: View all comments in one place, quickly locate unresolved issues
- **Clean up floating comments regularly**: Delete floating comments that are no longer needed after code updates
- **Enable "Copy Code Coordinates"**: after turning it on under `Tools` → `Code Review Plus` → `Experimental Features...`, copy the current line or code block as `path:line` / `path:start-end` and paste it to an AI agent for precise code location

---

## FAQ

### How does the plugin identify whether code changes have been reviewed?

The plugin computes a content signature (MD5 based on code position and content) for each code block. During session refresh, it matches signatures to identify:

- Signature matches → Preserves review status
- Signature changed → Resets to Unreviewed
- New signature → Marked as new

### Will review statuses and comments be lost after refreshing?

No. Unchanged code fully retains its status and comments. For modified code, the review status resets to Unreviewed, but comments are preserved as floating comments — you can still view the comment content and the original code as it was when the comment was created.

### Does it support multi-user collaboration?

Review data is stored locally and cannot be shared across machines. For team collaboration, we recommend using GitHub/GitLab PR features. Code Review Plus is best suited for personal pre-review, local code self-checks, or exporting reports to share with your team after completing a local review.

### Does deleting a session affect my code?

No. Deleting a session only removes review data (database records). Git repository code, branch history, and local files are completely unaffected.

### Where is data stored?

Review data is stored in `.idea/code-review-plus.db` (SQLite database) under the project directory. This file is typically in `.gitignore` and won't be committed to version control. All data is stored locally only — the plugin does not depend on any server-side API, and no data is uploaded to any server.

### Why does it say "branch not pushed" when creating a session?

The plugin uses `git diff` to calculate differences, so both the review branch and base branch must exist on the remote repository. Please `git push` the relevant branches first.

### What's the difference between review status and comments?

Review status is marked at the code block level (Unreviewed / Passed / Issues) and reflects overall review progress. Comments are textual notes (Pending / No Action Needed / Resolved) that record specific issues and suggestions. A typical usage pattern: mark a code block as "Issues", then add a comment explaining the specific reason.

### What are floating comments?

When a comment's associated code block changes or is deleted after a branch update, the comment becomes a "floating comment". Floating comments are displayed with a semi-transparent style in the UI. You can still view the comment content and the original code at the time of creation. Floating comments that are no longer needed can be manually deleted.

### What are IDE Inspection Rules (Platform Error/Warning)?

The IDE inspection rules leverage IDEA's built-in code inspection capabilities to analyze newly added code. They invoke all inspection tools loaded in IDEA (including inspections registered by third-party plugins such as SonarLint), running them on new code blocks and reporting issues. If you have code inspection plugins like SonarLint installed, their findings may also be captured by auto review.

### Do Spring rules require additional configuration?

No. Spring rules work out of the box in IntelliJ IDEA. The plugin analyzes Spring annotations and Bean definitions in your project to build the dependency graph — no Spring Boot plugin or runtime environment is needed.

### Does the plugin affect performance?

The impact is minimal. Diff computation uses the Git command line, database operations are based on lightweight SQLite, and the UI only loads when the tool window is open. The analysis caches used by PSI semantic analysis rules (Spring, Code Defect, Redis, etc.) exist only during auto review execution and are automatically cleared afterward. Batch database operations and asynchronous loading ensure the plugin won't slow down IDEA.

### Does AI Review require an internet connection?

Yes. AI Review invokes the configured AI CLI, which connects to the corresponding model provider (Anthropic for Claude Code, OpenAI for Codex, or your logged-in OpenCode provider). The plugin itself (MCP Server, OpenCode private server, and database) runs entirely locally — only the CLI subprocess makes outbound API requests.

### Does AI Review incur API costs?

Yes. AI Review consumes API tokens from the provider you choose (Anthropic for Claude Code, OpenAI for Codex, or your OpenCode provider), which incur charges. Actual costs depend on code volume and the model selected — typically $0.01–$0.50 per review session. The output dialog shows the total cost for each completed session (OpenCode event streams also report per-step cost / tokens).

### How long does AI Review take?

It depends on code volume and the number of enabled experts. A session with 20–50 files typically takes 5–15 minutes with all three experts running in parallel. The plugin provides adaptive timeout (5 minutes per 50 files) and you can also set a manual timeout in settings.

### What's the difference between AI Review and Auto Review?

| Dimension | Auto Review | AI Review |
|-----------|-------------|-----------|
| Implementation | Predefined rules, static analysis | AI large model inference |
| Speed | Seconds | Minutes |
| Understanding | Pattern matching, no context | Understands semantics and business logic |
| Coverage | Fixed rule set | Flexible, discovers novel issues |
| Cost | Free | Incurs API charges |
| Recommended order | Run first, quickly filter noise | Run second, deep-dive into standards and security |

### What's the difference between AI Auto-Fix and AI Review?

AI Review **finds** issues; AI Auto-Fix **resolves** them. The two are triggered independently. A typical flow: AI Review scans and flags problems → you confirm which ones are safe to auto-fix → AI Auto-Fix applies the changes → you verify the result before committing.

### Will AI Auto-Fix modify my files directly?

Yes, AI Auto-Fix writes changes directly to local source files. We recommend ensuring your working tree is clean (or stashed) before running it so you have a rollback point. Always review and verify the AI's changes before committing.

### Which is better — Claude Code CLI, Codex CLI, or OpenCode?

All three are capable. Claude Code generally has stronger autonomous tool-use and code reasoning; Codex is a natural fit if you already have an OpenAI API key; OpenCode V2 fits teams already using OpenCode or wanting one shared provider / login state (its model is required and validated against `opencode models`). Choose based on your team's existing API access, and feel free to mix them (e.g., Claude for review, OpenCode for auto-fix).

### AI Review says "branch mismatch" — what do I do?

AI Review validates that the current Git branch matches the review session's branch. If they don't match, switch to the session's branch with `git checkout <review-branch>` or via IDEA's Git toolbar, then trigger AI Review again.

### AI Review says the CLI is not found — what do I do?

1. Run `claude --version` (or `codex --version` / `opencode --version`) in a terminal to verify the command is available. If it fails, the CLI is not yet set up — follow the respective installation guide
2. If the terminal works but the plugin validation fails, IDEA's `PATH` likely differs from your shell's. Set the "Start Command" in settings to the full binary path (e.g., `/usr/local/bin/claude`, `/usr/local/bin/codex`, or `/usr/local/bin/opencode`)

### OpenCode says "command not found", "OpenCode V2 is required", or "model not in the list" — what do I do?

1. **Command not found**: run `opencode --version`. If it doesn't exist, install OpenCode V2. Windows Desktop users can point the Start Command directly at `%LOCALAPPDATA%\Programs\@opencodedesktop\resources\opencode-cli.exe`
2. **OpenCode V2 is required**: the plugin only supports V2 (output like `opencode v2.x.x`). V1 config is incompatible — upgrade the CLI
3. **Model not in the list**: run `opencode auth login` for the provider, and check that your `provider/model` appears in `opencode models`. A `models` timeout is reported explicitly and never silently allowed
4. **Empty model**: the OpenCode tab requires a model (`provider/model`, optionally `#variant`); there is no "use default model" switch

### How do I configure a remote platform connection?

Go to `Settings` → `Tools` → `Code Review Plus` → `Remote Platform`, click "Add", choose the platform (GitLab / GitHub), enter the platform URL and token, and click "Test Connection" before saving. Both classic and fine-grained tokens are supported and stored securely in IDEA PasswordSafe. GitLab supports self-hosted instances (custom domains); GitHub supports github.com.

### Is comment sync to the remote automatic?

Pull is automatic (remote comments are pulled on session creation and refresh); upload is manual — sync all from the toolbar's "Export / Sync" dropdown, or sync a single comment from the comment list / detail. Deleting a local comment can optionally sync-delete the remote one.

### Which remote platforms are supported?

GitLab (gitlab.com and self-hosted) and GitHub (github.com). GitHub Enterprise Server is not officially supported yet.

---

## License & Feedback

**Code Review Plus** &copy; 2026 Zero. All Rights Reserved.

This plugin is proprietary software. See the LICENSE file for detailed terms.

### Feedback

If you encounter issues or have suggestions, feel free to reach out:

- Email: zero_feedback@163.com

When reporting issues, please include your IDEA version, plugin version, OS information, and steps to reproduce the problem. Error logs can be obtained via `Help` → `Show Log in Finder/Explorer`.

### Third-Party Components

This software uses the following open-source components:

- [Carbon Icons](https://github.com/carbon-design-system/carbon) (Apache 2.0) - UI icons
- [IntelliJ Platform SDK](https://plugins.jetbrains.com/docs/intellij/welcome.html) (Apache 2.0) - Plugin development framework
- [SQLite JDBC](https://github.com/xerial/sqlite-jdbc) (Apache 2.0) - Database driver

---

<div align="center">

**If you find this plugin helpful, please leave a rating on the Marketplace**

Made with care by Zero

</div>
