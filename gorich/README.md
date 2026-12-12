# GoRich Speech Engine — maintenance policy

GoRich maintains an independent distribution and integration of Pronunciada. The initial development baseline uses the original source and unmodified acoustic assets. No claim of exclusive authorship of upstream code or models is made.

## Branches and release pinning

- `main`: integration and monitoring branch. May contain upstream changes that are not yet approved for GoRich applications.
- `gorich-stable`: initial compatibility baseline at `cd237df985c0124c57d1bed5a3b414d66d7c5e36`. The name means a pinned baseline, not production approval.
- `gorich/engine.lock.json`: independent GoRich version and source/asset provenance. Initial version `0.1.0-dev.1` is a development candidate, not a published release or PyPI package.
- Consumers must pin a full commit and the exact acoustic model and bundle checksums. Never resolve `main` or a mutable tag at runtime.

## Upstream intake

The workflow **GoRich - upstream monitor** runs weekly when GitHub Actions and scheduled workflows are enabled on this fork. It is read-only, compares the accepted upstream revision in the lock to upstream main, and emits a summary and warning if newer or different source exists. A successful check means the comparison ran successfully, not that the revisions match or that new code is approved. Actual comparison errors still fail the workflow. The monitor also runs when its workflow or engine lock changes on main.

For every update:
1. Create a candidate branch from the pinned baseline and merge the desired upstream revision there. Preserve Git ancestry and upstream licenses.
2. Review code, model and data provenance, license changes, checksums, API/ABI compatibility, and frontend/reference generation.
3. Run native and browser acoustic/regression tests with approved fixtures. Check performance, memory, offline behavior and release packaging.
4. Only after approval, update the stable branch and lock, increment the independent GoRich version, and publish immutable assets with attribution. Roll back by selecting the previous verified source and asset revision.

The fork does not publish the original Pronunciada package to PyPI. Its inherited release workflow is gated to the original repository. Inherited daily Mac/Windows jobs and automatic main-branch builds are restricted so the monitor does not cause unnecessary builds; explicitly requested test workflows and PR checks can still run.

## Licenses and source attribution

See the original [LICENSE](../LICENSE), [NOTICE](../NOTICE), [licensing documentation](../docs/LICENSING.md), and [per-file inventory](../pronunciada/data/LICENSES_SHIPPED.json). Preserve applicable Apache-2.0, CC BY, CC BY-SA, MIT and BSD notices. Mixed model bundles retain component-specific obligations; unresolved upstream questions are not resolved by renaming the engine. GoRich-specific integrations and user data are maintained separately; never place secrets or private product data in this public repository.

The GoRich application is responsible for distribution infrastructure, editorial catalogs and integration. No model upload, binary publication or automatic promotion is performed by the monitoring workflow.
