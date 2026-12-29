---
name: apply-guidelines
description: Check completed Indevolt Modbus integration changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] The change is made in the right place: register decoding in the
      `indevolt-modbus` library, entities in the Home Assistant core draft and
      copied with `scripts/sync.py`. `transport.py` and the repository
      metadata are changed here.
- [ ] After a sync, the diff contains only the intended changes.
- [ ] Entity keys, unique IDs and enum codes are unchanged. A new or changed
      name or default is recorded in `docs/`.
- [ ] Units, device classes and decoded values are right, and the Energy
      dashboard still accepts the energy sensors and the battery state of
      charge.
- [ ] Telemetry, settings and device information keep their separate polling
      intervals, and polling stops when the entry unloads.
- [ ] `strings.json` and `translations/en.json` change together.
- [ ] The integration `version` is unchanged unless a release was requested,
      and nothing was tested by writing to a real device.

## Checks

Confirm that the checks relevant to the change passed: `scripts/lint` and
`pytest -q`.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.
