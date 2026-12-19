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
summary: A method for describing how a new or redesigned ecosystem works. It covers
  participants, roles, flows, what requires payment, recognition, and how rules change.
  An independent reader can reconstruct the design without seeing the drafts.
title: Intelligence Development Ecosystem Design
type: method
---

# ECO.M.032: Intelligence Development Ecosystem Design

### Definition
A method for describing how a new or redesigned ecosystem works. It covers participants, roles, flows, what requires payment, recognition, and how rules change. An independent reader can reconstruct the design without seeing the drafts. It complements ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)). ECO.M.007 explains how to connect components technically. This method explains who does what, what moves through the ecosystem, and what requires payment.

### Purpose
Avoid describing the ecosystem as just a set of resources or a product with a price tag. Capture how it works before spreading the description across the Five Ecosystem Documents.

### Forces
| Force | Tension |
|---|---|
| Completeness ↔ speed of launch | It is tempting to complete all of steps 1–7, but if there is nothing to test yet, build the ecosystem around a single product (ECO.D.005). |
| Generic ↔ local | A generic model makes the design reusable. Organization-specific details make it usable in practice. Use the test in section 5 to draw the line. |

### Inputs
| Input | Description | Required? |
|---|---|---|
| System of Interest | What improves and for whom: a person, team, organization, community, society, or civilization | Yes |
| Working product | The core value that already exists | Yes |
| Principles | ECO.PRIN.001 (Intelligence Development Ecosystem Principles) or your own set of principles with explicit statuses | No |

### Steps
1. Name the System of Interest and the outcome that needs to change. Specify who notices the change and how.
2. List the participant types and the four independent axes that describe their status: mastery, membership, type of AI environment, and relationship with the Platform. Check that none of the axes becomes a ladder.
3. Describe roles as functions, not as people. Specify what each role does and what authority it has. Name three ways to perform each role: the participant, an AI agent, or another person.
4. Describe the flows: what moves, where it comes from, where it goes, and under what conditions. For each flow, name who can see its status.
5. Draw the payment boundary. Charge only for what participants cannot move to their own agent without losing functionality. Make everything else openly available or provide it through an AI provider.
6. Describe how recognition works: who can grant it, what public criteria they use, how independent the verifier is, and how recipients can take the record with them.
7. Describe how shared rules change. Identify who maintains the shared sections and who owns each domain. Explain how people submit proposals and where decision makers record their decisions.
8. Test the description with an independent reader who has not seen the drafts. Ask who does what, what moves, what requires payment, and how rules change. If the answers differ from the intended design, the description is not ready.

### Outputs
| Output | Description |
|---|---|
| Architecture Document | Follows the example in ECO.ARCH.001 (Intelligence Development Ecosystem Architecture) |
| Independent Reading Record | Questions, the reader's answers, and discrepancies |
| Open Questions Map | Unresolved questions and who needs to resolve them |

### Related Methods
ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)) follows this method and covers the technical design of connections. ECO.M.017 (Ecosystem-Led Growth (ELG)) complements it by addressing growth through the ecosystem rather than its structure. ECO.M.034 (Creating a Pack with SPF) follows this method and covers formalizing the design as a Pack. ECO.M.012 (Ecosystem Health Metrics) covers ecosystem health. Format sources: SPF 02 and 04.

### Key Distinctions
ECO.D.005 (Platform, product, ecosystem); ECO.D.029 (three systems); ECO.D.033 (a funnel is not a pipeline).

### Bias-Annotation
| Bias | Direction of distortion |
|---|---|
| Economics first | The author starts by asking what people pay for, then adjusts the roles and flows to fit the answer. The method puts payment in step 5, after the flows. |
| Designing the organization instead of the generic model | Specific products and prices creep into the generic description. In step 8, test the description with someone who does not know the organization. |

### Failure Modes
Build an ecosystem without a product (ECO.FM.002, Ecosystem Operational Failure Modes); bring back a ladder under a different name; confuse funnels with the role pipeline.

### SoTA Status
**Status**: `hypothesis`. **Basis**: One application, which describes how this ecosystem works. The method draws on ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)) and SPF 02. **Revision criterion**: A different author applies the method to a different ecosystem.

