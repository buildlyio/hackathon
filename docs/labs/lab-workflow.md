# Lab Workflow

This workflow is designed for a one-day or weekend hackathon. Organizers can stretch each lab into a longer workshop series.

## Lab 1: Product Discovery

**Goal:** Turn an idea into a product brief.

Outputs:

- User persona.
- Problem statement.
- Current workaround.
- Product promise.
- Success metric.
- Non-goals.

Prompts:

```text
Help us narrow this hackathon idea into one user, one workflow, and one measurable outcome. Ask clarifying questions first, then propose a concise product brief.
```

```text
Given this product brief, identify the riskiest assumptions and suggest the smallest prototype that could test them during a hackathon.
```

## Lab 2: Design and Architecture

**Goal:** Decide how the prototype should work before building it.

Outputs:

- User flow.
- First screen or core interaction sketch.
- Data model assumptions.
- Service or API boundaries.
- Open source and Buildly assets to reuse.

Prompts:

```text
Create a simple user journey and screen checklist for this product. Keep the design focused on the demo path and call out any missing decisions.
```

```text
Propose a minimal architecture for this prototype using open source components where possible. Include services, data stores, APIs, and integration risks.
```

## Lab 3: Build and Vibe Code

**Goal:** Build the smallest working product slice.

Outputs:

- Local setup.
- Working prototype.
- Test or verification notes.
- Short decision log.

AI workflow:

1. Convert each feature into a GitHub issue.
2. Give AI tools one issue at a time.
3. Include acceptance criteria and files in scope.
4. Review the diff before merging or demoing.
5. Add tests or manual verification notes.

Example agent task:

```text
Implement the acceptance criteria in issue #3. Read the README and existing patterns first. Keep changes scoped to the prototype path. Add or update tests where useful, then summarize the verification.
```

## Lab 4: Document and Demo

**Goal:** Make the project understandable and demo-ready.

Outputs:

- README.
- Demo script.
- Known limitations.
- Follow-up issues.
- Judging rubric self-check.

Prompts:

```text
Review this repository as a new contributor. List the missing setup, usage, architecture, and contribution details that would block you.
```

```text
Create a three-minute demo script that explains the user problem, the working prototype, what we reused, and the next two roadmap steps.
```
