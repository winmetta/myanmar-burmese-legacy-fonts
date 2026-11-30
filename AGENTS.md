# AGENTS.md: Myanmar Burmese Legacy Fonts (`winmetta/myanmar-burmese-legacy-fonts`)

This repository is an archive of legacy Burmese fonts (Zawgyi, the Win Innwa family and some Unicode fonts), gathered from five public sources so anyone working with old Burmese text can find the font that displays it. Win Metta compiled it on 2026-11-26. It holds font files and documentation only, no application code.

Read [README.md](README.md) for the sources, licence notes and how each collection was cleaned, [FONTS.md](FONTS.md) for the catalogue of every font, and [clamav-scan.md](clamav-scan.md) for the malware scan.

## 1. Repository Layout

- One directory per source, each a copy of its upstream kept as close to the original as possible: `dafontfree.net/`, `swanbros-free-myanmar-burmese-fonts/`, and `<owner>-<repo>/` for GitHub sources (`KhunHtetzNaing-AllZawgyiFont/`, `moekyawsoe-Myanmar-Fonts/`, `aungthumoe5-zawgyi-on-mac/`). Upstream READMEs and licences stay inside them.
- `FONTS.md`: catalogue of every unique font (by SHA-256 of the file), with all files that hold the same content.
- `clamav-scan.md` and `clamav-scan-output.txt`: result of the one-time ClamAV scan.
- `.github/workflows/ci.yml`: the `checks` job (gitleaks history scan, PR title check). `mise.toml` pins `gitleaks`. Dependabot updates GitHub Actions monthly.

## 2. Rules

- **Never edit, rename, convert or "fix" a font file.** The archive is useful because the files are exactly what the sources published. A font that looks wrong stays as it is, and the catalogue notes it.
- **Fonts plus the upstream docs, nothing executable.** Besides font files (and their web-font companions such as `.woff`, `.eot` and `.svg`), the sources keep their own README, licence and demo files, for example `KhunHtetzNaing-AllZawgyiFont/index.html`. Leave those as they are. Don't add executables, installers, archives or profiles, and don't add duplicates with the same file name in the same source. The README describes what was removed from each source.
- **Keep the docs in step with the files.** When a font is added or removed, update `FONTS.md` (a font appears once per unique content, with all matching files listed), the README's source table (file counts and sizes) and the licence notes. When files are added, run a ClamAV scan again and update `clamav-scan.md`.
- **Record the licence and source of anything new.** Keep the upstream licence file inside the source's directory, and add what the source states (including "no licence stated") to the README's licence notes. Don't add a font whose stated licence forbids redistribution.
- **Unicode for new content.** Win Metta's own content is always Unicode (Myanmar block `U+1000`–`U+109F`), never Zawgyi. These fonts are for reading and rescuing old text. Convert legacy text with the converter in `winmetta-platform` rather than writing new text in Zawgyi.
- **The repository is large (about 400 MB).** Don't clone it, copy it or run whole-tree tools on it unless the task needs that. Point people to a single file's **Download raw file** link instead. Don't commit `.DS_Store` or other generated files.
- **Public repository: no secrets or personal data.** The `checks` job scans the full history with gitleaks, and secret scanning with push protection is on.

## 3. Conventions

- **Tooling & commits:** use `mise` (never `nvm`) for tools, Conventional Commits, and run the `local-change-review` skill before every commit.
- **Pull requests:** squash-merged, with a Conventional Commits title ending in the head branch in square brackets. The `default` ruleset requires a PR, resolved review threads and a passing `checks` job. Repository settings follow §3 of [`AGENTS-base.md`](https://github.com/winmetta/.github/blob/main/AGENTS-base.md) in the `winmetta/.github` repository.
- **Docs formatting:** `FONTS.md` disables markdownlint `MD033` for inline HTML, and its tables are wide. Keep that style when editing it. CI does not lint Markdown.
