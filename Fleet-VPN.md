# Fleet VPN (Tailscale)

The fleet uses its **own tailnet**, separate from the developers' one. Access is by **tag**, fixed by the
pre-authorised key a device joins with.

The VPN is one of a board's network zones. What a zone may carry, and why being on the VPN proves nothing by
itself, is stated in the [security model](https://github.com/perotheia/theia/wiki/Security-Model#7-networks-and-zones); this page and the policy file are its
mechanism and follow it.

The tags and what each may reach, the API token and the enrollment of a rig are described in the colony
repository: [`docs/fleet-vpn.md`](https://github.com/perotheia/colony/blob/main/docs/fleet-vpn.md). The ports are
those of the policy file, versioned beside it:
[`docs/tailscale-fleet-policy.hujson`](https://github.com/perotheia/colony/blob/main/docs/tailscale-fleet-policy.hujson).
