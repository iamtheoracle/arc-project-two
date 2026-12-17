# Oracle Arc Validation Recheck — 17 December 2026

## Scope

Repository: `iamtheoracle/arc-project-two`  
Pull request: [#11 — Repair Oracle Arc owner-tool foundation and verification regressions](https://github.com/iamtheoracle/arc-project-two/pull/11)  
Head branch: `fix/arc-pr7-python-syntax`  
Head commit at recheck: `e42b4dad41e1a918cbf4d2540415a467b10268b0`  
Base branch: `feat/arc-owner-tool-grants-and-console-api`  
Base commit at recheck: `f8c9c30896728e1e792df75d2b1e3d7837c2269c`

## Exact verification state

The previously referenced workflow run `43702984381` is **completed / cancelled**, not active.

- Workflow: Oracle Arc Verification
- Event: pull_request
- Created: 2026-11-15
- Last updated: 2026-11-18
- Head SHA: `e42b4dad41e1a918cbf4d2540415a467b10268b0`
- Conclusion: `cancelled`

Therefore the PR's Python test suite and isolated worker verification are **not currently proven passing** by that run.

## Required re-verification

The existing `.github/workflows/verify.yml` workflow is configured to run the following checks for a PR targeting `feat/arc-owner-tool-grants-and-console-api`:

1. Install the Python API/test dependencies.
2. Install rootless Podman and verify rootless execution.
3. Install ClamAV and refresh malware signatures.
4. Build the isolated plugin-worker image.
5. Build the ORBITS media-worker image and run real isolated media processor integration tests.
6. Build the separate offline ASR worker image and verify it fails closed without a provisioned local model.
7. Run ASR registration, isolation and failure-handling tests.
8. Execute the real isolated plugin worker and verify sandbox restrictions.
9. Run the complete Python test suite.

A fresh workflow run must complete successfully on the exact current PR head before PR #11 can be considered verified.

## Security invariants to preserve

- Tool execution requires the intersection of application capability, owner grant, worker capability and authenticated worker scope.
- No arbitrary tool IDs or client-supplied roles are trusted.
- Concierge planning and consequential-action confirmation remain separate grants.
- Document retrieval remains an explicitly registered capability.
- ORBITS workers remain isolated, network-disabled where required, read-only, least-privilege and fail-closed.
- This PR does not authorize production operation, deployment or unrestricted tool access.

## Next dependency

After PR #11 has fresh passing CI and receives review, continue the PostgreSQL control-plane workstream (A8): migration replay, least-privilege grants/revokes, tenant RLS, audit-chain integrity, transaction behavior and backup/restore evidence. Do not treat SQLite-backed paths as production PostgreSQL completion.

## Status vocabulary

- **Current:** verified in the current source tree.
- **Planned:** specified but not implemented.
- **Found-not-fixed:** observed defect or risk not yet resolved.
- **Blocked:** cannot proceed safely until a dependency or verification is available.
- **Operational:** only when deployed runtime and security evidence supports the claim.

No merge, deployment, force-push, destructive migration or production activation was performed for this recheck.
