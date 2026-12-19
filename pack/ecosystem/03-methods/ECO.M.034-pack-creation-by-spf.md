---
created: 2026-10-26
id: ECO.M.034
name: Creating a Pack with SPF
related:
- ECO.ARCH.001
- ECO.PRIN.001
s2r_families:
- F8
sota_status: current
status: active
summary: A method for authors or teams to formalize domain knowledge in a Pack that
  follows the SPF format and includes Distinctions, entities, Methods, and common
  mistakes.
title: Creating a Pack with SPF
type: method
---

# ECO.M.034: Creating a Pack with SPF

### Definition
A method for authors or teams to formalize domain knowledge in a Pack that follows the SPF format and includes Distinctions, entities, Methods, and common mistakes.

### Purpose
Give ecosystem participants a Knowledge Domain of their own that works with shared Packs and that an AI agent can read.

### Forces
| Force | Tension |
|---|---|
| Formal structure ↔ meaningful content | The agent needs structure to read the Pack, but filling it in for its own sake obscures the meaning |
| Own knowledge ↔ subscription to external knowledge | The Pack records facts about the author's work and references external collections instead of copying them |

### Inputs
The Domain and its boundary (what part of the world the Pack describes); source materials; access to SPF and FPF.

### Steps
(The normative SPF process defines the steps for developing the content in stages 01–11. This Method adds two things that SPF does not cover: the criteria for connecting the Pack to the ecosystem and the Pack maintainer's responsibilities.)
1. Choose the Domain and justify its boundary (SPF 01).
2. Describe the context: what is in scope, what is out of scope, and who owns the Domain (SPF 02).
3. Establish Distinctions before collecting information (SPF 03).
4. Identify entities, take in source materials, and formalize the Knowledge. Extract Methods, products, and common mistakes, and document the current state of the Knowledge (SPF 04–09).
5. Maintain the map and the Review cycle (SPF 10–11).
6. Identify the Pack maintainer and the Domain owners. Document how to change shared rules (section 6 of the Architecture).
7. Meet the criteria for connecting the Pack to the ecosystem: an independent agent can read the Pack without consulting drafts and restate its boundary, Distinctions, and Methods. The Pack identifies its content owner and version and contains no copies of external collections.
8. Connect the Pack: add it to the ecosystem map, grant read access, and announce who maintains it.

### Check
An independent agent reads the Pack without consulting drafts and answers: What is in scope? What is out of scope? Who owns the Domain? What Methods and common mistakes does the Pack describe? Send any discrepancies back to the author before connecting the Pack.

### Outputs
A Pack in SPF format; a record of who maintains it; a record of its connection to the ecosystem.

### Related Methods
ECO.M.033, ECO.M.032, ECO.M.007, and ECO.M.017 (ecosystem context); SPF 01–11.

### Key Distinctions
Start with Distinctions, not with information (SPF 00).

### Bias-Annotation
| Bias | Direction of distortion |
|---|---|
| Collecting information before establishing Distinctions | Sources seem relevant until you define the boundaries |

### Failure Modes
The Pack copies an external collection or confuses the Domain with the organization.

### SoTA Status
**Status**: `current`. **Basis**: the normative SPF process, stages 01–11. **Revision criterion**: a Change to SPF.

