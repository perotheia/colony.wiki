# OTA end-to-end CI — setup, flow, and strategy

The **nightly OTA e2e** is colony's integration gate: it reproduces the *real* field
workflow — build a versioned platform, push it to S3, provision two boards from S3,
then deliver user apps over Mender OTA — entirely in containers, on every nightly,
on a stock GitHub-hosted runner. If a colony provisioning/orchestration change, a
theia packaging change, or a ground-station enroll/OTA change breaks the field flow,
this catches it before the hardware does.

The flow, the strategy, the topology and the CI setup are described in the colony
repository: [`docs/ci/ota-e2e.md`](https://github.com/perotheia/colony/blob/main/docs/ci/ota-e2e.md).
The test itself is in [`test/ota-e2e/`](https://github.com/perotheia/colony/tree/main/test/ota-e2e).
