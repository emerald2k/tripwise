# Tripwise DATA

Tripwise DATA describes authored itineraries and the scheduled entries shown by the application.

## Itinerary Items

**Item**:
A scheduled entry on an itinerary day. Each item is a Location Item, a Transport Item, or an Activity Item.

**Location Item**:
A scheduled entry that references a place defined in city DATA through its location ID.

**Transport Item**:
A scheduled travel segment whose mode and optional distance or duration are recorded as transport details.

**Activity Item**:
A scheduled time block with no location reference and no transport details.
_Avoid_: generic item, note

**Progress-Trackable Item**:
An item marked with `progress: true`, which the user can manually mark DONE or SKIP.
