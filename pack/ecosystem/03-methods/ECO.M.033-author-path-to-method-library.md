---
created: 2026-10-26
id: ECO.M.033
name: Author's Path to the Method Library
related:
- ECO.ARCH.001
- ECO.PRIN.001
s2r_families:
- F8
sota_status: hypothesis
status: active
summary: A method for turning an author's way of working into a Method Library entry
  that others can find and use while preserving authorship, version, and license.
title: Author's Path to the Method Library
type: method
---

# ECO.M.033: Author's Path to the Method Library

### Definition
A method for turning an author's way of working into a Method Library entry that others can find and use while preserving authorship, version, and license.

### Purpose
Enable someone else to verify and apply a Method that works for its author without losing track of the source.

### Forces
| Force | Tension |
|---|---|
| Open submissions ↔ trust in the entry | Accept submissions from anyone, but show readers who checks the Method and how. |
| Single source of truth ↔ reader convenience | The author retains the Method. The Method Library stores its metadata and a link to the source. |

### Inputs
A Method in any form (text, procedure, or Practice), its owner and version, and its license.

### Steps
1. Check that the submission describes a Method: it is repeatable, can be described, has inputs and outputs, and does not depend on a specific tool. A scenario with numbered steps is not a Method.
2. Use the SPF method card Template to describe the Method: definition, purpose, inputs, outputs, Roles, Distinctions, common mistakes, and status.
3. Specify the search facets: Domain, what the Method acts on, who performs it, when it applies, and what result it produces. Record the source level separately.
4. Identify the owner, version, and license. Pin the version.
5. Submit the entry to the Method Library in a pull request. The maintainer checks the format, owner, version, and license and confirms that the entry contains no prohibited content.
6. Assign a trust level: unchecked, method card checked, field evidence available, or external source with a link.
7. Collect evidence of use: who applies the Method, under what conditions, and with what result. Update the trust level.

### Check
An independent reader uses the entry to find the author, version, license, scope of applicability, and trust level without contacting the author. The reader then applies the Method and reports the result. Report any discrepancy between the result and the description to the author.

### Outputs
A Method Library entry that links to the author's source, a method card in the author's Pack, and a record of the trust level.

### Related Methods
ECO.M.034 (creating the Pack that holds the Method), ECO.M.032, ECO.M.017 (sharing Methods through the ecosystem), SPF (method card Template).

### Key Distinctions
Method ≠ method description ≠ Role Performer ≠ work. A method description does not prove that anyone applies the Method. A Method Library entry is not a copy of the Method.

### Bias-Annotation
| Bias | Direction of distortion |
|---|---|
| Readers mistake a description for evidence | A polished card makes the Method look verified. The trust level shows what evidence exists. |
| Authors document what is easy to describe | Methods that are hard to formalize stay out of the Method Library. |

### Failure Modes
Copying someone else's compilation instead of linking to the source; omitting the version; accepting “the Method helped” as evidence without checking it.

### SoTA Status
**Status**: `hypothesis`. **Basis**: The Method Library project proposes version 2. The October 23 decisions stand, and the schema design remains incomplete. **Revision criterion**: The first external author completes the full process.

