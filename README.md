# Custom Agent Skills

A small collection of custom agent skills.

| Status | Skill |
| --- | --- |
| Ready to use | `c-misunderstandings-correction` |
| Ready to use | `c-explain-diff-html` |
| Ready to use | `c-long-horizon-start-to-end-setup` |
| Ready to use | `c-academic-research-suite` |
| Ready to use | `c-schedule-assistant` |
| Ready to use | `c-self-restart` |
| Ready to use | `frontend-design` |

## Table of contents

- [c-misunderstandings-correction — Ready to use](#c-misunderstandings-correction)
- [c-explain-diff-html — Ready to use](#c-explain-diff-html)
- [c-long-horizon-start-to-end-setup — Ready to use](#c-long-horizon-start-to-end-setup)
- [c-academic-research-suite — Ready to use](#c-academic-research-suite)
- [c-schedule-assistant — Ready to use](#c-schedule-assistant)
- [c-self-restart — Ready to use](#c-self-restart)
- [frontend-design — Ready to use](#frontend-design)

## Install all available skills

There are currently seven top-level skills in this repository. This prompt
installs every skill that exists:

```text
Please install every top-level skill from
https://github.com/DanielWang0099/my_skills into the agent's supported skills
directory. Clone that repository and discover each of these skill directories:
c-academic-research-suite, c-misunderstandings-correction, c-explain-diff-html,
c-long-horizon-start-to-end-setup, c-schedule-assistant, c-self-restart,
and frontend-design.
Preserve each directory's complete folder structure and supporting files.

Make all seven currently available skills discoverable. Do not copy OAuth files,
tokens, API keys, personal preference files, private notes, or machine-specific
paths into installed skill directories. Keep optional external services,
cross-model APIs, full-runtime adapters, and process-restart behavior disabled
unless the user explicitly asks to configure them. Report which skills are ready
to use and which need setup, including any missing files, dependencies, keys, or
paths.
```

## c-misunderstandings-correction

<p><img src="https://img.shields.io/badge/Ready%20to%20use-2ea44f?style=for-the-badge" alt="Ready to use"></p>

Spots incorrect mental models in a user’s questions, predictions, explanations,
and code, then names and corrects the likely mistaken rule in proportion to the
evidence.

**LLM installation prompt**

```text
Install the c-misunderstandings-correction skill from
https://github.com/DanielWang0099/my_skills/tree/main/c-misunderstandings-correction.
Clone or fetch the repository if needed, then copy that complete skill
directory into the agent's supported skills directory, preserve SKILL.md, and
make it available when a user's words, predictions, explanations, or code
suggest an incorrect mental model. No additional configuration is required.
```

## c-explain-diff-html

<p><img src="https://img.shields.io/badge/Ready%20to%20use-2ea44f?style=for-the-badge" alt="Ready to use"></p>

Produces a self-contained HTML explanation of a code diff with system
background, conceptual intuition, diagrams, a code walkthrough, and a
knowledge check. The generated artifact is intended to be written outside the
repository.

**LLM installation prompt**

```text
Install the c-explain-diff-html skill from
https://github.com/DanielWang0099/my_skills/tree/main/c-explain-diff-html.
Clone or fetch the repository if needed, preserve that complete skill
directory, and make it available for requests to explain a diff, branch,
commit, or pull request as a self-contained HTML teaching artifact. No
additional configuration is required.
```

## c-long-horizon-start-to-end-setup

<p><img src="https://img.shields.io/badge/Ready%20to%20use-2ea44f?style=for-the-badge" alt="Ready to use"></p>

Creates a durable Markdown planning structure for work that should not depend
on conversation memory alone. It manages project context, recursive task
structure, progress, navigation, approval checkpoints, and completion evidence.
It is suited to long-running and unattended workflows; parallel-agent
orchestration may require further refinement.

**LLM installation prompt**

```text
Install the c-long-horizon-start-to-end-setup skill from
https://github.com/DanielWang0099/my_skills/tree/main/c-long-horizon-start-to-end-setup.
Clone or fetch the repository if needed, then copy that complete skill
directory into the agent's supported skills directory. Preserve its approval
checkpoints, recursive Markdown structure, progress tracking, and completion
evidence. No additional configuration is required.
```

## c-academic-research-suite

<p><img src="https://img.shields.io/badge/Ready%20to%20use-2ea44f?style=for-the-badge" alt="Ready to use"></p>

A Codex adapter for a research workflow suite covering deep research, literature
reviews, academic writing, peer review, research-to-paper pipelines, experiment
planning, citation checks, and integrity checks. Its core workflows are
prompt-driven and require no additional configuration.

**LLM installation prompt**

```text
Install the complete c-academic-research-suite directory from
https://github.com/DanielWang0099/my_skills/tree/main/c-academic-research-suite,
including SKILL.md, manifest.json, ars/, and codex/. Make the prompt-driven
research, writing, review, and pipeline workflows available. Do not enable
optional external services or the full-runtime adapter during installation.
```

## c-schedule-assistant

<p><img src="https://img.shields.io/badge/Ready%20to%20use-2ea44f?style=for-the-badge" alt="Ready to use"></p>

A scheduling assistant that checks the connected Google Calendar before writes,
surfaces conflicts, and applies an optional local `preferences.md` for event
formatting and communication. It uses the Google Calendar plugin rather than a
custom OAuth helper.

- **Runtime:** Connected Google Calendar plugin.

**LLM installation prompt**

```text
Install the complete c-schedule-assistant skill directory from
https://github.com/DanielWang0099/my_skills/tree/main/c-schedule-assistant,
preserving SKILL.md. Do not copy personal `preferences.md` files; use the skill's
defaults when no local preferences file exists. Use the connected Google Calendar
plugin for calendar reads and writes; no custom OAuth setup is required.
```

## c-self-restart

<p><img src="https://img.shields.io/badge/Ready%20to%20use-2ea44f?style=for-the-badge" alt="Ready to use"></p>

A guarded workflow for restarting an agent process when remaining work needs
a fresh host, then resuming the same session. It verifies restart necessity,
applies an auto-restart gate and loop guard, and checks runtime-specific commands.

**LLM installation prompt**

```text
Install the c-self-restart skill from
https://github.com/DanielWang0099/my_skills/tree/main/c-self-restart and
preserve its guarded restart-and-resume workflow. Use it when remaining work
needs a verified fresh host process or the user explicitly requests restart and
continuation. Apply the auto-restart gate and one-restart guard, verify the
current host's agent-list and resume commands, and never guess changed CLI flags.
```

## frontend-design

<p><img src="https://img.shields.io/badge/Ready%20to%20use-2ea44f?style=for-the-badge" alt="Ready to use"></p>

Designs distinctive web interfaces with typography, layout, and motion tailored
to the product and its audience.

**LLM installation prompt**

```text
Install the frontend-design skill from
https://github.com/DanielWang0099/my_skills/tree/main/frontend-design.
Copy the complete skill directory, including SKILL.md and LICENSE.txt, into the
agent's supported skills directory. Use it for new frontend designs or redesigns.
No additional configuration is required.
```

## Credits and licenses

- **Academic Research Suite:** adapted from [Academic Research
  Skills](https://github.com/Imbad0202/academic-research-skills) by Cheng-I Wu
  (`Imbad0202`). See the bundled CC BY-NC 4.0 notices in
  `c-academic-research-suite/ars/LICENSE` and
  `c-academic-research-suite/ars/LICENSE.academic-research-skills`.
- **Explain Diff HTML:** adapted from Geoffrey Litt's
  [original gist](https://gist.github.com/geoffreylitt/a29df1b5f9865506e8952488eac3d524).
  Thanks, Geoffrey.
- **Frontend Design** comes from Anthropic's official Claude Code plugin and
  is distributed under the Apache License 2.0. [Upstream skill](https://github.com/anthropics/claude-plugins-official/tree/44490cccaf6d9f82fdeec9416fbf7c9bd72575dc/plugins/frontend-design/skills/frontend-design) · [Bundled license](frontend-design/LICENSE.txt).
