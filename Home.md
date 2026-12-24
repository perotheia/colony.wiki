Welcome to the colony wiki!

## CI / Testing

- **[OTA e2e CI — setup, flow, and strategy](OTA-e2e-CI)** — the nightly integration
  gate: build platform → S3 → provision the `master` and `zonal` roles from S3 → deliver user apps over
  Mender OTA, in containers on a bridge network (the real rpi4↔jetson TIPC model),
  green on a stock GitHub-hosted runner. Strategy motivation + full CI setup +
  container-TIPC model.

## Fleet VPN

Rigs and the ground station share a separate, tag-governed tailnet: see [[Fleet VPN|Fleet-VPN]].
