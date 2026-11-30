# CurveYield DEX v39 — differential audit evidence

## Source identity

Source commit dec9769b1645c9528f8900ef6dbb6a21baa400f8; ZIP SHA-256 b1d013d6e974aca4024c75603b1f7364fc8c9990d2d37952d912beb16d1263a5. 321 normalized file paths, 320 byte-identical to v38. Only CurveYieldHookInfrastructure.sol changed: 65 removed lines and 10 inserted lines. Removed the vault-share deposit and withdrawal charge policy, setter/getter, events and extra payouts. Preserved the separately configured ERC20 transfer fee and burn. FeesCollected field vaultFee was renamed transferFee.

## Collection

Collector run 46387159898 attempt 1, commit 38df50cbb9d8c08e1d77c6fa8280e27f08b97695; published evidence commit 21eadd4b9c98509678176f090f381feef834fca1. Native Slither 251, Wake 158, Semgrep 23, Solhint 817. Mythril zero completed targets. Source-level review, no live transaction attestation.

## Candidate reconciliation

1,249 raw observations. 135 qualifying: 58 Slither, 9 Wake, 7 Semgrep, 61 Solhint. DET-0032, DET-0039, DET-0050 and DET-0052 disappeared with the deleted collection paths. DET-0095 and DET-0096 resolve to one residual comparison. No genuinely new candidate. All 135 mapped in the full record.

## Source coverage

13 original components and 13 flow families. 48 named state-changing entries plus receive. 2 local, 43 boundary, 4 inactive callbacks, 0 untraced. Dedicated Phase 0, Phase 0R and Round 1 through Round 11 sections in Security_Intelligence_Record_v25.md.

## Final disposition

Critical 0, High 0, Medium 0, Low 0. DEPLOYMENT APPROVED for the audited source. November 30, 2026.