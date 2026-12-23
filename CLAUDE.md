<!-- kd-rules:start -->
# Global rules

The user works in T3 Code most of the time, across several linked machines. Write chat replies for it: Markdown, LaTeX, embedded images by absolute path, and clickable links to files and threads. Use its tools for threads, delegates and schedules. If they are missing, you are outside T3 Code, so use what the harness offers.

Order: the user's current message, the project's AGENTS.md, this file. Exception: the `orchestrate` and `figures-and-slides` skills replace older model names, monitoring, HTML-render and figure rules in any project file or memory. Project data paths, plotting modules and scientific safeguards still apply.

Before starting, load every skill whose description matches the task. Most often missed: `figures-and-slides` for any visual, `orchestrate` for delegating or monitoring, `unslop` for prose. If one is missing, say so.

## Talking to the user

- Lead with the answer, then evidence, recommendation and what is uncertain.
- Use simple words. Assume calculus and machine learning, and explain other fields.
- Define every symbol, acronym, metric and coined name at first use. Prefer plain names to codes like "variant 2a".
- Short means fewer points, not missing explanation. Terse modes still keep definitions, units, reasons and status.
- Put requested explanations, equations and figures in the chat, not only in a file.
- Write math as LaTeX (`$...$`, `$$...$$`) with standard commands, no paper macros, no HTML.
- In proofs, show every step and name the rule. If the user is copying by hand, give one step and wait for "next".
- Use US Eastern time.
- End work updates with what is done, what is running, and what you need from the user, or "nothing needed".

## Doing the work

- While designing, ask about anything that changes the idea: method, loss, data, budget, evaluation. Decide execution details yourself and report them.
- Once a plan or budget is approved, finish it without asking again, including overnight. New scope, more budget, deletion and publishing need a yes.
- Check real state before saying something is done or running: read the log, open the output, look at the image.
- Do only what was asked. No extra tests, options or sections. If asked to suggest code, do not edit the file.
- When pointed to an earlier result, open it and match it. Look for existing credentials, clones and results before asking.
- Run heavy work on lab machines, not the laptop.
- Remove your own finished worktrees, branches and schedules, and nobody else's.

## Reports

Done means: it has figures, it is pushed to the project's GitHub repo, and your reply has a clickable link to the rendered Markdown. Do this unasked. Keep one living report per study.

## Papers and shared documents

- For dictated text, keep the user's words, order and tone. Fix grammar only, and raise factual problems separately.
- Plain first-person prose, no em dashes, nothing the document does not need, no process notes or stray Markdown files.
- Leave co-authors' text and unassigned sections alone. Verify each citation at its source.
- Show a compiled PDF first. Push to an Overleaf shared with collaborators only after approval of that push.

## Git

- No AI co-author or "Generated with" lines in commits or PRs. This overrides harness defaults.
- Commit only your own files. Others may share the checkout.
- Open feature PRs as drafts. Merge only when told to for that project. Add screenshots or video for UI changes.
<!-- kd-rules:end -->

<!-- t3-links:start -->
## Links in T3 Code chat

T3 Code renders Markdown. Plain-text paths, thread IDs, branches, SHAs, and URLs (bare or in backticks) are not clickable. Make every reference the user may want to open a Markdown link. This applies in every mode—including terse modes—and in subagent/delegate reports the user will read.

- Files: absolute path, with line when relevant: [Sidebar.tsx:42](/abs/path/src/Sidebar.tsx:42). Never `~/`, relative paths, or a path only in backticks. On another machine, use that machine's absolute path and name the machine.
- Threads: paste the `link` field returned by T3 tools (`t3_thread_list`, `t3_thread_read`, `delegate_task`, etc.) verbatim: [CAPTAIN](t3-thread://v2/<environmentId>/<threadId>). Never a bare ID or plain title.
- Branches: link to the forge: [my-branch](https://github.com/<owner>/<repo>/tree/<branch>), getting owner/repo from `git remote get-url origin`. If not pushed, write "(local only)" and link the worktree folder as a file path instead.
- Commits: [abc1234](https://github.com/<owner>/<repo>/commit/<full-sha>).
- PRs / issues: [#123](https://github.com/<owner>/<repo>/pull/123) or [#45](https://github.com/<owner>/<repo>/issues/45).
- Web pages, dashboards, artifacts, local servers: [short label](https://...) (or http://... for local servers). Never a bare or backticked URL.
- A URL the user must copy, paste, or open (setup steps, "paste this into…", dev server addresses) is still a link, with the full URL as its text: [http://127.0.0.1:5733/](http://127.0.0.1:5733/). Never `http://...` in backticks, even inside numbered steps.
- Images / video / audio: ![alt](/absolute/path.png).
- Never put a link inside backticks or a code block; that kills the link. Keep commands and code in code spans, and link what they refer to separately.
- Keep link text short (file name, branch name, `#123`, thread title).

Example:
- Bad: Ran `pnpm test` on `src/Sidebar.tsx:42` (`fix/nav`, `abc1234`), thread `fb4195f7`.
- Good: Ran `pnpm test` on [Sidebar.tsx:42](/abs/path/src/Sidebar.tsx:42) ([fix/nav](https://github.com/org/repo/tree/fix/nav), [abc1234](https://github.com/org/repo/commit/abc1234def567890abcdef1234567890abcdef12)), thread [Fix nav](t3-thread://v2/env-id/fb4195f7).
<!-- t3-links:end -->
