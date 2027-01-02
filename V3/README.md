# ERP Standard V3.0 · Industry reference library

[ප්‍රධාන ලේඛනය](../README.md) · [Industries 60](../Industries/README.md) · [V2 process maps](../V2/README.md)

## ඔබට අවශ්‍ය කොටස තෝරන්න

| අවශ්‍යතාව | මුලින් බලන්න |
|---|---|
| අලුත් ව්‍යාපාරයක් ගැන තේරුම් ගැනීම | [Industry directory](../Industries/README.md) |
| Industry එකක විශේෂ වැඩ සහ අදාළ පොදු modules සොයන එක | [Submodules 180](Submodules.md) · [Core reuse](Reuse.md) |
| එකම සමාගමට industries කිහිපයක් යොදන එක | [Worked combinations](Combinations.md) |
| වාර්තා සහ ගණනය කිරීම් පරීක්ෂා කිරීම | [Industry metrics](Metrics.md) · [Shared algorithms](../V2/Controls.md) |
| පද්ධතියේ කොටස්, දත්ත, permissions සහ integrations | [Architecture and ownership](Architecture.md) · [Permission directory](../Design/Permissions.md) |
| AI සහ automation භාවිත කළ හැකි තැන් | [Automation decisions](Automation.md) |
| UI, testing, performance සහ recovery | [Acceptance and operations](Assurance.md) |
| රට, ක්ෂේත්‍රය සහ සමාගම අනුව වෙනස් වන කරුණු | [Scope and discovery](Scope.md) · [Sri Lanka review](../Sri-Lanka/README.md) |

## විනාඩි පහක උදාහරණය

ඇඟලුම් ව්‍යාපාරයක carton එකකට S දෙකක්, M හතරක් සහ L දෙකක් යැවිය යුතුයි. ගබඩාවේ S නවයක්, M පහළොවක් සහ L අටක් තියෙනවා. මුළු ඇඳුම් 32ක් තිබුණත් සම්පූර්ණ cartons හතරක් හදන්න බැහැ. M එකක් අඩුයි.

1. [Apparel overview](../Industries/Apparel/README.md) එකෙන් buyer matrix, cutting සහ packing අතර සම්බන්ධය බලන්න.
2. [Workflow](../Industries/Apparel/Workflow.md) එකෙන් buyer පසුව order එක වෙනස් කළොත් කලින් කැපූ කොටස්වලට කළ යුතු දේ බලන්න.
3. [Algorithm](../Industries/Apparel/Algorithms.md) එකෙන් cartons තුනකට පසු S තුනක්, M තුනක් සහ L දෙකක් ඉතිරි බව තහවුරු කරන්න.
4. [Diagrams](../Industries/Apparel/Diagrams.md) බලලා [Acceptance](../Industries/Apparel/Acceptance.md) එකේ ප්‍රතිඵල වෙනම පරීක්ෂා කරන්න.

## Folder එකක තියෙන ලේඛන අට

| File | What it contributes |
|---|---|
| README.md | Business owner, decision, module map, reports and scope |
| 01, 02, 03 | Three named submodule files with evidence fields, role boundaries, validation, handoff and linked core records |
| Workflow.md | Main path, exception resolution, correction of a completed case and a second sector-specific scenario |
| Algorithms.md | A decision procedure and an independent measure with worked numbers |
| Diagrams.md | Mind map, use-case view, activity, sequence, data flow and case states |
| Acceptance.md | Eleven proposed exercises including failed inputs, concurrent changes, replay, isolation and sector exceptions |

## Version boundaries

V3 adds sixty industry process profiles to the existing thirty-nine shared modules. I01–I60 identify sectors. I04.03 is an industry requirement. M23.05 is a shared ERP specification. The mapping is many-to-many. A linked capability may need a sector adapter or further business rules. The 180 industry specifications are distinct from the 256 shared submodules.

The repository is a Markdown planning library. It contains no working ERP, deployed database or certified industry implementation. The diagrams are informal Mermaid models. The examples are synthetic and require customer review. Sri Lanka remains the operating jurisdiction. See the [technology evaluation](../V2/Technology.md), [country adaptation guide](../V2/Localization.md) and [release checklist](../Delivery/README.md).
