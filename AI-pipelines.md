## Default pipeline for the group


## Individual pipelines

<details>
<summary><b>Daron</b></summary>
<br>
I use both Github Copilot (from GitHub Student Developer Pack) and free Gemini. It has an AGENTS.md from the repository and an AGENTS.local.md that I gave it to for it to stop committing/pushing to GitHub by itself, to stop running every unit test instead of just running the ones that are related to the current changes and to never run formats or format checks.

From sprints 1 to 6, I wrote code myself and then asked it to add tests. For reviews, I asked it to check if the PR I reviewed myself were reviewed correctly.
After sprint 6, I started to just ask it to implement what was asked by the issue, then to add tests (and then add more tests since the CI failed because of coverage). For reviews, I just ask it to review a PR number while following the format I used in one of my reviews. I also gave it a PR template and review template to fill.

To check what it wrote before opening a pull request, I read the code it creates and try the app on my phone.

Things that went wrong using those "tools" were that it's terrible at covering specific lines I tell it to, it also always tries to co author as "Claude Sonnet" or "Claude Opus" for some reason, whenever I tell it to not do something (like not editing a specific part of a file that it doesn't need to edit) it still does. Another issue that's not really "something that went wrong" is that it makes working for this course about as fun as watching an ice cube placed on wood by 5°C weather melt.

Here is the ```AGENTS.local.md``` (used only post M2 grade, I used to work before that):
```
# Personal / Local Agent Instructions

- **PR Reviews**: 
  - Make your reviews following the format of PR #737's review:
    - Always check for the way 737 was reviewed and do the same thing
    - An overall comment using this template: Review_Template.md
    - Always write at least 1 inline comment per function and per test directly on the PR diff lines (as actual GitHub inline review comments), following `file_review.md` and inline comment guidelines, rather than putting them into a single big issue comment.
  - Do not run tests. the CI exists for that
  - If Sonar reported issues, request to fix them
  - publish inline comments as inline comments not in the review body, publish the in the same review as the filled template. do not make one review per comment
- **PRs**: Always use the project's pull request template (`PR_Template.md`) for PR descriptions.
- **Git**: Always ask the user before posting or putting anything (such as PR reviews, comments, or submissions).
- **Unit Tests**: Only ever run unit tests on the modified tests/classes (e.g., using `--tests`), never run the entire unit test suite.
- **Formatting**: Never run formatting commands or format checks (e.g., `ktfmtFormat`, `ktfmtCheck`).
- **Co-author**: Always co-author as yourself, if you are Gemini, co-author as Gemini
- After any change, give a commit message that follows given conventions (<=50 chars title), do not commit yourself unless stated otherwise
```


</details>

---

<details>
<summary><b>Sami</b></summary>
<br>

I use **Claude Code** (mostly Sonnet 5.5) for plan, code, tests and pull request text. The agent does the typing, but **nothing leaves my machine without my explicit "go"**.

```mermaid
flowchart LR
    A[📋 Issue] --> B[🌳 New worktree<br/>+ plan]
    B --> C[🤖 Code<br/>+ tests]
    C --> D[✅ Unit tests<br/>+ lint]
    D -->|✋ my go| E[🎨 Format]
    E --> F[👀 I review<br/>every commit]
    F -->|✋ my go| G[📱 I run the<br/>instrumented tests]
    G -->|✋ they passed| H[📝 Draft PR]
    H --> I[🚀 Review<br/>and merge]
```

**🧰 What the agent gets before starting**
- The issue and its acceptance criteria, `AGENTS.md`, `.github/skills/`.
- My own skills: a pipeline (start → implement → fix bug → open PR → review → merge), six code quality rules, Android rules, and a FestivAR profile (commands, board, PR template).
- The Figma frames of the current sprint before any screen change, and the notes in `festivar-obsidian/`.

**🔍 How I check it before a pull request**
- The agent runs `./gradlew check`, then reports the commits and what it verified.
- I read the formatted commits and ask for changes until I'm satisfied.
- I run `./gradlew connectedDebugAndroidTest` with the emulators, and try visible changes in the app.
- **Testing the tests:** each one starts with a "Breaks if" KDoc. The agent breaks that production line, checks the test turns red, then restores it.

**🧠 How I stay able to explain every line**
- One issue, one purpose, one small PR. Anything I did not ask for or cannot explain is not added.
- Small commits, tests apart from code, and I read them all. If something is unclear, I ask for an explanation before giving my go.
- For reviews, the agent only prepares a pending review: I read it and submit it myself.

**♻️ Reusable rule** (paste it in your `AGENTS.local.md` or `CLAUDE.md`):

```text
Never push, open a PR, comment or merge without my explicit go for that exact content.
Every new test has a KDoc starting with "Breaks if". Break the production code once,
see the test turn red, then restore it.
```

<sub><details><summary>🥚</summary>
Co-authored-by: Claude Sonnet 5.5, who also wrote this egg and waited for my go before hatching it.
</details></sub>

</details>

---

<details>
<summary><b>Salim</b></summary>
<br>
I use Claude code.


```mermaid
flowchart TD
    A[📋 Issue] --> B{Do I know<br/>what to do?}
    B -->|yes| C[I start coding<br/>the first step myself]
    B -->|no| D[💬 Conversation with the AI:<br/>explore the options,<br/>compare the leads]
    D --> E[🗺️ Step-by-step plan<br/>validated by me]
    E --> C2[The agent or I<br/>code the first step]

    subgraph LOOP [🔁 For each step]
        direction TB
        F[Code the step<br/>me or the agent] --> F2[The agent writes<br/>the step's tests]
        F2 --> G[Run the impacted tests:<br/>did something else break?]
        G --> H[🔍 Review by a second agent<br/>session if possible, otherwise<br/>the same one: read all the code,<br/>look for inconsistencies]
        H --> I{Test results<br/>+ review findings}
        I -->|problem| F
        I -->|ok| J[🧩 Global check with<br/>the previous steps:<br/>no new bug, still coherent?]
        J -->|problem| F
    end

    C --> F2
    C2 --> F2
    J -->|next step| F
    J -->|all steps done| K[🧪 Widest test run:<br/>all new tests or<br/>whole touched packages]
    K --> L[✅ Format + ./gradlew check<br/>most often in the same run]
    L --> M[👀 I read the final diff<br/>and open the PR]
```

**🗺️ Before coding: plan or go**
- If I know what to do, I start coding the first step myself.
- If I don't, I first talk it through with the AI: what the possible leads are, what each one
  touches (ViewModel, repository, UI), what can go wrong. We end with a **step-by-step plan**
  that I approve. Each step must be small enough to be tested on its own.

**🔁 One step at a time**
- The step is coded either by me or by the agent, depending on the step.
- The tests are always written by the agent, each with its "Breaks if" KDoc.
- The agent then runs the tests **impacted** by the change, not only the new ones, to check that
  nothing next to it turned red.
- A **second agent session** reads the whole change and looks for inconsistencies: naming, MVVM
  rules, edge cases, things the tests don't see. When a second session isn't possible, the
  review is done in the same session, as a separate pass.
- I look at the test results and the review findings together, and we act on them before
  moving on. A step is only "done" when both are clean.

**🧩 Checking the whole, not just the last piece**
- From the second step on, the check is not only "does this step work" but also "does it still
  fit with the previous ones". Bugs often appear **between** steps (a state not reset, a
  callback that changed meaning, duplicated logic), so each new step is reviewed against
  everything already done.

**🧪 Final safety net**
- When all the steps are in, I run as many tests as possible: every new test, and when the
  change is wide, all the tests of the touched packages.
- I format only at the end, most often in the same run as `./gradlew check`. I also run the
  instrumented tests if Firestore code changed.
- I read the full diff one last time, then open the PR myself.

**✋ What stays mine**
- The agent asks before each file edit, and I approve or redirect it.
- Commits, pushes and PRs only happen on my explicit go.

**♻️ Reusable rule** (for your `CLAUDE.md` or `AGENTS.local.md`):

```text
Work in small steps. After each step: run its tests AND the impacted ones, get a review
(from a separate session if possible), and check the step against all the previous ones
before moving on. At the end, run the widest test set possible, then format and check.
```

</details>

---

<details>
<summary><b>Youssef</b></summary>
<br>

I use **Claude Code** to write and to review, with one skill for each: `write-code` and `review-checklist`. The agent plans, codes and tests, but I own every line, so I have to be able to explain it.

**Writing code.** The agent starts from the issue and its acceptance criteria, and checks the Figma frames before any screen change. It searches for something to reuse, then implements with MVVM and unit tests, each with a "Breaks if" KDoc. For the important tests, it breaks the production line once to see the test turn red. Then `ktfmtCheck` and `check` must be green, and a **fresh agent that did not write the code** reviews the diff, round after round, until nothing is blocking. I generally leave instrumented tests to the CI.

**Reviewing.** The agent goes through the PR in risk order (description, scope, correctness, design, errors, tests, hygiene, docs, CI), and proves a missing test by breaking the code when it can run the tests. It prepares a review message and **pending** inline comments, including questions to the author, plus a private scorecard of what was and was not checked. I read it and submit it myself.

**What stays mine.** The agent asks before committing, only pushes or opens a PR when I ask, always as a draft, and never force pushes. I review the commits before they are pushed.

**Reusable rule** (for your `CLAUDE.md` or `AGENTS.local.md`):

```text
Before handing over, have a different agent review the diff, never the one
that wrote it, and repeat with a new one until nothing is blocking.
Never claim a check passed that you did not run.
```

</details>

---

<details>
<summary><b>Yasser</b></summary>
<br>

I use **Claude Code** for plan, code, tests and pull request text. Opus 5.5 plans and reviews, Sonnet 5.5 does the mechanical work.

**What the agent gets before it starts**
- The issue with its acceptance criteria, `AGENTS.md`, the wiki templates (PR, review) and the Figma frame when a screen changes.
- A few skills of mine: the course rules (MVVM, what a graded test is), a test skill and a pull request skill.
- Its own git worktree on its own branch, so two tasks never share files. A task with several independent parts gets one builder per part.

**How the work is checked before a pull request**
- `./gradlew ktfmtCheck check`, then the instrumented tests of the touched package on a local emulator, started headless with the same flags as CI, with the Firebase emulators.
- Coverage of the new lines only, from the JaCoCo report against `origin/main`. The bar is 95 percent.
- Tests are tested: each has a "Breaks if" KDoc, the production line is broken once, the test must turn red, then the line is restored. The pull request lists which test failed for which change.
- A second session that did not write the code reads the diff.
- All of it runs again on the tree merged with `main` before the push.

**How I stay able to explain every line**
- One concern per pull request, around 1000 lines at most, tests in their own commits. A bigger feature is cut into stacked pull requests, as the AR areas were (#1454, #1468, #1471).
- Every pull request text has a "Choices" section, why this and not the other option, and a "Not checked" section. A line without a reason to give there is taken out.

**One thing that went wrong**
The agent explained a crash of the emulator ("System has crashed") by a lack of memory, and the fixes that followed changed nothing. It was the window of the emulator hanging. Since then the emulator runs headless, and a cause is only written down after a run that shows it. A cause that is only read from a stack trace is said as such in the pull request (#1469).

**Reusable rule** (for your `CLAUDE.md` or `AGENTS.local.md`):

```text
Before a push: ktfmtCheck, check and the instrumented tests of the touched package pass
on the tree merged with main. Measure the coverage of the new lines, not of the file.
End every pull request text with what was NOT checked.
```

</details>

---

<details>
<summary><b>Florian</b></summary>
<br>
I use both Github Copilot (from GitHub Student Developer Pack) and free Gemini. It has an AGENTS.md common with the group, and then the review checklist-skill from the bootcamp, that i fine tuned to be more in par with the course requirement

For code:
I use three instances of copilot when i'm asked to do a PR, One creates the code according to the requirements in agents.md, to which i add specific request or implementations choices from myself or the issue, the second one writes the tests for the functionality, and the third one review the code and the tests. I use the caveman skill to use less tokens. Whenever i run out of free copilot tokens, i cycle between accounts to get enough tokens.
To check what it wrote before opening a pull request, I read the code it creates, the tests added and the review done by the reviewer agent, and try the app on my phone if the change is visible.
For Reviews:
I read the code, note every problem that i find, test the app if the change is visible, then i ask copilot to review the code. I wrote the PRs description, comments and reviews myself for 7 sprints, then let copilot do all the work since it wasnt valued at all in the grades.

Things that went wrong using those tools were that it's terrible at covering specific lines I tell it to, it sometimes spend 20 Tokens to try to cover a branch, and still fails in the end, it has trouble using the templates for reviews and PR that i give him, always makes up a slightly different version for some reason. It also runs the tests and formatting at every slight change, and end up wasting an enormous amount of time for no reason, while i sti here waiting for it... Also it's absolutely terrible in reviews, marks nitpicks like a weird kdoc or a misworded commit as blocking but doesn't find half of the real problems that i find when i use the app or read the code for 2 seconds...



</details>

---

<details>
<summary><b>Andi</b></summary>
<br>
I use Claude Code for every step, and it never submits anything in my name:
the agent prepares, I check, I submit.

**Agents.** I talk to one session, the coordinator (Opus 5.5, medium effort).
It writes no code: for each implementation it starts a planner (Fable 5.2,
high effort), runs Gradle and git, and reports to me. The planner reads the
issue and the code, writes the plan and gives me its open questions before
anything is written. It then starts and follows three kinds of agents:

- `code` (Sonnet 5.5): production code under `app/src/main` only.
- `test` (Sonnet 5.5): tests under `app/src/test` and `app/src/androidTest` only.
- `review` (Opus 5.5, high effort): reads the local diff, edits nothing, and
  sends its findings back to the planner, which has them fixed.

Several `code` and `test` agents run in parallel when their files are
independent. Splitting the roles keeps the tests honest: the agent that writes
a test did not write the code it checks.

**Worktrees.** Each implementation has its own git worktree: a second folder
of the repository, on its own branch (for example `FestivAR-ink-logo`). I can
run several implementations and a review at the same time, each with its own
coordinator, without one changing the files of another.

**Obsidian vault.** `festivar-obsidian/` is in the repository and holds one
note per feature and screen, linked from `Home.md`: what the screen does, its
ViewModel, its repositories, its navigation. It is the memory of the agents.
A new session reads the notes of the feature instead of rediscovering the
code, which costs less and avoids wrong guesses about the other screens. When
`code` changes a behaviour it updates the matching note in the same pull
request, so the vault stays true. I read it too, in Obsidian, to follow the
links between features.

**Other context.** The issue, `AGENTS.md`, the wiki (Contribution,
PR-template, Review-template) and a local `.claude/CLAUDE.md` with the git
rules and the role of each agent.

**Skills.** `impeccable` for the Figma designs, with the Figma plugin to read
and write the frames. `llm-council` before a feature or a decision is built:
five advisors answer on their own, five reviewers rank the answers and a
chairman writes one verdict.

**Implementation.** The agents work in the worktree, run `./gradlew check
ktfmtCheck` (and `connectedDebugAndroidTest` with the Android and Firebase
emulators when instrumented code is touched) and open a **draft** pull
request. I read everything, try it on the emulator and ask for changes; the
agent modifies and I recheck, until nothing is left. Then I open the pull
request for review myself. Tests are tested too: each has its "Breaks if"
KDoc, and the agent breaks the production line to check that the test turns
red.

**Reviews and replies.** The agent checks out the branch, runs the checks and
writes a **pending** review: inline comments and a body on the
Review-template. The author sees nothing yet. I read all the code of the pull
request myself, keep only the comments that are correct and worth posting,
and submit. Replies to reviewers follow the same loop. Reading every line
before it leaves draft is how I stay able to explain it to a coach.

**Reusable.** The vault is in the repository for everyone. The agent files
(`planner.md`, `code.md`, `test.md`, `review.md`, `coordinator.md`) and
`.claude/CLAUDE.md` are local.


</details>