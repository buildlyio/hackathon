# AI and MCP Guidance

AI coding tools are welcome in this hackathon. The expectation is not that teams avoid them; the expectation is that teams use them with judgment.

## Operating Rules

- Use AI for drafts, scaffolds, tests, refactors, docs, and code review assistance.
- Keep humans responsible for product decisions, architecture, security, licensing, and final code.
- Put important prompts, assumptions, and generated decisions in GitHub issues or docs.
- Ask AI tools to work in small, reviewable tasks.
- Never commit secrets, private data, or unknown licensed assets.

## Good Agent Tasks

Good tasks have:

- One goal.
- Clear files or folders in scope.
- Acceptance criteria.
- Verification instructions.
- Constraints about style, dependencies, and architecture.

Template:

```text
You are working in this repository on [issue/link].

Goal:
[One sentence]

Context:
[Relevant product or technical background]

Scope:
[Files, folders, or modules]

Acceptance criteria:
- [Criterion 1]
- [Criterion 2]
- [Criterion 3]

Constraints:
- Follow existing patterns.
- Keep changes small and reviewable.
- Do not add new services or dependencies unless necessary.

Verification:
[Tests, manual checks, screenshots, or demo flow]
```

## bb-agent MCP Usage

Use bb-agent MCP when a team wants an AI agent to interact with project tools, product artifacts, repository tasks, or Buildly-flavored workflows through MCP.

Recommended uses:

- Generate and refine product briefs from team notes.
- Turn roadmap ideas into GitHub issues.
- Inspect repository context before coding.
- Coordinate implementation tasks with acceptance criteria.
- Draft documentation from actual code and issue history.
- Prepare demo scripts and release notes.

Team checklist:

- Confirm the MCP server and tools are connected.
- List the tools the agent can call.
- Start with read-only or low-risk tasks.
- Review any write action before accepting it.
- Keep agent logs or summaries attached to the related issue.

## Prompt Patterns

### Product Clarifier

```text
Act as a product mentor. Ask up to five clarifying questions, then help us refine this idea into a hackathon-sized product brief with user, problem, value, success metric, non-goals, and demo path.
```

### Issue Builder

```text
Convert this product brief into 6 GitHub issues. Each issue should include context, acceptance criteria, implementation notes, verification, and labels.
```

### Design Reviewer

```text
Review this user flow for confusing steps, missing states, accessibility risks, and anything that would make the demo harder to understand.
```

### Code Implementer

```text
Implement this issue using the existing repository patterns. Read the relevant files first, make the smallest useful change, and include verification steps.
```

### Documentation Reviewer

```text
Review this README as a new contributor. Identify missing setup steps, unclear commands, undocumented environment variables, and any assumptions that would block someone from running the prototype.
```

## Review Checklist for AI-Generated Work

- Does the change actually satisfy the issue?
- Did it introduce new dependencies?
- Are licenses acceptable?
- Are secrets or private data exposed?
- Are error states handled?
- Are tests or manual verification included?
- Is the README or relevant doc updated?
- Can the team explain the code during judging?
