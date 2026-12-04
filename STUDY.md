# e282-four-oracle-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000236 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T14:38:05Z |
| Merkle root | `6a5ea9ff4fb27d2e706507ea03111894d7d31a93ca0f01521c9c6aa7a8532a1a` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e282-four-oracle-2026-11-25/`.

## Contents

- `E282_ACCEPTANCE_REGISTRY.json`
- `E282_EXTERNAL_REVIEW_STATUS.json`
- `E282_FINAL_REPORT.md`
- `E282_LIMITATIONS.md`
- `E282_MANIFEST.json`
- `E282_NEXT_RESEARCH_PLAN.md`
- `E282_OMEGA_SEAL.json`
- `E282_PREREGISTRATION.json`
- `E282_PREREGISTRATION_FREEZE.json`
- `E282_PUBLIC_SUMMARY.md`
- `E282_ROWS.jsonl`
- `E282_RUN_REPORT.json`
- `E282_SALT_COMMITMENT.json`
- `E282_SALT_REVEALED.json`
- `E282_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e282_offline.py`
