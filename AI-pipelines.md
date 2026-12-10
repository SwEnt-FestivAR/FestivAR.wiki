## Default pipeline for the group

<details open>
<summary><b>Group pipeline</b></summary>
<br>



</details>

---

## Individual pipelines

<details>
<summary><b>Daron</b></summary>
<br>
I use both Github Copilot (from GitHub Student Developer Pack) and free Gemini. It has an AGENTS.md from the repository and an AGENTS.local.md that I gave it to for it to stop committing/pushing to GitHub by itself, to stop running every unit test instead of just running the ones that are related to the current changes and to never run formats or format checks.

From sprints 1 to 6, I wrote code myself and then asked it to add tests. For reviews, I asked it to check if the PR I reviewed myself were reviewed correctly.
After sprint 6, I started to just ask it to implement what was asked by the issue, then to add tests (and then add more tests since the CI failed because of coverage). For reviews, I just ask it to review a PR number while following the format I used in one of my reviews. I also gave it a PR template and review template to fill.

To check what it wrote before opening a pull request, I read the code it creates and try the app on my phone.

Things that went wrong using those "tools" were that it's terrible at covering specific lines I tell it to, it also always tries to co author as "Claude Sonnet" or "Claude Opus" for some reason, whenever I tell it to not do something (like not editing a specific part of a file that it doesn't need to edit) it still does. Another issue that's not really "something that went wrong" is that it makes working for this course about as fun as watching an ice cube placed on wood by 5°C weather melt.


</details>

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

**💥 What went wrong**
On a storage rules change (#631), the CI failed twice on instrumented tests (a test method that did not return `Unit`, then emulator URLs being rejected): `./gradlew check` does not run them, so "green" on my machine meant little. Since then, instrumented tests must pass locally before a push, and it is a hard stop in the pipeline: the agent names the commit and the command, I run it, and it waits for "they passed".

**♻️ Reusable rule** (paste it in your `AGENTS.local.md` or `CLAUDE.md`):

```text
Never push, open a PR, comment or merge without my explicit go for that exact content.
Every new test has a KDoc starting with "Breaks if". Break the production code once,
see the test turn red, then restore it.
./gradlew check does not run instrumented tests: when androidTest or Firebase rules
change, give me the commit SHA and the command, and wait until I say they passed.
```

<sub><details><summary>🥚</summary>
Co-authored-by: Claude Sonnet 5.5, who also wrote this egg and waited for my go before hatching it.
</details></sub>

</details>

<details>
<summary><b>Salim</b></summary>
<br>



</details>

<details>
<summary><b>Youssef</b></summary>
<br>



</details>

<details>
<summary><b>Yasser</b></summary>
<br>



</details>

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