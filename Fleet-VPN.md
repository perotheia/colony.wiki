# Fleet VPN (Tailscale)

The fleet uses its **own tailnet**, separate from the developers' one. Access is by **tag**, fixed by the
pre-authorised key a device joins with:

| Tag | Who | May reach |
| --- | --- | --- |
| `tag:fleet-gs` | ground station + provisioning server | every rig, all ports |
| `tag:fleet-rig` | every rig | the GS only: `tcp:443` (Mender), `udp:14550-14560` (MAVLink); never another rig |

Both tags are owned by `autogroup:admin`. The policy (with its self-tests) is versioned in the colony repo:
[`docs/tailscale-fleet-policy.hujson`](https://github.com/perotheia/colony/blob/main/docs/tailscale-fleet-policy.hujson).

**Day-0 enrollment:** the provisioning server mints a single-use, pre-authorised, tagged, short-lived key
(`ground-station/enroll/tailscale_client.py`, `TS_API_TOKEN` kept only on that server, mode 600), delivers it
to `/etc/theia/manifest/<machine>/certs/vpn.authkey` (com `Provision()` via `rig_enroll.py`, or out-of-band),
and `colony provision` joins the rig (`ansible/tasks/install-tailscale.yml`). Rigs without apt (TI Arago / Yocto,
e.g. the SK-TDA4VM) get Tailscale's pinned static build.

Full details, the API calls, and what was verified on the bench (panzer + BeagleBone AI-64 + SK-TDA4VM, 2026-11-19):
[`docs/fleet-vpn.md`](https://github.com/perotheia/colony/blob/main/docs/fleet-vpn.md).
