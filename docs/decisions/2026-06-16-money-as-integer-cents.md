---
date: 2026-06-16
decided_by: Sahil Khirsaria (maintainer)
recorded_by: Sahil Khirsaria
area: money
status: accepted
source: VISION.md principle 1, README "Core invariants"; initial commit ea3509b
---
All amounts are stored, passed and computed as integer minor units (cents): 100 means $1.00. There is no float arithmetic anywhere. Tool inputs take `amount_minor` as an integer.

Why: floats cannot represent cents exactly, so sums drift and books stop balancing. Integers make "debits equal credits" an exact comparison.
