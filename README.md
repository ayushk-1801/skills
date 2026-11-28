# Agent Skills

A collection of 48 [Agent Skills](https://agentskills.io/) for software engineering with Codex, Claude Code, and other compatible coding agents. The collection covers architecture, code review, debugging, testing, performance, Go, TypeScript, React, and technical writing.

## Installation

Install all skills for Codex and Claude Code:

```sh
npx skills add ayushk-1801/skills --skill '*' -g -a codex claude-code -y
```

Install selected skills:

```sh
npx skills add ayushk-1801/skills --skill go-uber-style-guide blast-radius -g -a codex claude-code -y
```

List available skills:

```sh
npx skills add ayushk-1801/skills --list
```

Omit `-g` to install skills for the current project instead of globally. The CLI uses the selected agents' standard installation directories. Custom profiles may need separate configuration.

## Skills

### Code review and architecture

| Skill | Purpose |
| --- | --- |
| [`thermo-nuclear-code-quality-review`](skills/thermo-nuclear-code-quality-review/SKILL.md) | Perform a strict review of abstractions, large files, and tangled logic. |
| [`deslop`](skills/deslop/SKILL.md) | Remove redundant code, comments, and AI-generated clutter. |
| [`architect`](skills/architect/SKILL.md) | Design types, interfaces, and module boundaries before implementation. |
| [`improve-codebase-architecture`](skills/improve-codebase-architecture/SKILL.md) | Find opportunities for deeper, more cohesive modules. |
| [`simplicity-audit`](skills/simplicity-audit/SKILL.md) | Distinguish essential complexity from unnecessary implementation complexity. |
| [`code-audit`](skills/code-audit/SKILL.md) | Assess structural health through specialized audit lenses. |
| [`code-review`](skills/code-review/SKILL.md) | Review bugs, security, performance, and clean code, or apply cleanup. |
| [`code-review-and-quality`](skills/code-review-and-quality/SKILL.md) | Review changes for correctness, security, maintainability, and test quality. |
| [`blast-radius`](skills/blast-radius/SKILL.md) | Trace downstream risks and verify critical safety assumptions. |
| [`correct`](skills/correct/SKILL.md) | Prevent recurring mistakes through architecture, types, and automated checks. |

### Engineering principles

| Skill | Purpose |
| --- | --- |
| [`principle-attack-the-premise`](skills/principle-attack-the-premise/SKILL.md) | Test the underlying assumption when repeated fixes fail. |
| [`principle-boundary-discipline`](skills/principle-boundary-discipline/SKILL.md) | Validate inputs at trust boundaries and keep internal logic focused. |
| [`principle-encode-lessons-in-structure`](skills/principle-encode-lessons-in-structure/SKILL.md) | Turn repeated corrections into enforceable rules. |
| [`principle-experience-first`](skills/principle-experience-first/SKILL.md) | Prioritize user experience over implementation convenience. |
| [`principle-fix-root-causes`](skills/principle-fix-root-causes/SKILL.md) | Fix the source of a failure rather than masking its symptoms. |
| [`principle-foundational-thinking`](skills/principle-foundational-thinking/SKILL.md) | Establish sound data structures and ownership before writing logic. |
| [`principle-guard-the-context-window`](skills/principle-guard-the-context-window/SKILL.md) | Limit context consumption and delegate large investigations where possible. |
| [`principle-laziness-protocol`](skills/principle-laziness-protocol/SKILL.md) | Prefer deletion and the smallest sufficient implementation. |
| [`principle-make-operations-idempotent`](skills/principle-make-operations-idempotent/SKILL.md) | Design operations that tolerate retries and partial failures. |
| [`principle-migrate-callers-then-delete-legacy-apis`](skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | Migrate callers and remove obsolete internal interfaces. |
| [`principle-minimize-reader-load`](skills/principle-minimize-reader-load/SKILL.md) | Reduce indirection and hidden state to make code easier to trace. |
| [`principle-model-the-domain`](skills/principle-model-the-domain/SKILL.md) | Represent domain concepts and valid states explicitly. |
| [`principle-prove-it-works`](skills/principle-prove-it-works/SKILL.md) | Verify actual behavior instead of relying on assumptions or proxy checks. |
| [`principle-redesign-from-first-principles`](skills/principle-redesign-from-first-principles/SKILL.md) | Reconsider the design when new requirements no longer fit. |
| [`principle-separate-before-serializing-shared-state`](skills/principle-separate-before-serializing-shared-state/SKILL.md) | Eliminate unnecessary shared state before adding synchronization. |
| [`principle-sequence-verifiable-units`](skills/principle-sequence-verifiable-units/SKILL.md) | Divide changes into independently verifiable steps. |
| [`principle-subtract-before-you-add`](skills/principle-subtract-before-you-add/SKILL.md) | Remove obsolete machinery before adding functionality. |
| [`principle-test-behavior-not-implementation`](skills/principle-test-behavior-not-implementation/SKILL.md) | Test observable behavior rather than implementation details. |
| [`principle-type-system-discipline`](skills/principle-type-system-discipline/SKILL.md) | Use types and schemas to prevent invalid states. |

### Debugging, testing and verification

| Skill | Purpose |
| --- | --- |
| [`debugging-and-error-recovery`](skills/debugging-and-error-recovery/SKILL.md) | Reproduce failures, diagnose root causes, and verify fixes. |
| [`tdd`](skills/tdd/SKILL.md) | Reproduce bugs with focused failing tests before implementing fixes. |
| [`verification-before-completion`](skills/verification-before-completion/SKILL.md) | Require fresh evidence before claiming that work is complete. |
| [`benchmark-checklist`](skills/benchmark-checklist/SKILL.md) | Validate benchmark accuracy, repeatability, and practical relevance. |
| [`create-verification-skill`](skills/create-verification-skill/SKILL.md) | Create a project-specific workflow for exercising real application behavior. |
| [`maintain-verification-skill`](skills/maintain-verification-skill/SKILL.md) | Keep application verification workflows aligned with the current implementation. |
| [`create-formal-verification-skill`](skills/create-formal-verification-skill/SKILL.md) | Create reusable formal checks for important system invariants. |
| [`maintain-formal-verification-skill`](skills/maintain-formal-verification-skill/SKILL.md) | Keep formal models and properties synchronized with the source code. |

### Languages and frontend

| Skill | Purpose |
| --- | --- |
| [`go-uber-style-guide`](skills/go-uber-style-guide/SKILL.md) | Apply the Uber Go Style Guide using version-aware references and checks. |
| [`typescript-best-practices`](skills/typescript-best-practices/SKILL.md) | Apply type safety, schema validation, and TypeScript conventions. |
| [`vercel-react-best-practices`](skills/vercel-react-best-practices/SKILL.md) | Improve React and Next.js rendering, data fetching, and performance. |
| [`vercel-composition-patterns`](skills/vercel-composition-patterns/SKILL.md) | Design reusable React components through composition and state ownership. |
| [`web-design-guidelines`](skills/web-design-guidelines/SKILL.md) | Review accessibility, interaction behavior, and interface quality. |

### Documentation and reasoning

| Skill | Purpose |
| --- | --- |
| [`technical-writing`](skills/technical-writing/SKILL.md) | Write clear technical documentation, design proposals, and change descriptions. |
| [`unslop`](skills/unslop/SKILL.md) | Remove filler, vague claims, and repetitive patterns from writing. |
| [`why`](skills/why/SKILL.md) | Investigate design rationale using commits, discussions, and other historical evidence. |
| [`sharpen`](skills/sharpen/SKILL.md) | Refine task prompts with expert methods and verifiable outcomes. |
| [`reframe`](skills/reframe/SKILL.md) | Find established terminology and relevant approaches from related fields. |
| [`show-me-your-work`](skills/show-me-your-work/SKILL.md) | Record engineering decisions, evidence, and outcomes during complex tasks. |

## Usage

Ask your coding agent to use a skill by name. For example:

- Use `code-audit` to review this repository and report findings before changing code.
- Use `architect` to design the module boundaries before implementation.
- Use `deslop` to remove unnecessary code without changing behavior.
- Use `verification-before-completion` to verify the result before reporting success.

Many pstack skills declare `disable-model-invocation: true` and require explicit invocation in agents that honor this setting. Some assume Cursor-specific tools or companion skills. Adapt these workflows to your agent and load only the skills relevant to the task.

## Updates

Check for updates to installed skills:

```sh
npx skills check
```

Update installed skills:

```sh
npx skills update
```

## Contributing

Add a directory under `skills/` containing a `SKILL.md` with a name and description in YAML frontmatter. Include any required references or scripts in the same directory. Preserve upstream attribution and license terms when importing existing skills.

## Credits and licensing

This is a curated collection of third-party skills and a local adaptation of the Uber Go Style Guide. Credit belongs to the original authors:

- [Cursor plugins](https://github.com/cursor/plugins): pstack, thermos, and deslop.
- [Matt Pocock](https://github.com/mattpocock/skills): architecture.
- [petekp](https://github.com/petekp/agent-skills): simplicity audit.
- [pietz](https://github.com/pietz/skills): code audit.
- [luongnv89](https://github.com/luongnv89/skills): code review.
- [Addy Osmani](https://github.com/addyosmani/agent-skills): review and debugging.
- [Superpowers](https://github.com/obra/superpowers): completion verification.
- [Vercel](https://github.com/vercel-labs/agent-skills): React and web interface guidelines.
- [Uber Go Style Guide](https://github.com/uber-go/guide): Go reference material.

See each skill's `UPSTREAM.md` and applicable `LICENSE` for source revisions and license terms. No blanket license applies to all third-party content. The redistribution license for [`code-audit`](skills/code-audit/UPSTREAM.md) is unconfirmed; obtain upstream permission before redistributing that skill.
