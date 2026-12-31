# Roadmap

A milestone is passed when its evidence exists. There are no dates.

| Milestone | Result | Evidence it needs | Today |
|---|---|---|---|
| M0 | Foundations | Decisions, interfaces, test inventory, and rights to every component | In progress |
| M1 | Scanner core | Coverage of file types and archives, hard limits on the worker, repeatable performance figures | In progress |
| M2 | Signed detection updates | Online and offline packages. Tampered, expired, and revoked packages are refused, and a rollback works | Not started |
| M2A | Our own detection | Works without any third-party engine or rule package. Compared on independently labeled data | In progress, first archive and structure checks |
| M2B | Machine learning | Lawful data, a model that runs on the CPU without internet, and independent evaluation | Not started |
| M3 | Service and backup adapter | Authenticated service that scans restore points for [ZeroLog Backup](https://github.com/ZerologCH/zerolog-backup) without changing them | Interface drafted |
| M4 | Endpoints and fleet | Install, update, roll back, and remove on Linux and Windows | Not started |
| M5 | Independent quality check | Review of parsers, supply chain, load, and detection quality | Not started |
| M6 | Packaging | Reproducible package, offline installation, signed updates, list of components | Not started |
| M7 | Console and operation | Self-hosted without internet, and an optional hosted pilot | Not started |

The first public release needs all of M0 to M6, including our own detection and the independent measurement.
