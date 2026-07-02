# SiloLedger
> Grain elevator and co-op inventory management — lot ownership, occupancy, and contracts in one place

SiloLedger is an early-stage prototype designed to give grain elevators and agricultural co-ops a clear view of silo occupancy, commodity ownership, and contract positions. It's built for operations teams who are currently tracking this information in spreadsheets and need something more auditable and shareable.

## Features
- Live silo occupancy tracking by lot, owner, and commodity grade
- Moisture level and quality grade recording per inbound load
- Lot ownership ledger linking physical grain to specific counterparties
- Forward contract and futures position association per lot
- Automatic scale ticket generation on inbound loads in a USDA-compliant format
- CME Group pricing feed integration for live commodity pricing context

## Integrations
- **CME Group** — pricing feed scaffold for live futures data
- **USDA scale ticket format** — output template wired to inbound load events

## Architecture
This is a prototype codebase at an early conceptual stage. The application is structured around a core inventory ledger model that ties physical silo storage to ownership and contract records. No production database or deployment infrastructure is in place yet.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT