# I46 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent herd manager. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I46-01 | Reproduce the main calculation | Opening 80 plus 6 entries less 3 exits gives 83. A transfer of five between pens changes neither total nor ownership. |
| I46-02 | Independently calculate census coverage | 80 of 83 expected tags seen gives 96.39 percent rounded. Unknown tags stay separate. |
| I46-03 | Challenge the animal register rule | Block duplicate active tags. Preserve the source evidence |
| I46-04 | Submit inconsistent group movement evidence | An internal transfer cannot change total headcount. Show the conflict to the assigned reviewer |
| I46-05 | Exercise the herd census control | Record unexplained missing tags for review. No unapproved change to the final record |
| I46-06 | Introduce a real-world exception | A missing tag prompts a recount and owner review instead of automatic disposal. |
| I46-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I46-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I46-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I46-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I46-11 | Group transfer across cutoff. Animals leave one site before the count and arrive at another after cutoff. Preserve the tag-level transfer manifest. | Report animals in transit once in the herd total. Do not count them as simultaneous residents of both sites. |

**Sign-off.** The farm recorder demonstrates the normal route and the herd manager checks the exception route. Reconcile headcount difference, unresolved transfers with the same source population. These are proposed tests. No software result is implied.
