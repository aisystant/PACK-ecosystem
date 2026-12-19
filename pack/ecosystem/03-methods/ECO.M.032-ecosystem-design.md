---
created: 2026-10-26
id: ECO.M.032
name: Intelligence Development Ecosystem Design
related:
- ECO.ARCH.001
- ECO.PRIN.001
s2r_families:
- F5
- F7
sota_status: hypothesis
status: active
summary: A method for describing how a new ecosystem works or redesigning an existing
  one. It covers participants, roles, streams, what requires payment, how recognition
  works, and how rules change. An independent reader can reconstruct the design without
  seeing the drafts.
title: Intelligence Development Ecosystem Design
type: method
---

# ECO.M.032: Intelligence Development Ecosystem Design

### Definition
A method for describing how a new ecosystem works or redesigning an existing one. It covers participants, roles, streams, what requires payment, how recognition works, and how rules change. An independent reader can reconstruct the design without seeing the drafts. This method complements ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)). ECO.M.007 explains how to connect the Components technically. This method explains who does what, what moves, and what requires payment.

### Purpose
Define how the ecosystem works before its design is spread across the Five Ecosystem Documents. Do not reduce the ecosystem to a set of resources or a product with a price tag.

### Forces
| Force | Tension |
|---|---|
| Complete description ↔ fast launch | It is tempting to complete all seven design Steps. If there is nothing to test yet, build the ecosystem around one product (ECO.D.005). |
| Reusable design ↔ local detail | A generic design makes it reusable. Organization-specific details make it workable. Use the test in section 5 to draw the line. |

### Inputs
| Input | Description | Required? |
|---|---|---|
| System of Interest | What improves, and for whom: a person, team, organization, community, society, or civilization | Yes |
| Working product | The core value the product already delivers | Yes |
| Principles | ECO.PRIN.001 (Intelligence Development Ecosystem Principles) or your own set of principles with a status for each | No |

### Steps
1. Name the System of Interest and the outcome that should change. State who notices the change and how.
2. List the participant types and four independent dimensions of their state: Mastery, membership, choice of AI Environment, and relationship with the Platform. Check that none of these dimensions becomes a ladder.
3. Describe Roles as functions, not as people. For each Role, state what it does and what authority it carries. List three ways to perform it: the participant does it, an AI agent does it, or another person does it.
4. Describe each stream: what moves, where it comes from, where it goes, and under what conditions. State who can see its current state.
5. Draw the line between paid and free access. Charge for what participants cannot take to their own agent without losing functionality. Make everything else openly available or provide it through an AI provider.
6. Describe how recognition works. State who has authority to grant it, which criteria are public, how independent the Verifier is, and how participants can take the record with them.
7. Describe how shared rules change. Name who maintains the shared sections and who owns each Domain. Explain how people submit proposals and where decisions are recorded.
8. Ask someone who has not seen the drafts to read the description and answer these questions: “Who does what? What moves? What requires payment? How do the rules change?” If the answers differ from the intended design, the description is not ready.

### Outputs
| Output | Description |
|---|---|
| Architecture document | Follows the example of ECO.ARCH.001 (Intelligence Development Ecosystem Architecture) |
| Record of the independent reading | Questions, the reader’s answers, and any discrepancies |
| Map of open questions | What remains undecided and who needs to decide it |

### Related Methods
ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)) follows this method and covers the technical design of connections. ECO.M.017 (Ecosystem-Led Growth (ELG)) complements it by covering growth through the ecosystem rather than its design. ECO.M.034 (Creating a Pack with SPF) precedes it and covers how to document the design as a Pack. ECO.M.012 (Ecosystem Health Metrics) covers ecosystem health metrics. The format draws on SPF 02 and 04.

### Key Distinctions
ECO.D.005 (Platform, product, and ecosystem); ECO.D.029 (three Systems); ECO.D.033 (a funnel is not a pipeline).

### Bias-Annotation
| Bias | Direction of distortion |
|---|---|
| Economics comes first | The author starts by asking what people pay for, then fits the Roles and streams to that answer. The method puts economics in Step 5, after the streams. |
| The design describes one organization rather than a reusable type | Specific products and prices creep into the generic description. In Step 8, test it with someone unfamiliar with the organization. |

### Failure Modes
Building an ecosystem without a product (ECO.FM.002, Ecosystem Operational Failure Modes); bringing back the ladder under another name; confusing funnels with the Role pipeline.

### SoTA Status
**Status**: `hypothesis`. **Basis**: The method has one application: it describes how this ecosystem works. It draws on ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)) and SPF 02. **Revision criterion**: A different author applies the method to a different ecosystem.

