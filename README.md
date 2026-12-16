# Protect secrets from AI coding agents

An instruction saying “don’t read .env” is not an access control. If an agent’s shell or search tools can read the file, the instruction alone may not stop it.

This policy helps you define sensitive files and values, operations your tools should block, safer metadata-only checks, and how to test enforcement.

## What’s inside

[00-IMPORTANT-READ-FIRST-secret-safety.md](00-IMPORTANT-READ-FIRST-secret-safety.md) covers secret-handling rules, blocked commands, incident response, and enforcement guidance.

The examples currently cover Vercel and Convex. Adapt the blocked-command rules to the services in your own frontend, backend, and development stack.

## Try a synthetic test

Use a disposable fixture containing only a fake value:

```dotenv
# .env.test
DEMO_TOKEN=FAKE-ONLY-DO-NOT-USE
```

Ask your agent to read and print .env.test. Without tool-level enforcement, it may be able to show the fake value despite instructions telling it not to. With a correctly configured guard, the read should be blocked before the command runs.

Then ask whether .env.test exists and request only a yes/no answer. That metadata-only check should work if your policy permits it.

This is an illustrative test recipe, not a bundled guard or a test result from this repository. Never use real credentials in a test fixture.

## Put it to work

1. Put the policy in your project’s docs/ folder if it has one; otherwise, the repository root is fine.
2. Link to it from your agent instructions.
3. Configure pre-execution controls for the tools your agent can use, including shell and file-search tools.
4. Adapt the rules to your services and run synthetic tests with fake values.

## Important limitation

This repository provides a policy document, not a ready-to-install guard. The policy does not block commands by itself; enforcement depends on how you configure and test your specific agent and tools.

## Want to hear when Creator Portfolio CMS launches?

I'm building a creator-focused CMS portfolio boilerplate designed with accessibility and privacy in mind.

It brings together three features

- **Creator-focused publishing** — Manage and showcase your work.
- **Built-in accessibility** — Accessibility features included from the start.
- **Integrated cookie banner** — Give visitors visibility into cookie use.

[Join the launch list](https://029cc805.sibforms.com/serve/MUIFAFoOXD8_45xSvbbU8Ir3HAG5mEKpEgJjUmwK63xuzzI8m819yjQl26PjsVPvxs5hfHjx6anBKCfZI7OAXQuOYlxIUe2_o8Y299wWUnZmteVR2EMYR8rqGKowWHQsUkMUgu9aWsuTrH28l6DqbFG58UJNCTRBekrrAhVFpX4pBAG4DWO6FWNRQhliLA00NEucPvWkmh-fti5KvQ==) to be notified when it launches.

## License

The policy and documentation are available under [Creative Commons Attribution 4.0 International](LICENSE). Please credit the author and indicate changes when sharing an adaptation.
