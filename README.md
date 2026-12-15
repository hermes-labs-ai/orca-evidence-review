# Evidence Review for Orca

Check how much an AI evaluation tells you when cases are missing. Evidence Review adds the Hermes Labs MCP server to Orca so your coding agent can check coverage and calculate the range of possible pass rates.

## Install

In Orca 1.4.276 or later, turn on plugins in **Settings → Plugins**, find **Evidence Review** by **Hermes Labs**, and install and enable it. Review the Streamable HTTP address shown on approval. From the CLI you can also run `orca plugin install hermes-labs-ai/orca-evidence-review@v1.0.1`.

Under **Settings → MCP servers → From plugins**, enable `hermes-evidence-review` for the agent and workspace you want to use. Start a new session so it picks up the server. The endpoint requires no account or API key.

## Try it with sample counts

Ask your agent:

> Use the Hermes Evidence Review `assess_evidence_coverage` tool. An evaluation planned 100 cases, scored 80, and observed 72 passes. The planned roster is independently available and failures haven’t been inspected. Can this evaluation establish an overall 85% pass rate?

The observed cases passed at 90%. The full-set pass rate could be anywhere from 72% to 92%, with 20 outcomes missing. The scores alone cannot establish the 85% target. The bounds assume one equally weighted pass/fail result per planned case.

Send only aggregate counts, flags, and categories to the hosted server. Keep raw reports, traces, credentials, and personal information out of tool calls. The server returns read-only results and does not submit a brief or make a purchase.

[Tool reference and examples](https://hermes-labs.ai/agentic/hermes-evidence-review/README.md) · [Privacy policy](https://hermes-labs.ai/privacy)

Apache-2.0 covers this Orca adapter. The hosted server is licensed separately.
