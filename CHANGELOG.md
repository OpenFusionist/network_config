# Changelog

All notable changes to this project will be documented in this file.


## 2026-11-30 — Mainnet recovery hard fork

The confirmed beacon genesis time is 2026-12-02 06:00 UTC (Unix 1796191200). Chain ID 648 retains execution history through block 7,155,515 (`0x5f44432f34ad074de48e76784c2ac0735139440682d7eda850d1e98df63734d3`). The recovery Geth activates at block 7,155,516.

All 515 validators are active at genesis. The genesis fork version is `0xef264800` and Electra is active at slot zero with version `0xef264805`.

- Genesis validators root: `0xd1f0cd98a9384820e81c7179759a406ba91ff92cd6258aa60579507101a7773b`
- `config.yaml` SHA-256: `60f23d312389872f8f869d04ab41d15b70f1f406e98c1e71dbd1d56f774dfcd3`
- `genesis.ssz` SHA-256: `37cd7c821c4fb6079ea70d15e5187a3fed30cc05de3b1aaca1485192c55acbb1`

Use the [official upgrade announcement](https://openfusionist.github.io/staking-docs/Announcement/mainnet-recovery-hard-fork/) for release updates.

## 2025-07-15

### Changed

- update genesis.json,besu.json,chainspec.json,config.yaml to pectra version 
- update genesis data's md5 value

