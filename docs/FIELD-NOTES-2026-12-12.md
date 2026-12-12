# Field notes 2026-12-12 — Docker-free main path re-test (fork: lifangtt)

Environment: clean Linux arm64 sandbox (no Docker, no TUN), Python 3 stdlib, curl,
mihomo v1.19.35 official release. Countries JP, KR, US. Times CST.

## What was reproduced

- `refresh_pool.py --dry-run` works end-to-end with mihomo >= 1.19.25 `type: openvpn`.
  Upstream note "disposable-Mihomo check failed for every candidate" did NOT reproduce here;
  most likely an old mihomo build without OpenVPN, or v1.19.27 (known OpenVPN TCP timeout bug).
- `--init` + one mihomo process: per-country loopback SOCKS answered with JP / KR exits;
  JP-HOME -> JP-OVPN-POOL fallback active. RSS ~47 MB with 8 OpenVPN proxies.
- No Docker and no TUN needed for this path. Docker is only for the legacy sticky gateway.

## Observations (one snapshot, will change)

- Official API returned 98 rows: JP 51 (17 SoftEther AS36599), KR 30, US 1, GB 0, HK 0.
  US/UK/HK hot-standby is effectively empty from the official API at this time.
- All 98 configs: same CA, AES-128-CBC, SHA1; 85 TCP / 13 UDP. Sharing one ca/cert/key
  set (OVPN_MATERIAL) across nodes is therefore valid.
- Post-connect results: JP verified 8, only 1 not flagged `proxy` by ip-api; KR verified 7,
  6 not flagged. KR exits often differ from the server IP (NAT pool), JP exits match.
- Throughput through single nodes from the US-hosted sandbox: ~2.7–8.3 MB/s.
- curl to claude.ai returns 403 from every IP tested, including plain datacenter IPs
  (Cloudflare bot check), so a curl status is not evidence of AI-service usability.

## Changes in this fork

1. Exit probe retries once (some handshakes finish after the first probe) and keeps the
   curl error text instead of a truncated command line.
2. Post-connect check runs on `HOMELINE_VERIFY_TOP` candidates (default 2 x depth), so a few
   drops no longer shrink the pool (before: JP 3 / depth 4; after: JP 4 / depth 4).
3. Records ip-api `proxy` flag and exit IP; with `HOMELINE_PREFER_CLEAN=1` (default) unflagged
   exits are ordered first in each pool. Flagged exits stay as later standbys, not dropped.
4. Dry-run summary adds `ip_api_clean` counts per country.
5. Docker-free systemd templates: `mihomo-homeline.service.example`,
   `homeline-refresh.service.example`.

Still unmeasured: failover time, long-run stability, behaviour behind a real ingress relay.
