# අනාගත කණ්ඩායමට අවශ්‍යතා භාරදීම

[Reference library](README.md) · [Templates](Templates.md)

## එකවර එක් ව්‍යාපාරික ප්‍රතිඵලයක් තෝරන්න

“Sales module එක හදන්න” කියන පුළුල් ඉල්ලීම වෙනුවට, “භාණ්ඩ 10ක් ඇණවුම් කළ customer කෙනෙකුට 8ක් භාරදී ඉතිරි 2 පසුව යැවීමේදී බිල, තොගය සහ හිඟ ප්‍රමාණය නිවැරදිව පෙන්වන්න” වගේ මිනිය හැකි ප්‍රතිඵලයක් ලියන්න.

## සම්බන්ධ ලේඛන එකතු කරන්න

1. [Sales submodules](../Sales/README.md) අතරින් ඇණවුම, භාරදීම සහ බිලට අදාළ IDs ගන්න.
2. [Inventory](../Inventory/Field-Guide.md) සහ [Transport](../Transport/Field-Guide.md) වලින් තොග වෙන් කිරීම සහ customer භාරගැනීම වෙන් කර හඳුනාගන්න.
3. [වගකීම්](Ownership.md) සහ [අවසර](../Design/Permissions.md) සසඳා කාට තහවුරු කරන්න පුළුවන්ද බලන්න.
4. [Sri Lanka register](../Sri-Lanka/README.md) අනුව තවම තහවුරු නොකළ කරුණු ලකුණු කරන්න.
5. [Acceptance pack](Acceptance.md) එකෙන් අසාර්ථක වීමක් සහ නැවත උත්සාහ කිරීමක් තෝරන්න.

## නැවත භාවිත කළ හැකි review ඉල්ලීමක්

> Review the linked ERP requirements for [business outcome] in [industry and company scope]. Use [module IDs] and the approved decisions attached to this request. Trace one normal example and one exception from source evidence to the final report. Identify conflicting assumptions, missing decisions, roles, calculations, effects on other modules and acceptance criteria. Label each item as confirmed, proposed or unresolved. Return a Markdown review with source links. Keep this review documentation-only.

## භාරදීමට කලින්

- එකම භාණ්ඩයට හෝ මුදලට teams දෙකක් වෙන වෙනම අවසාන තීරණ ගන්නවාද?
- ඉතිරි ප්‍රමාණය, භාණ්ඩ තියෙන ස්ථානය සහ customer ගෙවිය යුතු මුදල වෙන වෙනම පැහැදිලිද?
- මුල් ලේඛනය වෙනස් නොකර වැරැද්ද නිවැරදි කරන විදිහ සඳහන් කරලා තියෙනවාද?
- උදාහරණයක තිබුණු මුදලක් හෝ ප්‍රතිශතයක් සමාගම අනුමත කළ නීතියක් ලෙස වැරදියට භාවිත කරලා තියෙනවාද?
- කෙනෙකුට වෙනත් tenant එකක තොරතුරු නොපෙනෙන බව පරීක්ෂා කරන අවස්ථාවක් තියෙනවාද?

මෙහි පරණ table සහ field විස්තර අනාගත සැලසුම් සාකච්ඡාවකට යෝජනා ලෙස භාවිත කරන්න. සම්පූර්ණ කළ software එකක් හෝ අනුමත කළ database එකක් ලෙස සලකන්න එපා.
