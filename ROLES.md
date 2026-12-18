# Program roles

Ryovx is currently a one-person company. The Founder, Chairman & CEO is the program owner and the only person who performs release work. The program owner sets [scope](SCOPE.md), maintains the [policy](POLICY.md), verifies release evidence, handles external compliance inquiries and approves or blocks distribution. The program owner also records time and resources, tracks corrective actions and runs the [program review](records/README.md).

The other roles below exist in the company but hold no program tasks today. They are listed so the boundary is explicit: release approval does not depend on them, and no work is assumed to be happening elsewhere.

| Role | Relationship to the program |
| --- | --- |
| Founder, Chairman & CEO | Owns compliance and performs and approves release work. |
| Chief Financial Officer | Serves as the in-house legal escalation route for license questions. This is a support role, not a release role. |
| Chief Content Officer | Has no assigned release or compliance tasks under the current program. |
| Software Developer | Develops software. This role has no assigned release or compliance tasks under the current program. |

## Awareness and competence

The program owner records review of the current policy, scope, [contribution policy](CONTRIBUTING.md) and relevant [release procedures](procedures/distribution.md). The record identifies the versions reviewed, the date, the program objectives, the expected work and the consequences of a missing release check.

Release competence covers tracing a component to its exact source, verifying the applicable license and notices, comparing the release package to its inventory, and knowing when to escalate. It is assessed against a real release of each shape the program handles: a source release whose installer copies only part of the tree, a binary download whose asset must carry its own notices, and a release whose component is resolved at install time rather than fixed by the tag.

The program owner performs this assessment himself and records the date, the releases used, the questions asked and the outcome. The record states that the assessment is self-administered and that no independent assessor took part. Do not infer competence from a title or the existence of a written procedure, and do not record an assessment that was not carried out. If another person is assigned program work later, complete the awareness and role-specific competence checks before relying on that person for the assignment.

## Legal escalation and resourcing

Record the available expertise and working escalation route privately. If a question exceeds the support available, keep the affected delivery blocked until the program owner obtains the appropriate review or changes the release. Record the time, resources and decisions for the actual scope; keep personal details and assessments out of this repository.
