# AAIF review context: AGNTCY and the registry proposals

## Context for Erik and John

This note captures a proposed response to a question raised by AAIF representatives during the AGNTCY project-approval discussion. The question concerns how AGNTCY Directory and OASF relate to three other proposals submitted to AAIF:

- [#29 — MCP Gateway Registry](https://github.com/agentic-ai-foundation/aaif/issues/29)
- [#59 — Agentic Resource Registry](https://github.com/agentic-ai-foundation/aaif/issues/59)
- [#75 — ai-registry](https://github.com/agentic-ai-foundation/aaif/issues/75)

The key message is that AGNTCY is not seeking to duplicate, displace, or compete with these projects at the level of their specific modules. The proposals address related parts of a broader agentic ecosystem, and there are opportunities for them to complement one another through shared interfaces, reusable metadata, common schemas, discovery, and interoperability.

The response should acknowledge the areas of adjacency clearly while distinguishing the projects' respective responsibilities. It should also invite direct technical engagement with the relevant maintainers rather than imply that alignment or integration has already been agreed.

**Perspective note:** The proposed reply below is framed as an AGNTCY response. Any separate observation about libp2p should be clearly attributed to libp2p as an independent AAIF Associate Member—not presented as a commitment or official position on behalf of AGNTCY.

---

## 1. Proposed GitHub comment (Markdown)

Hi Manik,

Thanks for highlighting these proposals. We've taken a look at #29, #59 and #75, and see them as addressing complementary aspects of the broader agentic discovery and registry ecosystem.

From AGNTCY's perspective:

- **MCP Gateway Registry (#29):** Focuses on enterprise MCP/A2A access, gateway capabilities, security, policy enforcement and registry federation. AGNTCY Directory could complement this through distributed discovery and standardized resource descriptions.
- **Agentic Resource Registry (#59):** Focuses on managing the lifecycle of agentic resources, including versioning, distribution across agent harnesses and usage insights. There are interesting opportunities to align resource descriptions and discovery while keeping these responsibilities distinct.
- **ai-registry (#75):** Its focus on an open registry specification and interoperable artifact metadata is particularly interesting. We would welcome exploring how its metadata model could align with OASF and existing discovery standards.

AGNTCY's Directory and OASF focus on distributed discovery and interoperable descriptions of agents, MCP servers, skills and other capabilities, alongside complementary infrastructure for identity, secure communication and observability.

Rather than viewing these efforts as competing approaches, we believe there is an opportunity to identify common interfaces, reusable schemas and interoperability pathways across them.

We would be very happy to engage with the respective maintainers on a joint technical discussion, particularly around OASF, ARD, registry interoperability and federation.

Our goal is to help strengthen the overall AAIF ecosystem, encourage reuse, and make it easier for these projects to work together.

Thanks again for bringing this up!

---

## 2. Letter-style version (for easy reading)

Hi Manik,

Thank you for bringing these proposals to our attention. We have reviewed proposals #29, #59 and #75, and see them as complementary efforts addressing different aspects of the broader agentic discovery and registry ecosystem.

The MCP Gateway Registry (#29) appears focused on enterprise MCP/A2A access, gateway capabilities, security and policy enforcement, as well as registry federation. AGNTCY Directory can complement this work through distributed discovery and standardized descriptions of resources.

The Agentic Resource Registry (#59) focuses on the lifecycle of agentic resources, including versioning, distribution across agent harnesses and usage insights. We see potential to align resource descriptions and discovery mechanisms while keeping lifecycle management and discovery as distinct responsibilities.

The ai-registry proposal (#75), with its emphasis on an open registry specification and interoperable artifact metadata, is another valuable opportunity for collaboration. We would welcome exploring how its metadata model could work alongside OASF and existing discovery standards.

AGNTCY Directory and OASF are focused on distributed discovery and interoperable descriptions of agents, MCP servers, skills and other capabilities. They sit alongside other AGNTCY infrastructure for identity, secure communication and observability.

We do not see these efforts as competing approaches or as a reason to consolidate distinct projects into a single implementation. Instead, we believe the AAIF ecosystem can benefit from shared interfaces, reusable schemas and practical interoperability pathways, while each project retains its own scope, maintainers and technical direction.

We would be glad to engage with the maintainers of these proposals in a joint technical discussion, particularly around OASF, ARD, registry interoperability and federation. The broader goal is to strengthen the AAIF ecosystem, encourage reuse and make it easier for independently developed projects to work together.

Thanks again for highlighting these opportunities.

Best regards,

John

---

## 3. Optional independent libp2p context

If useful in the surrounding discussion, the libp2p perspective can be stated separately and explicitly attributed:

> One additional point from the libp2p side: libp2p is an independent project and an AAIF Associate Member, and its networking capabilities are already used within AGNTCY, including in the Directory's peer-to-peer discovery infrastructure. We see this as a positive example of independently developed open-source projects complementing one another. We would welcome opportunities to contribute to technical discussions on reusable infrastructure and interoperability, while respecting each project's independent governance and technical direction.

This paragraph is optional and should remain separate from the AGNTCY response so that it does not imply libp2p is speaking for AGNTCY, or that either project is making commitments on behalf of the other.

---

## Suggested framing

The central point to convey to AAIF reviewers is:

**AGNTCY is complementary to the other proposals, not a competing umbrella intended to absorb or replace them.** The projects may touch adjacent discovery, metadata or registry concerns, but their specific goals and responsibilities differ. AAIF can help these independently maintained efforts interoperate through shared conventions and technical collaboration without requiring them to become one project or one implementation.
