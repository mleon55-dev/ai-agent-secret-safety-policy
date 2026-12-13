# AI Agent Secret-Safety Policy

A practical, adaptable policy for turning “don’t read secrets” into explicit safety rules for AI coding agents.

## Why this exists

Instructions and memory notes alone don’t enforce what an agent’s tools can access. This policy describes how to protect secret-bearing files and values, block risky operations before they run, and verify that the guard works.

## What’s included

[00-IMPORTANT-READ-FIRST-secret-safety.md](00-IMPORTANT-READ-FIRST-secret-safety.md) covers sensitive files and values, commands to block, safer metadata-only checks, incident response, and requirements for configuring and testing enforcement.

## Adapt it to your stack

The policy currently gives provider-specific examples for Vercel and Convex. Extend its blocked-command list and rules to cover the services in your own frontend, backend, and development stack, such as hosting, databases, authentication, storage, payments, CI/CD, and monitoring.

## Put it to work

1. Put the policy in your project’s docs/ folder if it has one; otherwise, the repository root is fine.
2. Link to it from the project’s agent instructions.
3. Configure the supported pre-execution controls for the agent tools you use, including shell and native file-search tools.
4. Test those controls with synthetic files and fake values. Confirm risky operations are blocked before execution and safe metadata checks still work.

## Important limitation

**This repository provides a policy document, not a ready-to-install guard.** The policy does not block commands by itself; enforcement depends on how you configure and test your specific agent and tools.

## Contribute an adaptation

If you extend the policy for another provider or agent tool, open an issue or pull request describing the coverage and synthetic tests. Don’t include real secrets, credential output, or environment-file contents.

## License

The policy and documentation are available under [Creative Commons Attribution 4.0 International](LICENSE). Please credit the author and indicate changes when sharing an adaptation.
