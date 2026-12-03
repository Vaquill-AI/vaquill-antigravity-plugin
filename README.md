# Vaquill AI US Statutes and Case Law

Vaquill AI is a legal data lab for AI. This plugin gives Antigravity US statutes
and regulations, each linked to its official government source where one can be
published, and court opinions, dockets and judges.

## Setup

1. Install the plugin.
2. When the server connects, sign in with your Vaquill AI account in the browser.
   Accounts are created at [app.vaquill.ai](https://app.vaquill.ai/auth/signup).

Install from this repository:

```bash
agy plugin install https://github.com/Vaquill-AI/vaquill-antigravity-plugin
```

Calls use credits on your account. New accounts include free credits.

## What is included

| Part | Purpose |
| --- | --- |
| MCP server `us-law` | Read-only tools over Streamable HTTP with OAuth sign-in |
| Skill `us-law-research` | Search, read and cite statutes, regulations and cases |
| Skill `verify-citations` | Check citations and quotations against source text |
| Skill `check-code-against-law` | Compare legal rules in your code with current law |

## Covered

US Code, Code of Federal Regulations, Federal Register, state codes, state
regulations, constitutions, court rules, session laws, federal rulemaking, agency
guidance, and US case law. See the
[coverage page](https://www.vaquill.ai/docs/api-guide/coverage).

## Example requests

- "Resolve 42 U.S.C. 1983 and show its text"
- "Compare the data breach notice deadlines in California, New York and Texas"
- "Find the Supreme Court decision at 410 U.S. 113 and list the cases that cite it most"

## Privacy

The tools receive only what the agent puts in a call. Do not send confidential
documents. [Privacy](https://www.vaquill.ai/privacy) and
[terms](https://www.vaquill.ai/terms).

Results are research data, not legal advice.

## Support

[vaquill.ai/support](https://www.vaquill.ai/support) or contact@vaquill.ai.
