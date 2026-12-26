## Summary

## User-facing change

## Verification

- [ ] Every path in `install-manifest.txt` exists and matches the runtime skill layout
- [ ] `./install.sh --dry-run` or `.\install.ps1 -DryRun` and `-Doctor` pass
- [ ] `SKILL.md` and `references/` contain no internal development traces, version logs, or external script dependencies
- [ ] Any updated examples or subfield references pass `references/core/plain-ec-prose.md` and `references/core/claim-and-evidence.md`

## Notes
