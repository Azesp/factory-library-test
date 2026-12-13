# Handover
Read [governance milestones](https://github.com/Azesp/azesp-governance/blob/main/MILESTONES.md), verify repository state and applicable acceptance gates before selecting work.

## Solution rollout (#2)
Codex interactive, owner-directed via Azesp/azesp-governance#184 and #90 comment 7666668245. Apply both formats to the existing generated library. Run solution compatibility alongside pinned quality jobs. Coordinate with the Governance factory overlay. Verify exact-head CI, both formats and configuration parity before independent acceptance. IDE verification remains pending. No publication or production pin change.

## Independent review follow-up (SOL-01 and SOL-02)

Inventory every C#, F# and VB project below the solution root, including generated source trees. Only .git, bin and obj directories are ignored. A nested project missing from both files must fail validation. Symlinks are unsupported.

Public same-repository PRs and main pushes only. Fork, unavailable head, private source, incomplete tree, submodule and mismatched archive inputs fail closed. The contents-read token is used only to request the immutable Git tree. The job checks each public archive file against its Git blob ID before running repository code. No privileged target event or fallback to a different revision.

The owner-directed Governance #184/#185 compatibility run reuses the existing pinned DevOps build-test workflow and its existing dependency graph for SLNX. The quality workflow retains canonical SLN restore, build and test. R01D authorizes only isolated dependency-free probes. It does not authorize external package adoption. No separate SDK download or external-feed restore is performed by the inventory job. Keep existing audit, SBOM, provider, licensing and independent review gates. Separate suitability approval remains mandatory for new dependencies or production adoption. IDE compatibility is unverified.

## SOL-05/06/07 review corrections

Codex interactive, issue #2. Reject unsupported SLNX attributes, nested projects, folder nesting and configuration overrides. Retain explicit Debug and Release Any CPU mappings in SLN and SDK defaults in SLNX. Validate tar inventory, Git object IDs, entry types and executable flags before executing any repository code. Reject unexpected or missing paths and compare the materialized tree. Canonical sources live in Azesp/azesp-governance under scripts/library-solutions. Run python3 scripts/check-solution-copies.py /path/to/sibling-checkouts from governance to detect drift.
