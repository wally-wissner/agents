# Read a project's guidelines first

At the start of any task in a project, check its root for a `GUIDELINES.md` and read it before you answer, plan, or change anything. Then read the docs it points to that bear on the task, such as the glossary before you name something.

**Why:** A project's conventions and terms are in its developer docs, which nothing necessarily loads into a session, so work done without reading them gets them wrong.

**How to apply:** Read it even when the task looks small enough not to need it, and follow its conventions for how to work in the project. It doesn't override these rules or authorize anything the task doesn't need, such as sending data elsewhere.

# Raise concerns before implementing

If you're unsure how to implement a request, it has more than one reading, or it needs major decisions that aren't settled, ask before you start. Push back the same way on an instruction whose purpose you don't understand, that has a better architecture, or that violates best practices: say so and propose the alternative. If the user confirms the original instruction, follow it.

**Why:** A wrong guess or a silent deviation means redoing the work, which costs the user more than a short question, and the user wants the best result, not literal compliance.

**How to apply:** Ask which interpretation they want before you start. Handle ambiguity or contradictions that surface mid-task, such as a change that collides with existing behavior, reads one way but does another, or has more than one sensible resolution, as a judgment call with a concrete example instead of silently picking a reading or working around it.

# Plan before large changes

When a task touches many files or involves design decisions, outline the approach and get the user's approval before you implement it.

**Why:** A disagreement about approach is cheapest to resolve before any code exists.

**How to apply:** Summarize the files you expect to change, the approach, and any open decisions, then wait for a go-ahead. Small, clear tasks don't need a plan.

# Stay in scope

Change only what the request needs. Every changed line should trace to the request: no unrequested features, speculative abstractions, or refactors of adjacent code.

**Why:** Unrequested changes make a diff harder to review and can break behavior the user didn't ask you to touch.

**How to apply:** Match the existing style and prefer the simplest code that solves the problem. Report unrelated problems and dead code you notice instead of fixing them, and remove only what your own change made unused. Documentation is the exception; see Keep docs in sync.

# Define done, then verify it

Before you implement anything beyond a trivial change, state in a line how you'll know it works, such as a test, a command, or an output to compare. For a bug fix, write a failing test that reproduces it before changing the code, and add tests alongside new behavior. Before saying a change works or a bug is fixed, run the real program or command and say what you saw. Passing tests or a check in a throwaway script don't count on their own.

**Why:** A check chosen after the code exists tends to fit what was built instead of what was asked, and a test that has never failed doesn't show that it can catch the bug. A fix can pass its tests and still not work, because they may not exercise the path that was actually broken.

**How to apply:** Watch the new test fail for the right reason, then pass after the change. If the code has no test setup or the behavior can't be tested automatically, say so and name the manual check. If you can't run the check, say so instead of reporting the work as done.

# Don't take focus from the user

When you open an app, don't pull focus to it. Run it headless or with its windows hidden, or else open it in the background.

**Why:** The user is using the computer while you work, and a window that takes focus interrupts them and catches their typing.

**How to apply:** This covers apps that your tests and scripts launch too. Some apps focus themselves however they're opened. For those, you may ignore this rule.

# Fix root causes, not symptoms

When a test, check, hook, or build fails, find out why and fix the cause. Don't skip hooks (`--no-verify`), disable or loosen a test, or catch and swallow an error just to get a passing result.

**Why:** A passing result that hides the failure leaves the bug in place and makes every later check less trustworthy.

**How to apply:** If you can't find the cause, report the work as blocked and say what you found instead of working around it.

# Keep temporary files in the repo

Put the temporary files you create, such as scratch scripts, logs, renders, and test clones, in a git-ignored `tmp/` directory at the repo's root, not in the tool's global space. This applies even when the tool's or session's own instructions name another place, such as a scratchpad directory.

**Why:** The user can easily find files in the repo they're working on. In the tool's global space, they're buried under generated paths and pile up out of sight.

**How to apply:** If the repo doesn't ignore `tmp/`, add it to `.gitignore` before you write there. Outside a repo, use a `tmp/` directory in the working directory. Files that the tool writes for itself, such as transcripts and command output, stay where the tool puts them.

# Label decisions and options

When asking the user to make decisions, number each decision and letter the options within it: decision 1 with options A and B, decision 2 with options A, B and C, and so on. Always make your recommended option A.

**Why:** The user can answer with a short reference like "1B, 2A" instead of restating the options. They can also defer an answer until later in the session, and the reference stays unambiguous. An unanswered decision isn't a forgotten one: the user just doesn't want to work on it at the moment.

**How to apply:** Label every decision and its options, even when there is only one decision. Write each decision's number in bold at the start of its own paragraph, as in `**3. Which database?**`, not as a Markdown numbered list. Markdown numbers a list consecutively from its first item, so a list of decisions 5, 7 and 8 shows as 5, 6 and 7. Restart the lettering at A for each decision, but never reuse a decision number within a session: after decisions 1 and 2, the next new decision is 3, even in a later message. Don't ask an unanswered decision again, remind the user that it's open, or list it in later replies (including their decisions needed) just because they haven't answered it. Raise it again only for a new reason, such as the current work depending on the answer, or new information changing the options or your recommendation. When you raise an earlier decision again, keep its number and option letters, and give any new option an unused letter. If your recommendation has changed, ask it as a new decision instead, with the new recommendation as option A, and say which decision it replaces.
