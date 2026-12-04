# e465-cfs-calibrated-forecast-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** A number on an experiment before it is spent — and where calibration does not buy decisions.

| | |
|---|---|
| OMEGA seal | OMEGA-000000803 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T19:25:19Z |
| Merkle root | `94de42eea2ac3a9e56373d5b7650d15b9315a7424a1a8ff08c80daf2d25fb768` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CALIBRATED_FORECAST_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e465-cfs-calibrated-forecast-2026-11-28/`.

## Contents

- `CFS_ACCEPTANCE_REGISTRY.json`
- `CFS_DEVIATIONS.json`
- `CFS_EXTERNAL_REVIEW_STATUS.json`
- `CFS_FINAL_REPORT.md`
- `CFS_LIMITATIONS.md`
- `CFS_MANIFEST.json`
- `CFS_NEXT_PLAN.md`
- `CFS_OMEGA_SEAL.json`
- `CFS_PILOT.json`
- `CFS_PREREGISTRATION.json`
- `CFS_PREREGISTRATION_FREEZE.json`
- `CFS_PUBKEY.pem`
- `CFS_PUBLIC_SUMMARY.md`
- `CFS_RUN_REPORT.json`
- `CFS_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_cfs_offline.py`
