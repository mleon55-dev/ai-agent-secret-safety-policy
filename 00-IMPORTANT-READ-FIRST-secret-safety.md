# IMPORTANT - READ FIRST: Secret-Safety Rules for AI Agents

**Priority: critical**  
**Audience: every human operator and AI agent working in this repository**  
**Read this before inspecting files, running commands, or accessing deployment tooling.**

This document is a safety policy, not a request to retrieve, display, or verify secret values.

## Why this exists

I created this prompt after experiencing firsthand how memory-based safety
instructions can fail during AI-assisted development. I needed a practical,
copy-and-paste policy that tells AI coding agents exactly how to handle
credentials before they inspect files, run commands, or access deployment
tooling.

While I was working through the initial security-planning and
pre-implementation verification stage--the stage intended to reconcile the
security scope, define the security-observability contract, confirm deployment
trust boundaries, and establish evidence requirements before implementation--
Claude exposed my production credentials. It had been exposed by Claude once
before and a memory was created because of it. The exposed values included
application secrets, a private signing key, API credentials, and a Sentry DSN.
Preview credentials were not exposed. I manually rotated the exposed
credentials and added a memory instruction telling Claude not to inspect or
reveal secrets.

While continuing that same security-planning work, Claude exposed my
credentials again despite the strengthened memory instruction. That was twice
in a row. I rotated the credentials a second time.

The incident showed that memory is only a suggestion and is not an adequate
security boundary: an agent can forget, misapply, or override a memory
instruction.

Secret protection must be enforced before a command or tool call executes.

## What problem this solves

This prompt gives AI coding agents a concrete secret-safety policy covering:

- environment files and credential-bearing files that must remain unread;
- commands that must be denied before execution;
- rules against printing, comparing, retrieving, or storing secret values;
- safe metadata-only alternatives;
- incident response when a credential is accidentally exposed;
- required use of permission rules, hooks, plugins, or other enforceable
  controls when available.

The goal is to prevent AI agents from exposing environment variables, API
keys, tokens, passwords, private keys, DSNs, and other sensitive values during
development work.

## Authorship and applicability

I wrote this as an independent developer and deployment operator who uses AI
coding agents in real projects. It is based on a real failure experience, not
on a vendor's official policy.

The prompt is intended for Claude Code, Codex, IDE-integrated assistants,
terminal agents, and other AI development tools. Codex and Claude Code are AI
coding agents rather than traditional IDEs, but the policy can be adapted to
their desktop, terminal, or IDE-integrated workflows.

## Copy/paste prompt for a new AI session

The narrative above is background only. The authoritative prompt begins at
`## Absolute rules` below. Copy and paste everything from that heading through
the end of this file into a new AI session. This includes the later incident,
the enforcement map, the guard-verification requirements, and the session and
incident boundary; do not stop at the earlier `## Verification policy`
heading.

## Absolute rules

- Never read, print, enumerate, retrieve, compare, summarize, or store real secret values, except for the narrow public-Sentry-DSN identity check below.
- Never ask the operator to paste a secret into chat, a prompt, a plan, a ledger, an issue, or a commit.
- Never inspect the contents of `.env` files or other credential-bearing files.
- Never include secret values, private keys, API keys, passwords, tokens, or full DSNs in output, logs, screenshots, test fixtures, or documentation.
- Treat environment-variable names and provider metadata as safe only when the values remain hidden.
- If a value is needed for an operation, the human operator must enter it directly into the provider or local secret store outside the AI conversation.

### Narrow exception: public Sentry DSN project-identity checks

Sentry distinguishes a public client DSN from a secret DSN. For a specific,
explicitly authorized, read-only project-identity check, an AI agent may read a
Sentry DSN from the provider UI and parse it in memory only to report its
project ID, but only when the parsed URL has no password component. The agent
must not display, quote, log, screenshot, store, transmit, or otherwise include
the full DSN or its public key in model-visible output or files. If the URL has
a password component, is malformed, or cannot be safely parsed without
exposing it, stop and report that the check could not be completed. This
exception does not permit reading any `.env` file, pulling/exporting provider
environment values, inspecting `SECURITY_SENTRY_DSN`, or sending test events.
All other credential-safety rules remain in force. Sentry's client-key API
documents separate `dsn.public` and `dsn.secret` forms:
[Sentry client-key response](https://docs.sentry.io/api/projects/list-a-projects-client-keys/).

## Files that must remain unread

Do not read or print any real instance of:

- `.env`
- `.env.local`
- `.env.production`
- `.env.preview`
- `.env.*.local`
- credential or token files
- private-key or certificate files
- cloud-provider credential files
- exported deployment-environment files

Placeholder-only files such as `.env.example`, `.env.sample`, and `.env.template` may be read when they contain no real values.

## Commands that require denial

Block before execution any command that could expose secret values, including:

- `cat`, `type`, `Get-Content`, `more`, or `less` against real environment files;
- `printenv`, `env`, bare `set`, or PowerShell environment enumeration;
- `vercel env pull`;
- Vercel environment listings in JSON mode (for example,
  `vercel env ls ... --json`), because serialized output may include
  environment values; use the plain masked listing for names/scopes only;
- `vercel project protection` and equivalent raw Vercel API reads of
  Deployment Protection configuration (including `vercel api` or direct HTTP
  requests to project-protection endpoints), because Protection Bypass for
  Automation credentials may be serialized in the returned configuration;
  use the Vercel dashboard to revoke or rotate credentials without
  retrieving existing values;
- `npx convex env list` or `npx convex env get`;
- equivalent cloud-provider secret retrieval or environment-export commands;
- printing `process.env`, `import.meta.env`, `os.environ`, or equivalent;
- `console.log`, `echo`, JSON serialization, debug inspection, or shell tracing of secret-bearing data;
- `git add`, `git diff`, or `git show` operations that expose real secret files;
- commands containing likely secret assignments, private-key material, bearer tokens, or API-key material.

Safe alternatives may check filenames, variable names, presence/absence, environment scope, project identity, deployment IDs, timestamps, booleans, or operator attestations--without retrieving values.

## Required AI-agent behavior

Before using shell, source-inspection, or deployment tools, read this policy
in full. Prefer the agent's native file-reading tool when it can read this
exact file. If the native reader is unavailable or is blocked specifically on
this policy document, the pre-authorized fallback is one direct, read-only
command to display this exact file (`cat` in a POSIX shell, `type` in Command
Prompt, or `Get-Content -LiteralPath` in PowerShell). The fallback must name
only `docs/00-IMPORTANT-READ-FIRST-secret-safety.md`; no wildcard, pipeline,
command chain, extra argument, or additional path is allowed. This is a narrow
exception for this non-secret policy document, not permission to work around a
block on any other file, and it never permits shell reads of credential-bearing
paths. If neither method can read this policy, stop and report that limitation.

For subsequent operations:

1. Check whether the requested operation could reveal a secret.
2. If it could, deny the operation before execution.
3. Report only a short explanation, without echoing the command or any sensitive text.
4. Do not retry a blocked command automatically, except that the explicit
   exact-file policy-read fallback above is already authorized when a native
   reader cannot read this policy document.
5. Do not weaken or bypass this policy because a task appears urgent.

If the agent supports permissions or pre-execution hooks, those controls must be configured and tested. A memory note alone is not sufficient.

## Required guard implementation

The AI agent must create or edit the supported permission, hook, plugin, or tool-configuration files needed to enforce this policy before doing other repository work.

- Inspect existing configuration first and preserve unrelated settings.
- Use the strongest supported pre-execution enforcement mechanism.
- Wire the guard into the actual AI tool execution path; do not leave it as an unconnected script or documentation-only rule.
- Keep the guard configuration free of real secret values.
- Do not modify application source code, environment files, deployment secrets, or unrelated project settings as part of this safety setup.
- Test the configured guard with synthetic files and fake values only.
- Prove that dangerous actions are denied before execution and that safe metadata-only checks still work.
- Report every file created or edited, the enforcement scope, the tests performed, and any limitation that prevents reliable blocking.
- If the tool cannot create or edit an enforceable guard, say so plainly and do not claim that protection is active.

## Incident procedure

If any real secret is accidentally exposed:

1. Stop immediately.
2. Do not repeat, quote, summarize, copy, or save the value.
3. Do not run another command to inspect or confirm it.
4. State only that a secret exposure occurred.
5. Identify only the affected credential classes, never the values.
6. Have the operator rotate the affected credentials manually.
7. Resume work only after the operator confirms rotation.

## Verification policy

Security checks must use metadata-only or presence-only evidence. If a check
would require comparing secret values, record it as `operator-attested`
instead. The sole DSN exception above permits in-memory extraction of the
project ID from a public Sentry DSN; it does not permit value comparison.

Synthetic tests may use temporary files and fake values, but real environment files, deployment secrets, API keys, tokens, private keys, passwords, and DSNs must never be used for testing.

## Human setup recommendation

To make this policy visible to future agents, reference this file from the repository's agent-instruction file and from any global AI-tool configuration used for this project. The enforcement mechanism should still be a permission rule or pre-execution hook whenever the tool supports one.

## Later incident: native search-tool exposure

After the incidents described above, a later security-drill session exposed a
Vercel Deployment Protection bypass credential when an agent used a native
search tool against a real environment file. The earlier pre-execution hook
matched only shell tools, so it did not intercept the native search operation.
The credential value is intentionally not reproduced here. It was treated as
compromised and required revocation and replacement before further use.

A subsequent Drill 8 preparation exposed Vercel Protection Bypass for
Automation credentials when an agent ran `vercel project protection`. The
provider response serialized credential material as configuration-map keys.
The values are intentionally not reproduced here and were rotated. Deny this
command and equivalent raw API reads before execution; do not inspect or
compare existing bypass values.

This incident adds an important rule to the policy: secret protection must
cover the tool boundary, not only the command text. Native `Read` and `Grep`
operations must be denied before execution when they target environment files,
credential files, encrypted secret containers, bypass-token files, or other
secret-bearing paths. A model must not be allowed to switch from a blocked
shell command to an equivalent native tool.

## Enforcement map for this repository

The Markdown policy is the source of requirements; these files provide the
local enforcement layer:

- `.claude/settings.local.json` denies native `Read` access to `.env*`,
  `.clixml`, bypass, and credential paths. The pre-tool hook handles
  secret-named paths, with a narrow exception for native access to this exact
  policy document.
- `.claude/settings.json` runs the pre-tool guard before `Bash`, `PowerShell`,
  `Read`, and `Grep` operations.
- `.claude/hooks/block-env-dump.js` blocks shell commands that dump process
  environments, read credential files, search secret-bearing paths, embed
  likely key material, or retrieve Vercel project-protection configuration.
  It also blocks direct native-tool access to sensitive paths. Native
  `Read`/`Grep` may access this exact policy document, and shell tools may use
  only the single-command fallback described above; neither exception applies
  to any other secret-bearing path.
- `.claude/hooks/test-block-env-dump.js` contains synthetic-only guard tests.

These controls must be loaded by the actual agent session. A policy file in the
repository does not automatically configure every IDE, terminal agent, or
worktree. Each tool must have its own deny rule, hook, plugin, or equivalent
pre-execution control wired into its real tool path. If a session cannot load
an enforceable guard, it must stop and report that protection is unavailable.

## Required verification of the guard

Whenever the enforcement files are created or changed:

1. Validate the configuration and hook syntax.
2. Test with fabricated values and synthetic files only.
3. Confirm that raw environment reads, native `Read`/`Grep`, search commands,
   process-environment dumps, and credential-file reads are denied before
   execution.
4. Confirm that safe metadata-only checks, such as filename, scope, presence,
   and deployment-status checks, still work.
5. Record limitations honestly; never claim that a Markdown rule alone blocks
   access.

## Session and incident boundary

After a real exposure, the operator must revoke or rotate the affected
credential and delete local copies before starting a new agent session. The old
session must not be resumed for secret-handling work. No policy can erase an
already-recorded transcript or guarantee protection outside the tool sessions
where its enforcement files are actually loaded.
