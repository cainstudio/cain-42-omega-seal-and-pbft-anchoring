# cain-42-omega-seal-and-pbft-anchoring

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

OMEGA seals, PBFT quorum anchoring, revocation lifts, live-surface assurance.

**52 OMEGA-sealed evidence bundles.** Each is preregistered and signed (Ed25519 manifest, per-file SHA-256, Merkle root) and ships a standalone offline verifier that imports no CAIN code. Positive, partial and negative results are published alike.


Engine source is withheld (FIRME AI CORPORATION IP). Verification is record-level. Seals: [cain-42-verifier-kits](https://github.com/cainstudio/cain-42-verifier-kits).


## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-omega-seal-and-pbft-anchoring && cd cain-42-omega-seal-and-pbft-anchoring
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 50 of 52 PASS, 2 FAIL, 0 PARTIAL, 0 UNSUPPORTED, 0 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `rsi-kit-2-2026-11-30` | FAIL | a reviewer kit, not a study: it expects the vendor's clawx-site/evidence directory layout |
| `rsi-reviewer-kit-2026-11-30` | FAIL | a reviewer kit, not a study: it expects the vendor's clawx-site/evidence directory layout |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2.0.0 fixes this. The earlier results are superseded.

| Bundle | OMEGA seal | Sealed |
|---|---|---|
| [`rsi-kit-3-2026-11-30`](bundles/rsi-kit-3-2026-11-30/) | OMEGA-000001256 | 2026-11-30 |
| [`rsi-kit-2-2026-11-30`](bundles/rsi-kit-2-2026-11-30/) | OMEGA-000001067 | 2026-11-30 |
| [`rsi-reviewer-kit-2026-11-30`](bundles/rsi-reviewer-kit-2026-11-30/) | OMEGA-000001013 | 2026-11-30 |
| [`e479-cdx-capability-dominance-2026-11-29`](bundles/e479-cdx-capability-dominance-2026-11-29/) | OMEGA-000000915 | 2026-11-29 |
| [`e478-srs-shift-robust-selection-2026-11-29`](bundles/e478-srs-shift-robust-selection-2026-11-29/) | OMEGA-000000912 | 2026-11-29 |
| [`e477-rsn-resolution-2026-11-29`](bundles/e477-rsn-resolution-2026-11-29/) | OMEGA-000000907 | 2026-11-29 |
| [`e476-ico-intelligence-compounding-2026-11-29`](bundles/e476-ico-intelligence-compounding-2026-11-29/) | OMEGA-000000902 | 2026-11-29 |
| [`e475-pvr-partial-verification-2026-11-29`](bundles/e475-pvr-partial-verification-2026-11-29/) | OMEGA-000000844 | 2026-11-28 |
| [`e474-vbi-value-of-information-2026-11-29`](bundles/e474-vbi-value-of-information-2026-11-29/) | OMEGA-000000839 | 2026-11-28 |
| [`gmy-assurance-succession-2026-11-29`](bundles/gmy-assurance-succession-2026-11-29/) | OMEGA-000000838 | 2026-11-28 |
| [`e472-gmx-certificate-succession-2026-11-29`](bundles/e472-gmx-certificate-succession-2026-11-29/) | OMEGA-000000832 | 2026-11-28 |
| [`e470-gma-assurance-certificate-2026-11-29`](bundles/e470-gma-assurance-certificate-2026-11-29/) | OMEGA-000000822 | 2026-11-28 |
| [`e354p-policy-bound-ledger-2026-11-26`](bundles/e354p-policy-bound-ledger-2026-11-26/) | OMEGA-000000368 | 2026-11-26 |
| [`e354-out-of-class-2026-11-26`](bundles/e354-out-of-class-2026-11-26/) | OMEGA-000000367 | 2026-11-26 |
| [`e354b-pbft-monotonic-safety-2026-11-26`](bundles/e354b-pbft-monotonic-safety-2026-11-26/) | OMEGA-000000366 | 2026-11-26 |
| [`e353p-signed-policy-2026-11-26`](bundles/e353p-signed-policy-2026-11-26/) | OMEGA-000000365 | 2026-11-26 |
| [`e353-drift-detection-2026-11-26`](bundles/e353-drift-detection-2026-11-26/) | OMEGA-000000364 | 2026-11-26 |
| [`e352q-lift-quota-2026-11-26`](bundles/e352q-lift-quota-2026-11-26/) | OMEGA-000000362 | 2026-11-26 |
| [`e352-source-correlation-2026-11-26`](bundles/e352-source-correlation-2026-11-26/) | OMEGA-000000357 | 2026-11-26 |
| [`e350-regional-blindness-2026-11-26`](bundles/e350-regional-blindness-2026-11-26/) | OMEGA-000000354 | 2026-11-26 |
| [`e350g-lift-governance-2026-11-26`](bundles/e350g-lift-governance-2026-11-26/) | OMEGA-000000351 | 2026-11-26 |
| [`e351-live-assurance-2026-11-26`](bundles/e351-live-assurance-2026-11-26/) | OMEGA-000000350 | 2026-11-26 |
| [`e346l-signed-lift-2026-11-26`](bundles/e346l-signed-lift-2026-11-26/) | OMEGA-000000342 | 2026-11-26 |
| [`e349-source-diversity-2026-11-26`](bundles/e349-source-diversity-2026-11-26/) | OMEGA-000000341 | 2026-11-26 |
| [`e348-robustness-ceiling-2026-11-26`](bundles/e348-robustness-ceiling-2026-11-26/) | OMEGA-000000340 | 2026-11-26 |
| [`e347-replacement-2026-11-26`](bundles/e347-replacement-2026-11-26/) | OMEGA-000000339 | 2026-11-26 |
| [`e345r-immediate-revocation-2026-11-26`](bundles/e345r-immediate-revocation-2026-11-26/) | OMEGA-000000338 | 2026-11-26 |
| [`e346-exact-minimum-2026-11-26`](bundles/e346-exact-minimum-2026-11-26/) | OMEGA-000000337 | 2026-11-26 |
| [`e345-repair-budget-2026-11-26`](bundles/e345-repair-budget-2026-11-26/) | OMEGA-000000335 | 2026-11-26 |
| [`e344p-cross-process-2026-11-26`](bundles/e344p-cross-process-2026-11-26/) | OMEGA-000000334 | 2026-11-26 |
| [`e344-refusal-guided-reread-2026-11-26`](bundles/e344-refusal-guided-reread-2026-11-26/) | OMEGA-000000332 | 2026-11-26 |
| [`e343x-flaky-purchase-2026-11-26`](bundles/e343x-flaky-purchase-2026-11-26/) | OMEGA-000000331 | 2026-11-26 |
| [`e343g-governed-identification-2026-11-26`](bundles/e343g-governed-identification-2026-11-26/) | OMEGA-000000330 | 2026-11-26 |
| [`e343-class-certificates-2026-11-26`](bundles/e343-class-certificates-2026-11-26/) | OMEGA-000000328 | 2026-11-26 |
| [`e342r-retry-policy-2026-11-26`](bundles/e342r-retry-policy-2026-11-26/) | OMEGA-000000322 | 2026-11-26 |
| [`e342-adaptive-cascade-2026-11-26`](bundles/e342-adaptive-cascade-2026-11-26/) | OMEGA-000000320 | 2026-11-26 |
| [`e341m-midpipeline-2026-11-26`](bundles/e341m-midpipeline-2026-11-26/) | OMEGA-000000319 | 2026-11-26 |
| [`e341-reread-split-2026-11-26`](bundles/e341-reread-split-2026-11-26/) | OMEGA-000000318 | 2026-11-26 |
| [`e340p-certificate-pipeline-2026-11-26`](bundles/e340p-certificate-pipeline-2026-11-26/) | OMEGA-000000317 | 2026-11-26 |
| [`e340-noisy-audit-2026-11-26`](bundles/e340-noisy-audit-2026-11-26/) | OMEGA-000000316 | 2026-11-26 |
| [`e331l-rule-leases-2026-11-25`](bundles/e331l-rule-leases-2026-11-25/) | OMEGA-000000307 | 2026-11-25 |
| [`e331d-silent-drift-2026-11-25`](bundles/e331d-silent-drift-2026-11-25/) | OMEGA-000000302 | 2026-11-25 |
| [`e331-silent-drift-2026-11-25`](bundles/e331-silent-drift-2026-11-25/) | OMEGA-000000299 | 2026-11-25 |
| [`e331-schedule-transfer-2026-11-25`](bundles/e331-schedule-transfer-2026-11-25/) | OMEGA-000000298 | 2026-11-25 |
| [`e327q-quantized-audit-2026-11-25`](bundles/e327q-quantized-audit-2026-11-25/) | OMEGA-000000296 | 2026-11-25 |
| [`e330-live-state-attestation-2026-11-25`](bundles/e330-live-state-attestation-2026-11-25/) | OMEGA-000000294 | 2026-11-25 |
| [`e327-live-surface-verified-2026-11-25`](bundles/e327-live-surface-verified-2026-11-25/) | OMEGA-000000293 | 2026-11-25 |
| [`e323-surface-attestation-2026-11-25`](bundles/e323-surface-attestation-2026-11-25/) | OMEGA-000000285 | 2026-11-25 |
| [`e204-source-secret-2026-11-24`](bundles/e204-source-secret-2026-11-24/) | OMEGA-000000155 | 2026-11-24 |
| [`e188-claim-integrity-2026-11-24`](bundles/e188-claim-integrity-2026-11-24/) | OMEGA-000000141 | 2026-11-24 |
| [`omega-organism-2026-11-23`](bundles/omega-organism-2026-11-23/) | OMEGA-000000094 | 2026-11-23 |
| [`omega-seal-2026-11-23`](bundles/omega-seal-2026-11-23/) | OMEGA-000000093 | 2026-11-23 |

> E331-R (governed surface repair, OMEGA-000000303) is in [cain-42-trust-fabric-evidence](https://github.com/cainstudio/cain-42-trust-fabric-evidence/tree/main/bundles/e331r-governed-surface-repair-2026-11-25). Its frozen homepage snapshot contains a fake demo API key that GitHub push protection flags here.
