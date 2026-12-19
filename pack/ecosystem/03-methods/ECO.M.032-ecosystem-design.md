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
summary: A Method for describing how to structure a new ecosystem or restructure an
  existing one. It covers participants, Roles, Flows, the boundary between paid and
  open access, recognition, and how rules change. An independent reader can reconstruct
  the design without seeing the author's drafts.
title: Intelligence Development Ecosystem Design
type: method
---

# ECO.M.032: Intelligence Development Ecosystem Design

### Definition
A Method for describing how to structure a new ecosystem or restructure an existing one. It covers participants, Roles, Flows, the boundary between paid and open access, recognition, and how rules change. An independent reader can reconstruct the design without seeing the author's drafts. This Method complements ECO.M.007 (Platform Design). M.007 answers “How do we connect the Components?” This Method answers “Who does what, what flows, and what costs money?”

### Purpose
Keep the ecosystem from being described as a collection of resources or as a product with a price tag. Document how it works before that description is spread across the Five Ecosystem Documents.

### Forces
| Force | Tension |
|---|---|
| Completeness ↔ speed of launch | It is tempting to complete all Steps 1–7, but when there is nothing to test at the ecosystem level, build around a single product (ECO.D.005) |
| Reusable model ↔ local specifics | A reusable model lets others apply the design elsewhere. Local details make it work for a particular organization. Use the test in section 5 to draw the line |

### Inputs
| Input | Description | Required? |
|---|---|---|
| System of Interest | What improves and for whom: a person, team, organization, community, society, or civilization | Yes |
| Working product | The core value the product already delivers | Yes |
| Principles | ECO.PRIN.001 or your own set of principles with explicit statuses | No |

### Steps
1. Name the System of Interest and the outcome that should change. State who notices the Change and how.
2. List the participant types and the four independent axes of their state: Mastery, membership, AI Environment option, and relationship with the Platform. Check that none of the axes is treated as a ladder.
3. Define Roles by their functions, not by the people who fill them. State what each Role does and what authority it has. List three ways to perform each Role: the participant does it, an AI agent does it, or another person does it.
4. Describe each Flow: what moves, where it comes from, where it goes, and under what conditions. State who can see the state of each Flow.
5. Draw the boundary around paid access: identify what users cannot move to their own agent without losing functionality. Make everything else openly available or provide it through an AI provider.
6. Describe how recognition works: who has authority to grant it, what public criteria apply, how the Verifier stays independent, and how participants can take the record with them.
7. Describe how shared rules change. Identify who maintains the shared sections, who owns each Domain, how people submit proposals, and where decisions are recorded.
8. Test the description with an independent reader who has not seen the drafts. Ask: “Who does what? What flows? What costs money? How do the rules change?” If the answers differ from the intended design, the description is not ready.

### Outputs
| Output | Description |
|---|---|
| Architecture Document | Follows ECO.ARCH.001 |
| Independent Reading Record | Questions, the reader's answers, and discrepancies |
| Open Questions Map | What remains unresolved and who is responsible for resolving it |

### Related Methods
ECO.M.007 (follows: technical design of connections), ECO.M.017 (complements: growth through the ecosystem rather than ecosystem structure), ECO.M.034 (precedes: documenting the design as a Pack), ECO.M.012 (health metrics). The format draws on SPF 02 and 04.

### Key Distinctions
ECO.D.005 (Platform, product, ecosystem); ECO.D.029 (three Systems); ECO.D.033 (a funnel is not a pipeline).

### Bias-Annotation
| Bias | Direction of distortion |
|---|---|
| Economics first | The author starts by asking what people pay for and shapes the Roles and Flows to fit the answer. This Method puts the economics in Step 5, after the Flows |
| Designing for one organization instead of a reusable model | Specific products and prices creep into the reusable description. In Step 8, test it with someone who does not know the organization |

### Failure Modes
Building an ecosystem without a product (ECO.FM.002); bringing back the ladder under a different name; confusing funnels with the Role pipeline.

### SoTA Status
**Status**: `hypothesis`. **Basis**: One application, which describes how this ecosystem works. The Method draws on ECO.M.007 and SPF 02. **Revision criterion**: A different author applies the Method to a different ecosystem.

