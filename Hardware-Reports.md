# Hardware Reports

Measured data from real machines. Nothing here is claimed without measurement; untested targets stay marked NOT TESTED.

## Primary laptop (2026-10-03)

- Intel Alder Lake-UP3 (iGPU only, no CUDA) · 8 threads · 6GiB RAM · 258GiB NVMe
- Ubuntu 26.04.1 · system Python 3.14 · project venv Python 3.12
- Chatterbox Turbo CPU: ~20s load, ~12–22s per short sentence, RTF ~5–10, peak RSS ~3–4GiB
- Offline synthesis verified · 984 tests green
- Mic backend present (content recording NOT TESTED) · aplay present (audible output NOT TESTED by agent)

## Compatibility matrix

| Target | Status |
|---|---|
| Linux laptop | Primary runtime, tested |
| Android phone | Transport/app in progress, no device attached |
| Raspberry Pi | Edge node exists, audio HARDWARE-PENDING |
| GPU workstation | No CUDA hardware on record |

Full detail: `docs/hardware/laptop-2026-10-03.md` in the repo.
