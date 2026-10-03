# Device Setup (Android + Raspberry Pi)

JARVIS controls devices through a typed fabric: every command is authorized, bound, and audited. No raw shells, no standing permissions.

## Android node

```bash
jarvis device android register --name "pixel" --model "..." --app-version "..."
jarvis device android pair --device <id> --code <6-digit> --node <node-id>
jarvis device android trust --device <id> --reason "..."
jarvis device android command --device <id> --command device.battery
```

Approvals are durable and cross-process: one terminal requests, another approves by token prefix (`device approvals watch`, `approve --approval <prefix>`).

## Raspberry Pi edge node

```bash
jarvis pi list | show | pair | trust | revoke | status | health
jarvis pi command --device <id> --command pi.system.cpu
jarvis pi approve --device <id>
```

Pi audio is HARDWARE-PENDING (not yet tested on a board). Voice on Pi is a roadmap milestone, not a claim.

Full contracts: `docs/ANDROID_NODE.md`, `docs/ANDROID_TRANSPORT.md`, `docs/RASPBERRY_PI_NODE.md`, `docs/DEVICE_FABRIC.md`.
