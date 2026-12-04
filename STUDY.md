# rsd-rsi-decidability-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The decidability docket: 80% of the line's matched contrasts could not detect a 5-point effect.

| | |
|---|---|
| OMEGA seal | OMEGA-000000995 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T07:56:32Z |
| Merkle root | `0c531c1006e3e1f6163d42ea6b5b263bce91974da731e1e3c203c16d4fb25b3e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **RSI_DECIDABILITY_AUDITED** |
| Files | 12 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/rsd-rsi-decidability-2026-11-30/`.

## Contents

- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `RSD_DEVIATIONS.json`
- `RSD_ENGINE_FREEZE.json`
- `RSD_PREREGISTRATION.json`
- `RSD_ROWS.json`
- `RSD_RUN_REPORT.json`
- `RSD_SCOPE.json`
- `VERIFICATION_RESULTS.json`
- `verify_rsd_offline.py`
