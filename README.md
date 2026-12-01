# Agentic AI Third-Party Risk Toolkit for Community Banks and Credit Unions

An open, practical toolkit to help U.S. community banks and credit unions assess and manage the third-party risk of AI agents and the Model Context Protocol (MCP) servers and tools those agents connect to.

> Status: v0.1 draft of the risk mapping is available ([read it here](mapping/v0.1-risk-mapping.md)). Feedback and contributions are welcome.

## The problem

AI agents do more than answer questions. They call tools, read data and take actions through integrations such as MCP servers. Each of those integrations is a third party with access to bank systems and data.

- MCP servers and agent frameworks had dozens of published vulnerabilities in 2026, including design-level flaws affecting widely used SDKs.
- A bank that connects an agent to a vulnerable tool owns that risk, whatever the tool's vendor decides to fix.
- U.S. banking regulators proposed new interagency third-party risk management guidance in September 2026, alongside a dedicated guide for community banks. Updated model risk guidance (SR 26-2) followed in April 2026.
- Large banks have teams to work through this. Community banks and credit unions usually do not, and they have little leverage over AI and tool vendors.

Existing resources cover parts of the picture: the OWASP Top 10 for Agentic Applications, the OWASP MCP Top 10, and general MCP vetting checklists. None of them translates agentic AI risk into the third-party risk management language that bank examiners and small-institution risk teams already use.

## What this toolkit provides

| Component | Purpose | Status |
| --- | --- | --- |
| [Risk mapping](mapping/v0.1-risk-mapping.md) | Maps agentic AI and MCP risks (OWASP Agentic Top 10, OWASP MCP Top 10) to the third-party risk lifecycle in the proposed interagency guidance | Draft v0.1 |
| [Agent visibility](mapping/v0.1-risk-mapping.md#part-3-minimum-visibility-over-agents) | The minimum a bank should be able to see about its agents (tool calls, tool changes, idle agents, unusual behaviour) using the SIEM it already runs | Draft v0.1 |
| Risk tiering | A simple way to decide how much scrutiny an agent tool needs, based on the data it touches and the actions it can take | Planned |
| Evidence requirements | What to ask vendors for at each tier, and what counts as acceptable evidence | Planned |
| Assessment questionnaire | A short, bank-ready questionnaire for MCP servers and agent tools | Planned |
| Detection rules | Ready-to-use SIEM detection rules for agent and MCP activity | Planned |
| Shared assessment model | How several small institutions could pool assessments of common tools | Planned |

## Who it is for

- Risk, compliance and information security staff at community banks and credit unions
- Internal and external auditors reviewing AI adoption
- Vendors who want to show banks their agent tools are safe to adopt

## Principles

- **Practical over theoretical.** Every item should be usable by a small team without specialist AI staff.
- **Proportionate.** Scrutiny scales with the data and actions a tool can reach.
- **Mapped to what institutions already follow.** Regulatory guidance and established frameworks, not a new vocabulary.
- **Open.** Free to use and adapt.

## Roadmap

1. v0.1: Risk mapping and minimum agent visibility (draft available)
2. v0.2: Risk tiering and evidence requirements
3. v0.3: Assessment questionnaire
4. v0.4: SIEM detection rules and the shared assessment model

## Contributing

Feedback from bank and credit union practitioners, auditors and AI security specialists is especially valuable. The [risk mapping](mapping/v0.1-risk-mapping.md) ends with open questions; answers to any of them are welcome. Open an issue or a pull request, or get in touch.

## Disclaimer

This is an independent community project. It is not legal or regulatory advice, and it is not affiliated with or endorsed by any regulator, OWASP, or my employer. Always refer to the official guidance from your regulator.

## Author

Moeez Baig, Information Security Manager (AI/LLM security, GRC and third-party risk)
LinkedIn: [linkedin.com/in/moeezbaig](https://linkedin.com/in/moeezbaig)

## License

Content is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
