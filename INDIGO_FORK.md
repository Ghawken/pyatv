# Ghawken/pyatv – `indigo` branch

Upstream `postlund/pyatv` master (v0.18.0, last commit 2026-06-19) plus open upstream PRs
used by the Indigo appleTV plugin. Version: `0.18.0.post3`.

| PR | Summary |
|----|---------|
| #2894 | Fix AirPlay PIN pairing on tvOS 27 (X-Apple-Client-Name) |
| #2920 | AirPlay: raise on pair-setup error TLVs instead of hanging at SETUP |
| #2945 | core: close protocols when connect fails (no leaked connections on retry) |
| #2911 | mdns: don't stop a unicast scan before results stabilize |
| #2930 | scan: ask for every service type in the zeroconf unicast fallback |
| #2936 | scan: skip service names zeroconf refuses instead of aborting |
| #2926 | mDNS: ignore truncated DNS headers |
| #2931 | mdns: group multicast responses per device, not per source address |
| #2939 | companion: raise when a response carries an error code |
| #2935 | companion: do not dispatch unknown volume |
| #2897 | mrp: handle NaN elapsed time when calculating position |
| #2924 | Preserve AirPlay remote control authentication errors |
| #2917 | mrp: report a HomePod stereo pair leader as powered on |
| #2850 | raop: fix read-side deadlock in PatchedIceCastClient |
| #2942 | airplay: zero-pad lower word when parsing features |
| #2907 | typing fix for devices/device_uids |
| #2909 | test fixtures for newer zeroconf |
| #2949 | Add Apple TV 4K (4th generation) – AppleTV18,1 / J265AP |
| #2953 | mrp: set active client from now-playing player on tvOS 27.2 (app/play state no longer blank) |
| #2957 | companion: fix positive XID serialization (command timeouts) |
| #2954 | mrp: fix remote artwork URLs rejected by Apple image server |
| #2947 | Support srptools 2.0 (pairing crash with srptools 2.0.0) |
| #2962 | Add HomePod Mini (2nd generation) – AudioAccessory11,1 |
| #2952 | Support Apple HomeView remote control and device model – HomeAccessory17,1 |
| #2961 | mrp: log age of last received message when closing (diagnostics) |

Conflicts resolved by hand: #2894 vs #2920 (`airplay/auth/hap.py`), #2931 vs #2926 (`core/mdns.py`, tests),
#2949/#2962/#2952 all used `DeviceModel` value 14 → AppleTV4KGen4 = 14, HomePodMiniGen2 = 15, HomeView = 16
(values differ from upstream PRs; compare by name, not number). Generated docs/api HTML not regenerated.

Note: #2930 was closed (not merged) by its author upstream on 2026-12-01; kept here as it is a valid fix.
Full test suite: 1379 passed, 6 skipped (with srptools 1.0.1 and 2.0.0).

Update: `git fetch upstream && git checkout indigo && git merge upstream/master`, re-run tests,
bump `PATCH_VERSION` in `pyatv/const.py`.
