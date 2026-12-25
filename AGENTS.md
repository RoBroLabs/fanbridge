# FanBridge

Robin's central RoBroLabs rules apply as well; this file adds what is particular to this repository.

A Dockerised Unraid service that reads disk temperatures and drives external PWM fan hardware over USB serial. Public repository.

## Layout

- `container/` (Python service, templates, built assets), `frontend/` (Vite source), `tests/`
- `fanbridge-link/` (RP2040 firmware, PlatformIO), `hardware/`, `unraid-templates/`

## Commands

- Backend setup (CI uses Python 3.15): `python -m pip install -r container/requirements.txt bandit==1.9.4 flake8==7.3.0 pip-audit==2.10.1 pytest==9.1.1`
- Test: `python -m pytest -q`
- Lint and audit: `flake8 container/ --count --select=E9,F63,F7,F82 --show-source --statistics`, `bandit -q -ll -r container`, `python -m pip_audit -r container/requirements.txt`
- Frontend (in `frontend/`, Node 26): `npm ci --ignore-scripts && npm run build`. Commit the regenerated `container/static/dist` and `container/templates/index.html`; CI fails if they differ.
- Firmware (in `fanbridge-link/rp2040/`): `python -m pip install platformio==6.1.19`, then `pio run`
- Image: `docker build -f container/Dockerfile .`

## Branches and releases

- `main` only; changes go through a pull request, which runs `PR Checks`.
- A push to `main` publishes the `edge` image.
- A `vX.Y.Z` tag publishes `latest` and versioned images and a GitHub release, with notes from the matching section of `RELEASE.md`.
- A `fw-vX.Y.Z` tag releases the firmware. It must match `FW_VERSION` in `fanbridge-link/rp2040/src/main.cpp`.

## Stricter rules

- FanBridge controls physical cooling. Keep the fail-safe behaviour (full speed on missing or stale data, and on lease or watchdog failure).
- Never tag a firmware release or set `DIY_FIRMWARE_HIL_APPROVED_VERSION` without Robin's word that the [DIY hardware release tests](https://github.com/RoBroLabs/fanbridge/blob/d5081356ade68bc1a60c482f1cfcbe1a6e9f51c0/fanbridge-link/README.md#diy-hardware-release-test) passed.
- Say plainly whether a change was tested on real hardware or only simulated.
