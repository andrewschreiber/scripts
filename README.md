# scripts
Install OpenAI Gym
```
bash <(curl -Ls https://raw.githubusercontent.com/andrewschreiber/scripts/master/gym_installer.sh)

```
https://medium.com/@thelastalias/simple-setup-of-openai-gym-on-macos-287cf0194ac2

[![Demo Video](https://img.youtube.com/vi/7yi0P8NQK98/0.jpg)](https://youtu.be/7yi0P8NQK98)

## uscwoap: CVE-2026-112445 (macOS `com.apple.xpc.uscwoap` root shell)

Offered by [Sour](https://usesour.com). **The real fix is to update to macOS 27.2 or later**, where Apple
removed the vulnerable daemon. This script is a stopgap for SIP-disabled Macs and VMs that cannot update yet.

Check (no sudo, changes nothing):
```
curl -sL andrewschreiber.github.io/scripts/uscwoap | sh
```

Protect a SIP-off Mac (same command with `sudo`; sets one persistent launchd disable override,
installs nothing, safe to re-run):
```
curl -sL andrewschreiber.github.io/scripts/uscwoap | sudo sh
```

Undo: `curl -sL andrewschreiber.github.io/scripts/uscwoap | sudo sh -s -- --unpersist`. Help: `--help`.
On a SIP-on Mac it refuses and tells you to update. No network calls, no telemetry. Source: [`uscwoap`](uscwoap).
