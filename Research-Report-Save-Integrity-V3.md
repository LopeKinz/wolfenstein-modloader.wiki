# Offline Save Repair v3

The original worker was terminated due to a usage limit. Astra resumed the work and verified it locally. The `game.details` CRC32 matches 26 original file paths / 21 distinct contents. Six stale map start lengths were reproduced and fixed. Identity and longer/shorter roundtrips are byte-exact; negative controls detect false lengths despite valid DAT hashes and stale CRCs.

Code: `tools/probe_details_checksum.py`, `tools/build_custom_save_candidate.py`, `tools/verify_custom_save_candidate.py`. Isolated result: `re_probes/custom_save_candidates/FC2-WOLF0-c2v1_custom_v3`.

No live save written. `.verify` unchanged, runtime acceptance open. Overall finding: `docs/tnc_astra_findings_20260923.md`.
