# Draft data contracts

Copied from Project Phoenix v1.1 without edits. These JSON Schemas and examples describe proposed input/output records; they are not a runtime or proof of authenticated voting.

- [Council ballot schema](council_ballot.schema.json) — [synthetic example](council_ballot.example.json)
- [Decision record schema](decision_record.schema.json) — [synthetic example](decision_record.example.json)

The example ballot is explicitly simulated, and the example decision does not record approval or execution. Runtime policy and cross-record constraints need separate implementation and validation. No package installation is required by this baseline.
