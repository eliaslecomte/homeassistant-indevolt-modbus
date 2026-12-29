---
name: update-dependencies
description: Update the tooling and package dependencies of this repository, with its check commands, landing rule and known blocked updates. Use when asked to update, bump or audit dependencies here, or when a dependency update is blocked.
---

# Update dependencies

<!-- workflow: example=update-dependencies version=2026-12-29 -->

Home Assistant custom integration tested with pip requirements files.

## System tooling updates

Python has no LTS line. CI uses Python 3.14; run the checks with the same version in a virtual environment
outside the checkout, never with the system pip.

## Package updates

1. `requirements_dev.txt` includes `requirements_common.txt` and `requirements_lint.txt`. Compare every pin
   with PyPI and keep exact pins.
2. Keep `indevolt-modbus` equal in `requirements_common.txt` and `manifest.json`, and only pin a version that is
   on PyPI.
3. Install in the virtual environment, then verify:

   ```bash
   pip install -r requirements_dev.txt
   pip check
   ruff check .
   ruff format . --check
   pytest -q
   ```

4. Hassfest and HACS validation run in CI. Never deploy to or restart a live Home Assistant to test an update.

## Landing

Pushing to `main` runs checks and publishes nothing. A routine update that passes every check can land on
`main`; anything else goes through a pull request. Do not change the integration `version`, tag, or publish a release.

Commit as `chore(deps): ...`. Look for an open dependency pull request first and reuse it when it fits.

## Known caveats and blocked updates

Recheck every entry on each run. Remove it once the blocker is gone, and add new ones in the same change as
`- <package> <version>: blocked by <reason> (evidence, date); recheck when <condition>.`

- `homeassistant` 2026.10.1 and `pytest-homeassistant-custom-component` 0.13.372 are held on purpose: they
  test the minimum version in `hacs.json` (2026-12-07). Move them only together with that minimum.
- `pymodbus` 3.13.1 matches the version Home Assistant 2026.10.1 uses; it moves with Home Assistant.
- `habluetooth` 7.1.2 is the version in Home Assistant's `package_constraints.txt`; it moves with Home Assistant.
  10.x removes `recover_adapter`, which the pytest plugin patches (2026-12-30).
