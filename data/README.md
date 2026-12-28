# Tripwise DATA

The DATA package contains Canada 2026, Halkidiki 2026, and Istanbul Revelion 2026/2027. `manifest.json` is the package manifest used by the application.

## Files

```text
data/
├── manifest.json
├── itineraries/
│   ├── canada-2026.json
│   ├── halkidiki-2026.json
│   └── istanbul-2026-2027.json
└── cities/
    ├── montreal.json
    ├── quebec-city.json
    ├── halkidiki.json
    ├── thessaloniki.json
    └── istanbul.json
```

The executable Zod contract is provided at `src/data/schema.ts`. The application should import this schema rather than create a second manual TypeScript model.

## Rules

- JSON is strict. Unknown fields are invalid.
- Locations are defined once in city files and referenced by `locationId`.
- A day has no `cityId`.
- A location item uses `locationId`; a transport item uses `transport`.
- An activity item has neither `locationId` nor `transport`.
- All three item types may use `progress: true` to enable DONE/SKIP. `progress: false` is invalid.
- Transport modes include `ferry` and are defined by the enum in `schema.ts`.
- Every JSON file under `itineraries/` and `cities/` must be referenced in `manifest.json`.
- No runtime route calculation or tourist-planning logic belongs in DATA.
- Google Maps URLs are optional and are carried as authored DATA.
- Missing source values are omitted rather than invented.

## Activity Item example

```json
{
  "itemId": "istanbul-break-01",
  "startTime": "13:00",
  "title": "Timp liber",
  "durationMinutes": 60,
  "progress": true
}
```

An Activity Item is scheduled content that has no location reference and no
transport details. Its optional duration and progress follow the same rules as
the other item types.

## Source fidelity note

The Canada guide contains approximate clock times and range values such as `20–25 min`, `45–60 min`, `90–120 min`, and distance ranges. The strict MVP model accepts `HH:mm` and integer minute/meter values. Approximate clock values are represented by their stated clock value. Range-based numeric durations/distances are omitted rather than replaced by invented midpoints.

The guide also contains optional/alternative nightlife choices. They are retained as separate location items with the source wording in their titles because the current KISS model has no additional option-group field.
