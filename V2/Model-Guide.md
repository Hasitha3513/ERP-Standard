# Diagrams කියවන්නේ කොහොමද?

[V2 index](README.md) · [Worked example](Walkthrough.md)

එකම ගනුදෙනුව ගැන කණ්ඩායමේ අය අහන ප්‍රශ්න වෙනස්. ඒ නිසා සටහන් කිහිපයකින් එකම සිදුවීම පැහැදිලි කරනවා.

| View | අහන ප්‍රශ්නය | පරීක්ෂා කළ යුතු දේ |
|---|---|---|
| Mind map | මේ module එකට අයත් වැඩ මොනවාද? | අතු අතර සම්බන්ධය වැඩ කරන අනුපිළිවෙළ ලෙස කියවන්න එපා |
| Use case | කාට මොන ප්‍රතිඵලය අවශ්‍යද? | Actor, අවශ්‍ය අවසරය, සාක්ෂිය, සාර්ථක සහ අසාර්ථක ප්‍රතිඵල |
| Activity | ඊළඟට වෙන්නේ මොකක්ද? | තීරණය, ඔව් සහ නැහැ යන මාර්ග, නැවත උත්සාහ කිරීම, අවසානය |
| Algorithm | එම තීරණය ගන්නේ කොහොමද? | ගණනය, කාල පරාසය, වට කිරීම, සීමාව සහ හිස් අගය |
| Sequence | කවුද කාට මොන පණිවිඩය යවන්නේ? | ඉහළ සිට පහළට කාල අනුපිළිවෙළ, පිළිතුරු සහ අසාර්ථක අවස්ථා |
| Data-flow diagram | කුමන තොරතුරු කොතැනින් කොතැනට ගමන් කරනවාද? | ප්‍රභවය, සැකසීම, ගබඩා වන දත්ත සහ ලැබෙන කෙනා |
| State diagram | ගනුදෙනුව දැන් තියෙන්නේ කුමන තත්ත්වයේද? | අවසර ඇති මාරුවීම් සහ තහවුරු නොවූ තත්ත්ව |

## Reference convention

- **M18.06** identifies the [customer invoicing specification](../Sales/Customer-invoicing.md). **UC-M18.06** is its use-case entry in the [Sales map](../Sales/README.md). Read its permission table before assigning actors.
- **UC-65** is the [cross-module sales journey](65-Order-to-cash.md). **ALG-65** is its decision procedure. **65-A** through **65-D** describe proposed acceptance checks. These identifiers are separate from the older T01–T06 scenarios.
- The route spans the business process. The four views on a journey page focus on one pivotal decision. Sequence participants represent business responsibilities and can share one deployment. Diagram arrows do not grant access.
- In a data-flow diagram a rectangle is a source or recipient, a rounded shape transforms data and a cylinder is a logical store. Arrows carry named data. D1 and D2 are local to that diagram. Their numbers do not prescribe a physical schema.
- Use-case and activity views are Mermaid flowcharts using familiar visual conventions. They are informal models. A formal UML or BPMN exchange file would require separate modeling and validation.
- The [GitHub diagram guide](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) describes Mermaid Markdown rendering. [Mermaid mind maps](https://mermaid.js.org/syntax/mindmap.html) use indentation for hierarchy. If a preview lacks diagram support, read the route, rules and acceptance text directly.

## Review checklist

For every new branch specify the trigger, actor, starting revision, owning record, allowed state transition, side effects, missing-evidence behavior, retries and correction authority. Trace one successful result and one failed result into the next team's report. Verify that rejected requests do not change balances. A request in an uncertain external state may already have taken effect, so inspect its reference before deciding how to recover.
