# Jacob Checkpoint Skill

This repository packages a single agent skill: `jacob-checkpoint`.

`jacob-checkpoint` is a final quality gate for implementation work. It reviews completed changes against the requested contract, checks verification evidence, and returns a strict verdict: `PASS`, `BLOCK`, or `NEEDS_CHECK`.

## Installation

```sh
npx -y skills add JacobLinCool/jacob-checkpoint-skill
```

## When To Use It

Use it after changes to:

- code or behavior
- config, schema, or API contracts
- implementation-facing docs or setup instructions

Do not use it for pure planning, exploration, or discussion-only work.

## What’s In This Repo

- `.agents/skills/jacob-checkpoint/SKILL.md`: main workflow and output contract
- `.agents/skills/jacob-checkpoint/references/`: review rubric and preference profile
- `.agents/skills/jacob-checkpoint/agents/agent.yaml`: agent configuration

## Usage

Make your changes first, then run the skill as the last gate before claiming the work is done.

Example prompt:

```text
Run $jacob-checkpoint on this change before finalizing.
```

## License

MIT
