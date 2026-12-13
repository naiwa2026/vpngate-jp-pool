# vpngate-jp-pool

Japan residential-broadband node pool from [VPN Gate](https://www.vpngate.net/)
public volunteers, auto-refreshed every 3 hours by GitHub Actions using
[erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub)
(pinned commit, MIT).

- Subscription (Mihomo proxy-provider format): `jp.yaml` in this repo
  - `https://raw.githubusercontent.com/naiwa2026/vpngate-jp-pool/main/jp.yaml`
  - CDN mirror: `https://cdn.jsdelivr.net/gh/naiwa2026/vpngate-jp-pool@main/jp.yaml`
- Pool rules: Japan only, TCP OpenVPN only, public-vpn relay nodes and
  hosting-flagged spares removed, refresh fails closed (old pool kept)
  if fewer than 3 clean nodes remain.
- Nodes are public volunteer exits (account `vpn`/`vpn`). They are meant
  to sit behind a front proxy via `dialer-proxy`; direct OpenVPN from
  mainland China is interfered with.
- Volunteer operators can see destination IPs like any VPN provider.
  Do not use for important accounts, passwords, or payments.
