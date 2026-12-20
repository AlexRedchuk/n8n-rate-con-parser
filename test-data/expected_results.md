# Expected results (answer key)

Use this to check what the AI extracts from each test rate confirmation.
All companies and numbers are fictitious.

| File | Broker | Load # | Stops | Equipment | Weight | Total rate | Should flag |
|---|---|---|---|---|---|---|---|
| 01 Lakeshore | Lakeshore Freight Brokerage LLC | LFB-784512 | 1 PU (Chicago, IL, 12/19 08:00 CST) → 1 DEL (San Antonio, TX, 12/21 14:00 CST) | 53' Dry Van | 42,000 lbs | $2,450.00 | Nothing: the clean "happy path" |
| 02 Prairie Line | Prairie Line Logistics | 33019-B | 2 PU (Des Moines, IA 12/19 07:00–11:00; Cedar Rapids, IA 12/19 15:00) → 1 DEL (Denver, CO, 12/21 06:00) | 53' Reefer, 34°F continuous | 38,500 lbs | $3,360.00 (linehaul $2,900 + FSC $385 + extra stop $75) | Multi-stop; reefer temp must be captured |
| 03 Bluestem | Bluestem Transport Solutions | BTS-20461 | 1 PU (Tulsa, OK, 12/22 FCFS 06:00–14:00) → 1 DEL (Houston, TX, 12/23) | 48' Flatbed, tarps required | 46,000 lbs | $1,875.00 | Delivery appointment TBD, PO pending, BOL not provided |
| 04 Redwood | Redwood Crossing Logistics, Inc. | RCL 55-0193 | 1 PU (Modesto, CA, 12/27/26 05:00–09:00 PST) → 1 DEL (Phoenix, AZ, 12/28/26 13:00 MST) | 53' Reefer, 36°F | ~40,000 lbs (approx.) | $2,450.00 all-in (fuel included) | Text layout instead of tables; short dates; weight is approximate |
| 05 Granite Peak | Granite Peak Freight | GPF-11872 | 1 PU (Salt Lake City, UT, 01/04/2027 09:00 MST) → 1 DEL (North Las Vegas, NV, 01/06/2027 10:00 PST) | 53' Dry Van | Missing | $1,850.00 (rate $1,600 + layover $250) | REVISED (Rev. 2) document; delivery date changed from 01/05 to 01/06; weight missing |

What a good parser should do:
- Take the **revised** delivery date (01/06/2027), not the crossed-out one.
- Use the **total** carrier pay, not just the line haul.
- Return `null` for missing fields (weight in #05, delivery time in #03), never invent values.
- List every problem in a `warnings` field so the dispatcher sees it.
