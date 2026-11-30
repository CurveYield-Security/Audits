# CurveYield DEX v38 — audit evidence summary

## Source identity

13 CurveYield-specific components. Admitted archive CurveYield_DEX_Simplified_Native_Fees_v38_source.zip. SHA-256 23fe10dde997a0bdebd0041fb83a21a799c306e14534b945738376c41521ff3f. Archive commit 797cc1345dd733efee40eaffcbc1b26b35c85203. Solidity 0.8.30, Cancun, viaIR, optimizer 1,000. These are source and review-build identities.

## Collection

Run 46254136989, attempt 1. Collector revision c9e828f604b6fd47770c9f0c171ca1b5c16470e0. Native result COLLECTED_WITH_ANALYZER_LIMITATION. Slither 255 observations, Wake 158, Semgrep 23, Solhint 827. Mythril completed zero symbolic analyses. Solhint completed all original CurveYield source files and encountered parser errors on a vendored file. Ten compiler advisories were separately reported. Upgrade validation had no applicable target. No SMTChecker results in this run.

## Candidate reconciliation

1,263 native observations. The campaign's exclusion partitions contain 537, 434 and 152 observations. Exactly 140 qualified: 62 Slither, 9 Wake, 7 Semgrep and 62 Solhint. All were individually adjudicated. No supported severity-rated source defect in this scope.

## Source coverage

13 functional flows. 49 named state-changing ABI entries plus receive. 3 traced locally, 43 traced to named dependencies, 4 inactive inherited callbacks excluded with source reasons, 0 outstanding. Transaction-critical views were assessed separately, including authorization, liquidity admission and dynamic pricing. Compiled dependencies supply execution context only. Gates Phase 0, Phase 0R, Rounds 1–11 complete in the declared scope. No production deployment or live configuration attestation.

## Final disposition

Audit date November 29, 2026. Critical 0, High 0, Medium 0, Low 0. Source-based deployment recommendation: DEPLOYMENT APPROVED for the admitted CurveYield components. The complete technical record is Security_Intelligence_Record_v24.md supplied with the report.