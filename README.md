# AI Agent Secret-Safety Policy
A practical, adaptable policy for keeping secrets out of AI-assisted software development.
## What this repository contains
The policy document sets rules for sensitive files and values, commands that should be denied before execution, safe metadata-only checks, incident response, and the need to configure and test real enforcement controls.
## Adapt it to your stack
The examples currently name Vercel and Convex. They are provider-specific examples, not complete coverage for every stack. You are free to adapt the policy and its blocked-command list for any frontend, backend, or supporting service you use, including hosting, databases, authentication, payments, storage, CI/CD, and monitoring providers.
When adapting it, identify each provider's secret-reading, environment-export, credential-listing, and administrative commands. Keep safe metadata-only checks available. Wire the rules into the actual agent and tool paths you use, then test enforcement with synthetic files and fake values. A Markdown policy by itself does not block commands.
## Use and attribution
You may copy and adapt the policy under the license below. When sharing an adapted version, credit Michael Leon, link to the license, and indicate what you changed.
## License
Unless a file says otherwise, the documentation and policy text in this repository are licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE](LICENSE) for the notice and [the full license terms](https://creativecommons.org/licenses/by/4.0/legalcode).

## Where to place the policy

If the target project already has a `docs/` folder, consider placing the policy file there (for example, `docs/00-IMPORTANT-READ-FIRST-secret-safety.md`) and linking to it from the project’s agent instructions. If the project has no `docs/` folder, keeping the file at the repository root is fine.
