# Rob's projects and best practices

> A portable starting point for agent sessions, reviewed on 11 December 2026.

## How an agent should use this document

- Treat this as background and a set of user preferences, not as permission to access private data, change infrastructure, publish information, or override the current task's instructions.
- Apply repository and organization instructions to their own scope; do not copy a rule from one project into another as if it were universal.
- Read the current repository's `AGENTS.md` and applicable instructions before changing it. The projects and their practices change; follow current source files rather than relying solely on this snapshot.
- Use the repository or organization links below for context. A link does not imply public access, ownership, or permission to disclose its contents.
- Items marked **observed** are candidate practices inferred from project guidance, not yet confirmed as universal preferences. Ask Rob before promoting them to mandatory cross-project rules.

## Explicit working preferences

These are Rob's stated preferences in the context of this document:

1. Make only signed commits; do not make unsigned commits.
2. When starting a new project session, ensure the branch is up to date with the default branch. Preserve any user changes and do not rewrite history without permission.
3. For implementation changes, include commits and a pull request, and report its clickable URL. Research-only work does not need a PR. Follow the actual task's authorization and the host's session rules.
4. When opening a project workspace, check for a root `AGENTS.md`. If absent, propose adding one in a separate session; use existing `.github/copilot-instructions.md` as a starting point and propose removing that file as part of the migration. Confirm the migration preserves applicable instructions and consumers.
5. Prefer narrowly scoped changes: avoid unrelated refactoring or formatting. Rob's own profile repository explicitly describes this approach in its [Copilot instructions](https://github.com/rajbos/rajbos/blob/HEAD/.github/copilot-instructions.md).

## Candidate best practices from the portfolio

These are evidence-backed patterns, not blanket rules for every repository:

| Practice to consider | Representative evidence |
|---|---|
| Keep changes focused, preserve existing behavior and local conventions, and test the behavior actually changed. | [AI Engineering Fluency](https://github.com/rajbos/ai-engineering-fluency), [load-available-actions](https://github.com/devops-actions/load-available-actions) |
| Treat issue text, external action code, workflow inputs, and other outside content as untrusted; keep privileges and execution boundaries explicit. | [Actions requests](https://github.com/gh-actions-governance/github-actions-requests), [secure-action-inputs](https://github.com/devops-actions/secure-action-inputs) |
| Pin workflow action dependencies to full commit SHAs where repository policy calls for it; use security and dependency checks and be deliberate about releases. | [Fork updater](https://github.com/gh-actions-governance/github-fork-updater), [load-runner-info](https://github.com/devops-actions/load-runner-info), [devops-actions shared workflows](https://github.com/devops-actions/.github) |
| Keep customer-specific selections, real data, generated reports, and credentials out of reusable public templates; use synthetic fixtures and opt-in or local processing where appropriate. | [Repository landscape template](https://github.com/devex-metrics/repo-landscape-template), [AI Engineering Fluency](https://github.com/rajbos/ai-engineering-fluency) |
| Prefer deterministic, documented outputs and explicit failures over silent partial success; keep contracts and tests aligned. | [Repository landscape CLI](https://github.com/devex-metrics/repo-landscape-cli), [MCP dependencies](https://github.com/devops-actions/mcp-dependencies) |
| Keep a shared core as the source of truth when exposing the same functionality through a CLI, extension, action, or service. | [MCP dependencies](https://github.com/devops-actions/mcp-dependencies), [Repository landscape CLI](https://github.com/devex-metrics/repo-landscape-cli) |
| Update documentation and generated runtime artifacts when the specific project's conventions require them. | [json-to-file](https://github.com/devops-actions/json-to-file) |

These examples are representative; they do not prove the same policy exists everywhere. In particular, repository-specific release commands, language versions, frameworks, and agent routing remain local decisions.

## Security and agent configuration

The guidance below describes practices observed in particular projects, not a claim that every repository enforces them. Inspect the target repository's current instructions and workflows before applying them.

### GitHub Actions security setup

Apply these practices when authoring or reviewing workflows; choose controls appropriate to the workflow and repository rather than assuming every example already enforces them.

- **Purpose of the check suite:** Build justified confidence that changes are not malicious and do not break existing usage. Combine security review and scanning with focused regression, compatibility, build and integration checks appropriate to the change; investigate failures and missing coverage instead of treating a green check as proof of safety.
- **Least privilege by default:** Declare restrictive workflow-level `permissions`, preferably `{}` when jobs can declare everything they need, or only the minimum read access shared by jobs. At the job level, explicitly grant only the scopes required by that job, such as `contents: read` for checkout. Job-level permissions replace the workflow-level set: include every scope the job needs, and avoid broad write permissions. Grant `id-token: write` only for jobs that need OIDC, and use short-lived, narrowly scoped credentials for cross-repository access. ([Shared actionlint workflow](https://github.com/devops-actions/.github/blob/main/.github/workflows/actionlint.yml), [dependency submission](https://github.com/devops-actions/.github/blob/main/.github/workflows/actions-dependencies.yml))
- **Scan untrusted event data early:** Use [secure-action-inputs](https://github.com/devops-actions/secure-action-inputs) before processing issue, comment or PR event payloads; ensure downstream jobs depend on the successful scan where appropriate. It flags patterns including invisible Unicode, shell and template injection, traversal and prompt injection. Blocking findings fail the step; some lower-confidence findings are warnings only. A clean scan is not proof of safety: pass untrusted values through environment variables or arguments, quote them, and validate them for their actual use instead of embedding expressions directly in shell scripts. Its optional PR/issue comments require write permissions; disable them if the job does not need them. ([Usage and severity](https://github.com/devops-actions/secure-action-inputs#severity-tiers-blocking-vs-warning))
- **Lint workflow changes:** Run [devops-actions/actionlint](https://github.com/devops-actions/actionlint) on workflows and relevant action definitions. Its v2 wrapper runs checksum-verified `jactionlint`; the default `correctness` profile is not the security-oriented `default` profile. Select the `default` profile or repository policy when security rules such as unpinned actions and missing permissions are desired. ShellCheck and Pyflakes checks only run when those tools are available. Lint is not a substitute for reviewing untrusted-data handling. ([Actionlint profiles](https://github.com/devops-actions/actionlint#profiles))
- **Isolate untrusted execution:** Do not combine untrusted PR code or candidate actions with privileged tokens, secrets or trusted runners. Review event triggers and checkout targets carefully, especially for privileged events such as `pull_request_target`; keep review, scanning and deployment privileges separated. Use disposable isolated runners for builds that execute untrusted Dockerfiles. ([Request-process guidance](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/AGENTS.md#L3-L16))
- **Reuse shared checks and observe runners:** [devops-actions/.github](https://github.com/devops-actions/.github) provides reusable action-linting, dependency, and OpenSSF Scorecard workflows. Use StepSecurity's `harden-runner`, pinned by full SHA. Sampled jobs use egress **audit** mode; audit is monitoring, not network blocking. ([Action lint](https://github.com/devops-actions/.github/blob/main/.github/workflows/actionlint.yml), [Scorecard](https://github.com/devops-actions/.github/blob/main/.github/workflows/rw-ossf-scorecard.yml))
- **Pin and update deliberately:** Sampled workflows pin external actions to full commit SHAs, usually with version comments; the [alternative marketplace Dependabot configuration](https://github.com/devops-actions/alternative-github-actions-marketplace/blob/main/.github/dependabot.yml) updates action pins. Pinning limits reference drift but is not proof that the pinned code is safe. These examples do not establish that every workflow is pinned or that an organization rule enforces it. ([Action-review skill](https://github.com/devops-actions/alternative-github-actions-marketplace/blob/main/.github/skills/github-action-security-review/SKILL.md))
- **Lock workflow dependencies where supported:** Use GitHub's `.github/workflows/actions.lock` and `gh actions-lock` where practical; commit and review generated lockfile changes alongside workflow updates, and use Dependabot where supported. Do not edit the generated lockfile by hand. It covers action dependencies, including transitive actions, for onboarded workflows; reusable workflow calls must still be pinned separately, and each reusable workflow is governed by its own repository's lockfile. A package-manager lockfile or dependency-submission workflow is not an Actions lockfile. AI Engineering Fluency has an [Actions lockfile](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/workflows/actions.lock) and [maintenance workflow](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/workflows/actions-lock.yml). ([GitHub lockfile documentation](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles), [setup and updates](https://docs.github.com/actions/how-tos/secure-your-work/lock-workflow-dependencies))
- **Layer supply-chain checks:** Dependency Review checks pull request dependency changes, and Scorecard publishes SARIF for code scanning. A workflow blocks merging only when applicable repository rules require it; do not assume the presence of a workflow proves branch protection is configured. ([Dependency Review](https://github.com/devops-actions/.github/blob/main/.github/workflows/dependency-review.yml), [Scorecard](https://github.com/devops-actions/.github/blob/main/.github/workflows/rw-ossf-scorecard.yml))
- **Scope automation privileges:** The shared Dependabot workflow separates metadata and write-capable jobs; eligible updates can be approved or auto-merged, while the marketplace caller documents human review of major updates. Dependency submission explicitly needs write and OIDC permissions. Review actual job permissions and triggers rather than assuming all jobs are read-only or that automation never merges. ([Dependabot workflow](https://github.com/devops-actions/.github/blob/main/.github/workflows/approve-dependabot-pr.yml), [caller](https://github.com/devops-actions/alternative-github-actions-marketplace/blob/main/.github/workflows/approve-dependabot-pr.yml), [dependency submission](https://github.com/devops-actions/.github/blob/main/.github/workflows/actions-dependencies.yml))
- **Report vulnerabilities responsibly:** The organization provides a [security policy](https://github.com/devops-actions/.github/blob/main/.github/SECURITY.md) for private vulnerability reporting.

### Action release policy

- Follow semantic versioning for our actions and release full `vMAJOR.MINOR.PATCH` versions; do not publish or move a major-only `v1` tag as a release.
- Use immutable releases. Include useful release notes and an SBOM with each action release; make the notes clear about user-visible changes, compatibility and security-relevant changes.
- The [shared release workflow](https://github.com/devops-actions/.github/blob/main/.github/workflows/rw-release-attestation.yml) illustrates creating a draft, generating release notes, packaging source and applicable action runtime files, adding SPDX and CycloneDX SBOMs and attestations, verifying assets, and only then publishing. When an immutable release needs correction, publish a new version rather than moving its tag or replacing assets.

### Reviewing and onboarding third-party actions

- Treat action code and issue content as untrusted. Trace workflow triggers, inputs, outputs, permissions, failure handling and cross-repository effects before making changes; keep candidate code and workflows away from privileged credentials. Use mocks or disposable fixtures first, and obtain authorization before live changes or executing candidate code. ([Request-process agent guidance](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/AGENTS.md#L3-L20))
- The request process combines manual review and automated checks; a label, successful scan or fork is not proof of approval or safety. It reports CodeQL coverage and partial/failed scans separately. Container scanning has defined coverage, and failed or invalid results are unavailable rather than zero findings; building a candidate Dockerfile requires an isolated runner. ([Request process and checks](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/README.md#L5-L10), [check limitations](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/README.md#L37-L45))
- An optional, commit-pinned action-review skill is used deliberately against an authorized local snapshot; it is not automatically invoked by the workflow. Treat its report as supplementary to scanners and human signoff, not an approval. Network lookups and scanners need separate authorization. ([Manual review guidance](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/README.md#L47-L75))

### Labels as security workflow triggers

Labels are explicit workflow signals, not evidence that a security review passed. These examples use **issue** labels; their names and effects are repository-specific.

| Label | Intended use | Implemented behavior |
|---|---|---|
| `security-check` | After initial manual review, start checking a requested action. | The request workflow extracts the action from the issue, runs checks and reports results. It also supports manual dispatch with an issue number. The current workflow subscribes to both `labeled` **and** `unlabeled` events and checks the label name, so removing this label can also trigger it. ([Request process](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/README.md#L5-L10), [scan trigger](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/.github/workflows/issue-labeled-as-security-scan.yml#L1-L27)) |
| `final-signoff` | Signal a human decision to proceed after reviewing results. | On an issue `labeled` event, the signoff workflow resolves the requested action, creates or reuses a fork in the configured destination, and posts a result. The label alone is not proof that required scans succeeded or that the selected revision was approved. ([Signoff workflow](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/.github/workflows/final-signoff.yml)) |
| `update-fork` | Request an update after reviewing incoming changes to a managed fork. | The fork updater responds to an issue `labeled` event and runs its update workflow. ([Updater process](https://github.com/gh-actions-governance/github-fork-updater/blob/HEAD/README.md), [update trigger](https://github.com/gh-actions-governance/github-fork-updater/blob/HEAD/.github/workflows/update-workflow.yml)) |

When designing a label-triggered security workflow, check the exact event action and label, restrict who can apply consequential labels through appropriate repository controls, and scope credentials to the job. Validate the target and current evidence independently, especially before forking, updating or granting access; a label or prior scan alone is not an authorization or a revision-bound approval. Handle reruns and missing or failed scans explicitly. These are recommended safeguards, not a claim that the example workflows already enforce all of them.

**Agent configuration approval:** The public main branches of [AI Engineering Fluency](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/workflows/guard-agent-config.yml) and [Jarvis](https://github.com/rajbos/Jarvis/blob/main/.github/workflows/guard-agent-config.yml) use a PR guard for changes to agent instructions, skills, prompts, MCP and APM configuration, and related paths. Jarvis's guard detects specified automation signals and requires an `agent-config-approved` label from a configured human approver for covered changes; the protected-path and automation rules differ by category. It rechecks on PR changes and label events, invalidates stale approval on new commits, reopening or base-branch changes, and checks label provenance and force-push timing. If automatic label removal fails, a human must remove and reapply it after review.

This is a **guardrail, not a complete security boundary**: detection can miss automation, and the PR can affect its workflow copy. Configure the check as required and verify repository rules independently; the workflow's existence alone does not establish enforcement.

### AI inputs and repository instructions

- **Instruction entry points:** Rob prefers a root `AGENTS.md` and an intentional migration from existing Copilot instructions. Existing repositories may instead have `AGENTS.md` pointing to `.github/copilot-instructions.md`, which in turn points to more specific instructions; follow the current repository's setup until a migration preserves the full applicable guidance. ([Jarvis](https://github.com/rajbos/Jarvis/blob/main/AGENTS.md), [AI Engineering Fluency](https://github.com/rajbos/ai-engineering-fluency/blob/main/AGENTS.md), [component instruction map](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/copilot-instructions.md))
- **Manage reusable agent guidance with Microsoft APM where practical:** Pin the source revision of imported skills or instructions, commit the APM manifest and lockfile, and use a frozen install for reproducible consumption. In the action-request example, generated install directories are not committed and installation does not itself execute or approve candidate actions. ([APM setup](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/README.md#L47-L73), [manifest](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/apm.yml))
- **Review APM updates as dependencies:** Inspect the proposed upstream revision and its instructions, update the manifest pin, regenerate the lockfile with the project-supported APM version, and review both the lockfile and installed-content diff before committing. Then use frozen installs to consume the reviewed result. The request repository documents this as a manual process; do not assume update automation exists in every project. ([Update guidance](https://github.com/gh-actions-governance/github-actions-requests/blob/HEAD/README.md#L74-L78))
- **Automated APM update example:** [Jarvis's Dependabot configuration](https://github.com/rajbos/Jarvis/blob/main/.github/dependabot.yml) groups weekly APM updates. Its documented flow updates the manifest and lockfile, but installed skill files still need `apm install` and review; `apm audit` helps identify stale installed content. Its [manifest](https://github.com/rajbos/Jarvis/blob/main/apm.yml) notes that a commit-pinned skill without release tags is checked with `apm outdated` rather than auto-bumped. Follow each repository's rules on whether generated skill files are committed, and apply the config guard to automated changes where it covers them.
- **Protect the agent's execution context:** Jarvis's generated repository-quality-improver workflow saves specified base-branch agent configuration and restores it before agent execution, including `.agents`, `.github` and `AGENTS.md`; inline agent and skill artifacts are restored separately. This protects that workflow's context from checked-out PR changes; it is not a general CI rule blocking all AI configuration edits. ([Save configuration](https://github.com/rajbos/Jarvis/blob/main/.github/workflows/repository-quality-improver.lock.yml#L233), [restore configuration](https://github.com/rajbos/Jarvis/blob/main/.github/workflows/repository-quality-improver.lock.yml#L561))
- **Guard untrusted workflow inputs:** AI Engineering Fluency documents a shared validator for selected user-controlled workflow text. It checks for specific invisible or bidirectional characters, HTML comments and control characters, then fails on findings. A sampled tool-name workflow invokes it before processing the issue body. The script analyzes at most the first 200,000 characters, and it only protects call sites that invoke it; it does not detect every prompt injection or establish that arbitrary text is safe. ([Validator](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/workflows/validate-input.sh), [workflow instructions](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/instructions/workflows.instructions.md), [example caller](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/workflows/check-toolnames.yml))
- **Scope matters:** The input validator checks selected event text; it is separate from the label-based guard on configuration changes.

### Data boundaries and safe discovery

- Keep reusable public templates free of customer-specific selections, credentials, snapshots, baselines and generated reports. The landscape template defaults to an empty selection and disabled publishing; its guidance describes scoped, short-lived GitHub App tokens for explicitly selected repositories. ([Template guidance](https://github.com/devex-metrics/repo-landscape-template/blob/HEAD/AGENTS.md#L1-L8))
- The landscape CLI requires explicit repository selection, reports access or rate-limit failures rather than silently presenting partial success, and treats publication as a caller decision. Handle report content and arbitrary names safely. ([CLI guidance](https://github.com/devex-metrics/repo-landscape-cli/blob/HEAD/AGENTS.md#L14-L26))
- For MCP dependency discovery, the project instructions specify static config reading without executing MCP server commands or making discovery network calls. Submitting the resulting dependency information is a separate capability, not a reason to run discovered tools. ([MCP dependency guidance](https://github.com/devops-actions/mcp-dependencies/blob/HEAD/.github/copilot-instructions.md#L3-L16))

### Agent-assisted pull request review

- **Help reviewers focus:** [AI Engineering Fluency's PR Risk Review](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/skills/pr-risk-review/SKILL.md) assesses the potential blast radius of a changeset, not whether it is bug-free. It collects the diff, changed paths and applicable repository instructions, computes a mechanical baseline, then has an agent explain risk factors and concrete checks for the reviewer. Consider reversibility, credentials, publishing, shared-code fan-out, data integrity and changed contracts rather than line count alone.
- **Make the result visible and advisory:** The [PR workflow](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/workflows/pr-risk-review.yml) reviews eligible known-contributor PRs, applies a `risk: low`, `risk: medium` or `risk: high` label, and updates a comment with the rationale. It is advisory, not merge approval or a replacement for human and security review. If the AI verdict is unavailable or invalid, the workflow falls back to a mechanical baseline with a visible warning; that fallback is not an AI review.
- **Protect the review from its input:** Review the PR's diff and text as untrusted data; run the collector, instructions and risk heuristics from the base revision, not the PR's changes. The workflow's own documentation notes that a same-repository PR can still alter the workflow copy, so this base-revision technique is not a complete security boundary. Its renderer sanitizes generated comment text. ([Risk skill](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/skills/pr-risk-review/SKILL.md), [workflow](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/workflows/pr-risk-review.yml))
- **Use focused reviewers where useful:** The repository also defines specialist reviewer agents, such as a [code-quality reviewer](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/agents/code-quality-review.agent.md), to offer scoped, actionable findings rather than duplicating every review perspective. Confirm native Copilot review is complete for the current head before treating an absence of comments as a result; the separate [review-readiness skill](https://github.com/rajbos/ai-engineering-fluency/blob/main/.github/skills/pr-review-readiness/SKILL.md) describes the checks and race conditions.

## Project landscape

**Scope:** publicly visible repositories among the application's configured projects at the time of review. Repositories whose visibility could not be verified are excluded. Multiple entries may point to different checkouts of the same repository; these are grouped below rather than treated as independent products. The inventory includes third-party projects, not a claim that Rob owns or authored them. It is not a census of every repository on GitHub or every historic chat/session.

Descriptions are based mainly on root READMEs and agent instructions from local checkouts. Local copies can differ in age or branch; links point to repositories, not necessarily to the exact reviewed revision. Projects without enough accessible documentation are labelled accordingly.

### GitHub Actions governance

The [gh-actions-governance organization](https://github.com/gh-actions-governance) groups a workflow for requesting, reviewing, hosting, and maintaining approved third-party actions.

| Owner | Repository | Overview |
|---|---|---|
| gh-actions-governance | [.github](https://github.com/gh-actions-governance/.github) | Organization profile and shared community context for the governance ecosystem. |
| gh-actions-governance | [github-actions-requests](https://github.com/gh-actions-governance/github-actions-requests) | Issue-based action requests, automated checks, human review, and controlled forking. |
| gh-actions-governance | [actions-marketplace](https://github.com/gh-actions-governance/actions-marketplace) | An internal marketplace/catalogue built from actions hosted in an organization. |
| gh-actions-governance | [github-fork-updater](https://github.com/gh-actions-governance/github-fork-updater) | Detects upstream changes in forks and supports a review-driven update process. |

### GitHub Actions, marketplaces, and developer tooling

The [devops-actions organization](https://github.com/devops-actions) contains individual actions, shared workflow assets, and marketplace and security tooling.

| Owner | Repository | Overview |
|---|---|---|
| devops-actions | [.github](https://github.com/devops-actions/.github) | Organization profile and shared reusable workflows, including security and release automation. |
| devops-actions | [repo-governance](https://github.com/devops-actions/repo-governance) | IssueOps-style governance examples. |
| devops-actions | [issue-comment-tag](https://github.com/devops-actions/issue-comment-tag) | Tags a person or team in an issue comment. |
| devops-actions | [action-get-tag](https://github.com/devops-actions/action-get-tag) | Maintained fork that extracts a pushed Git tag. |
| devops-actions | [azure-appservice-settings](https://github.com/devops-actions/azure-appservice-settings) | Maintained action for configuring Azure App Service settings. |
| devops-actions | [secure-action-inputs](https://github.com/devops-actions/secure-action-inputs) | Scans GitHub event payloads for injection and other suspicious content. |
| devops-actions | [variable-substitution](https://github.com/devops-actions/variable-substitution) | Maintained action for substituting variables in JSON, XML, and YAML files. |
| devops-actions | [load-available-actions](https://github.com/devops-actions/load-available-actions) | Discovers actions and reusable workflows available in an organization or user account. |
| devops-actions | [load-used-actions](https://github.com/devops-actions/load-used-actions) | Inventories actions used across organization workflows. |
| devops-actions | [load-runner-info](https://github.com/devops-actions/load-runner-info) | Reports organization or repository runner information and status. |
| devops-actions | [load-dependents-count](https://github.com/devops-actions/load-dependents-count) | Scrapes GitHub dependent-repository counts for an explicit list of repositories. |
| devops-actions | [actionlint](https://github.com/devops-actions/actionlint) | Action wrapper for linting GitHub Actions workflows. |
| devops-actions | [json-to-file](https://github.com/devops-actions/json-to-file) | Writes JSON to a file without shell string-escaping problems. |
| devops-actions | [alternative-github-actions-marketplace](https://github.com/devops-actions/alternative-github-actions-marketplace) | Alternative marketplace with a web frontend, API, VS Code extension, and MCP integration. |
| devops-actions | [github-actions-marketplace-news](https://github.com/devops-actions/github-actions-marketplace-news) | GitHub Pages news site for newly discovered and updated actions. |
| devops-actions | [github-copilot-pr-analysis](https://github.com/devops-actions/github-copilot-pr-analysis) | Action and CLI for analyzing PR activity and AI-assistance patterns. |
| devops-actions | [mcp-dependencies](https://github.com/devops-actions/mcp-dependencies) | Discovers MCP/APM configuration and reports dependencies to GitHub's dependency graph. |

Related personal projects:

| Owner | Repository | Overview |
|---|---|---|
| rajbos | [github-azure-devops-marketplace-extension-news](https://github.com/rajbos/github-azure-devops-marketplace-extension-news) | Scrapes GitHub Actions and Azure DevOps marketplaces for new and updated items. |
| rajbos | [actions-marketplace-checks](https://github.com/rajbos/actions-marketplace-checks) | Analyzes an actions dataset for metadata and security-related signals. |
| rajbos | [GitHub-ratelimit-research](https://github.com/rajbos/GitHub-ratelimit-research) | Samples GitHub API rate limits and visualizes history on a dashboard. |
| rajbos | [GHAzDo-widget](https://github.com/rajbos/GHAzDo-widget) | Azure DevOps dashboard widgets and tooling for GitHub Advanced Security alerts. |

### AI engineering, Copilot, and developer experience

| Owner | Repository | Overview |
|---|---|---|
| rajbos | [rajbos/ai-engineering-fluency](https://github.com/rajbos/ai-engineering-fluency) | Local-first AI tool usage and engineering-fluency analysis across editors and command-line tools. Configured checkouts have different historical names and may differ in revision. |
| rajbos | [rajbos/github-copilot-model-notifier](https://github.com/rajbos/github-copilot-model-notifier) | Detects changes to the documented Copilot model catalogue and publishes notifications. |
| rajbos | [rajbos/Jarvis](https://github.com/rajbos/Jarvis) | Personal desktop assistant with integrations and agent-session/PR visibility. |

#### DevEx metrics

| Owner | Repository | Overview |
|---|---|---|
| devex-metrics | [devex-metrics/devex-metrics](https://github.com/devex-metrics/devex-metrics) | Collects GitHub developer-experience metrics and produces reports and a dashboard. |
| devex-metrics | [devex-metrics/github-community-analysis](https://github.com/devex-metrics/github-community-analysis) | Analyzes community contributions from repository issues and discussions; description obtained from GitHub metadata. |
| devex-metrics | [devex-metrics/repo-landscape-cli](https://github.com/devex-metrics/repo-landscape-cli) | Portable, versioned repository inventory and offline HTML reporting engine. |
| devex-metrics | [devex-metrics/repo-landscape-template](https://github.com/devex-metrics/repo-landscape-template) | Public, inert template for independently operated private team deployments of the landscape CLI. |

### Knowledge sharing

| Owner | Repository | Overview |
|---|---|---|
| rajbos | [rajbos/rajbos.github.io](https://github.com/rajbos/rajbos.github.io) | DevOps Journal blog, built with Jekyll and GitHub Pages. |
| rajbos | [rajbos/rajbos](https://github.com/rajbos/rajbos) | GitHub profile repository; also contains personal Copilot guidance. |
