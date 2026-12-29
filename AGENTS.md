# Indevolt Modbus for Home Assistant

Home Assistant custom integration for Indevolt batteries, distributed through
HACS. It uses the separate `indevolt-modbus` library from PyPI.

- Register decoding belongs in the `indevolt-modbus` library. Entity changes
  belong in the Home Assistant core draft in the sibling checkout
  `../home-assistant-core`; `scripts/sync.py` copies them here.
- `transport.py` and the repository metadata are maintained here, and the sync
  leaves them alone. Check the diff after every sync.
- Keep entity keys, unique IDs and enum codes stable; display names may change.
  The files in `docs/` record why each name and default was chosen.
- Verify with `scripts/lint` and `pytest -q`, in a virtual environment with
  `requirements_dev.txt` (Python 3.14).
- Do not change the integration `version`, tag or publish a release unless
  asked. Never write to a real device or a live Home Assistant to test.

Before finishing work, follow the
[apply-guidelines skill](.agents/skills/apply-guidelines/SKILL.md).

Read `.agents/skills/update-dependencies/SKILL.md` before updating dependencies.
