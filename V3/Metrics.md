# Decision metrics by industry

[V3 guide](README.md) · [Shared definitions](../Resources/Metrics.md)

Select an industry for its source inputs, worked calculation and boundary cases. These are example policies. Never compare results across different definitions or measurement windows.

| Industry | Measure | Calculation |
|---|---|---|
| [I01 · Retail](../Industries/Retail/Algorithms.md) | Drawer difference | Counted cash − (opening float + net cash sales + safe replenishments − verified payouts − safe drops) |
| [I02 · Distribution](../Industries/Distribution/Algorithms.md) | Route collection rate | Verified cash handed over divided by cash due from completed stops |
| [I03 · Logistics](../Industries/Logistics/Algorithms.md) | On-time consignments | Distinct consignments fully accepted within the promised window over eligible consignments |
| [I04 · Apparel](../Industries/Apparel/Algorithms.md) | Fabric utilization | Area assigned to accepted cut pieces over usable fabric area issued on the same width basis |
| [I05 · Food Processing](../Industries/Food-Processing/Algorithms.md) | Recall coverage | Distinct affected units with verified containment over all affected units |
| [I06 · Construction](../Industries/Construction/Algorithms.md) | Remaining retention | Opening holdback plus newly withheld amounts less authorized releases |
| [I07 · Hotels and resorts](../Industries/Hospitality/Algorithms.md) | Room occupancy | Occupied room nights over sellable room nights using one cutoff policy |
| [I08 · Agriculture](../Industries/Agriculture/Algorithms.md) | Yield per hectare | Accepted harvest mass over measured harvested area for one crop cycle |
| [I09 · Professional services](../Industries/Professional-Services/Algorithms.md) | Billable utilization | Approved client hours over available staffed hours, with nonworking time excluded consistently |
| [I10 · School education](../Industries/Education/Algorithms.md) | Attendance rate | Present learner sessions divided by eligible scheduled sessions, excluding cancelled classes |
| [I11 · Healthcare and hospitals](../Industries/Healthcare/Algorithms.md) | Remittance completion | Confirmed payer receipts over approved payer amounts for the same claim cohort |
| [I12 · Automotive](../Industries/Automotive/Algorithms.md) | Repeat repair rate | Jobs returning for the same fault within an agreed review window over completed jobs with a full observation window |
| [I13 · General manufacturing](../Industries/General-Manufacturing/Algorithms.md) | First-pass yield | Distinct units passing their first inspection divided by units inspected for the first time |
| [I14 · Import Export](../Industries/Import-Export/Algorithms.md) | Landed unit cost | Receipt purchase value plus eligible allocated charges divided by accepted base units |
| [I15 · Restaurant](../Industries/Restaurant/Algorithms.md) | Kitchen waste rate | Prepared portions discarded over total portions prepared for a menu item |
| [I16 · Pharmacy](../Industries/Pharmacy/Algorithms.md) | Near-expiry stock | Sum available units whose verified expiry falls inside the selected warning horizon by SKU |
| [I17 · University](../Industries/University/Algorithms.md) | Credit completion | Passed credits divided by eligible attempted credits under the selected repeat policy |
| [I18 · Real Estate](../Industries/Real-Estate/Algorithms.md) | Committed occupancy | Confirmed leased unit-days over eligible leasable unit-days, excluding blocked periods |
| [I19 · Banking](../Industries/Banking/Algorithms.md) | Batch match rate | Distinct fully matched batch references over received eligible references for a currency and cutoff |
| [I20 · Insurance](../Industries/Insurance/Algorithms.md) | Pending payout exposure | Approved amount less settled amount, shown separately from reservations still pending |
| [I21 · Microfinance](../Industries/Microfinance/Algorithms.md) | Receipt reconciliation rate | Distinct acknowledged collections matched to verified handover over acknowledged collections |
| [I22 · Leasing](../Industries/Leasing/Algorithms.md) | Instalment arrears ratio | Overdue amount over scheduled due amount in the agreed period after allocation |
| [I23 · Government](../Industries/Government/Algorithms.md) | Budget utilization | Posted eligible spending over effective authority. Show unconsumed commitments as a separate percentage |
| [I24 · NGOs and nonprofits](../Industries/NGO/Algorithms.md) | Eligible spend ratio | Documented eligible expense divided by approved grant ceiling for that grant only |
| [I25 · Telecommunications](../Industries/Telecommunications/Algorithms.md) | Unrated event rate | Valid unique events with no applicable rule over all valid unique events in the billing window |
| [I26 · Electricity](../Industries/Electricity/Algorithms.md) | Estimated meter share | Connections billed from approved estimates divided by active billed connections |
| [I27 · Water](../Industries/Water/Algorithms.md) | Unexplained inflow share | Unresolved positive residual divided by measured inlet volume for the same period |
| [I28 · Airlines and aviation](../Industries/Aviation/Algorithms.md) | Commercial seat utilization | Confirmed passenger places over the supplied sellable allocation for one segment |
| [I29 · Maritime](../Industries/Maritime/Algorithms.md) | Average container dwell | Total counted custody days divided by completed container stays under the same calendar |
| [I30 · Mining and quarrying](../Industries/Mining/Algorithms.md) | Scale discrepancy | Verified destination mass minus verified origin mass in the same unit |
| [I31 · Oil and gas](../Industries/Oil-Gas/Algorithms.md) | Book-to-measurement gap | Closing measured quantity minus expected book quantity, divided by book quantity for a signed rate |
| [I32 · Textiles](../Industries/Textiles/Algorithms.md) | Grade yield | Accepted length of selected grade over inspected length, grouped by fabric width |
| [I33 · Printing and packaging](../Industries/Printing/Algorithms.md) | Spoilage rate | Rejected production sheets over production sheets issued, excluding recorded setup sheets |
| [I34 · Furniture](../Industries/Furniture/Algorithms.md) | Offcut ratio | Unused compatible length over original stock length issued for the same material |
| [I35 · Jewellery](../Industries/Jewellery/Algorithms.md) | Custody variance rate | Unexplained metal mass divided by issued mass within the same grade and owner |
| [I36 · Security service providers](../Industries/Security-Services/Algorithms.md) | Coverage attainment | Eligible staffed person-minutes capped at each interval requirement over required person-minutes |
| [I37 · Travel](../Industries/Travel/Algorithms.md) | Departure contribution | Verified package sales minus directly attributed supplier costs for the departure |
| [I38 · Events](../Industries/Events/Algorithms.md) | Attendance conversion | Unique valid admissions over active issued tickets after voids |
| [I39 · Law firms](../Industries/Legal/Algorithms.md) | Fee realization | Approved fee after reductions over original eligible fee, excluding pass-through expenses |
| [I40 · Franchise](../Industries/Franchise/Algorithms.md) | Declaration completeness | Outlets with an accepted period statement over active outlets required to report |
| [I41 · Cooperative](../Industries/Cooperative/Algorithms.md) | Participation rate | Distinct members with eligible activity over members entitled to participate |
| [I42 · Tea plantations](../Industries/Tea/Algorithms.md) | Leaf acceptance | Accepted leaf mass divided by verified delivered net mass |
| [I43 · Rubber plantations](../Industries/Rubber/Algorithms.md) | Certificate completeness | Lots with approved current evidence over lots submitted for settlement |
| [I44 · Coconut plantations](../Industries/Coconut/Algorithms.md) | Whole-pack utilization | Units packed into complete approved packs divided by saleable units |
| [I45 · Fisheries](../Industries/Fisheries/Algorithms.md) | Auction sell-through | Accepted sold weight over landed weight available to auction |
| [I46 · Livestock](../Industries/Livestock/Algorithms.md) | Census coverage | Distinct expected tags observed over expected active tags at cutoff |
| [I47 · Waste Management](../Industries/Waste-Management/Algorithms.md) | Acceptance rate | Facility accepted mass over verified delivered mass |
| [I48 · Sports and member clubs](../Industries/Sports/Algorithms.md) | Court utilization | Occupied minutes over available court minutes excluding blocked maintenance windows |
| [I49 · E Commerce](../Industries/E-Commerce/Algorithms.md) | Payout realization | Actual matched bank deposit over expected payout for a single settlement window |
| [I50 · Equipment Rental](../Industries/Equipment-Rental/Algorithms.md) | Hire utilization | Billed asset hours over available rentable hours excluding blocked maintenance time |
| [I51 · Subscription Services](../Industries/Subscription-Services/Algorithms.md) | Renewal rate | Agreements renewed divided by agreements reaching a renewal decision in the cohort |
| [I52 · Facilities](../Industries/Facilities/Algorithms.md) | Recoverable cost coverage | Total verified occupant allocations over the approved recoverable cost pool |
| [I53 · Vehicle fleets](../Industries/Fleet/Algorithms.md) | Fleet availability | Eligible vehicle-hours minus nonoverlapping blocked hours, divided by eligible vehicle-hours |
| [I54 · Wholesale](../Industries/Wholesale/Algorithms.md) | Unit fill rate | Base units accepted by promise date over eligible units ordered |
| [I55 · Third-party warehousing](../Industries/Warehousing/Algorithms.md) | Pallet capacity usage | Occupied pallet positions at cutoff over operational positions at that cutoff |
| [I56 · Courier](../Industries/Courier/Algorithms.md) | First-attempt delivery | Distinct parcels delivered on attempt one over parcels with an eligible first attempt |
| [I57 · Media and advertising](../Industries/Media/Algorithms.md) | Delivery attainment | Verified eligible placements over contracted placements before monetary adjustments |
| [I58 · Dairy](../Industries/Dairy/Algorithms.md) | Collection acceptance | Accepted litres over verified received litres by producer and collection date |
| [I59 · Fuel Station](../Industries/Fuel-Station/Algorithms.md) | Cash drawer difference | Counted cash − (opening float + cash sales before refunds − authorized drops − cash refunds) |
| [I60 · BPO and contact centres](../Industries/BPO/Algorithms.md) | Chargeable utilization | Approved customer effort divided by available agent time under the agreed exclusion policy |
