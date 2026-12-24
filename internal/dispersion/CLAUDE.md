# internal/dispersion

Paths are relative to the repository root.

- Reference data for dispersion tests: generated files from the article's
  experiment — `docs/investigation/_sanity/out*/` (120 files, now in-repo;
  the `_` prefix keeps `go build ./...`/`go vet ./...` from treating them
  as Go packages). Real reference numbers are in
  `docs/investigation/_sanity/README.md`. That's the full archival corpus;
  `internal/dispersion/testdata/` is the actual fixture location for
  future `internal/dispersion` tests (Go's `testdata/` convention,
  auto-excluded from the build): a "sharp" subset from both instruments,
  with its own README and reference numbers.
  The original article is `docs/investigation/SourceOfTheUnknown.md`; the
  11 external review reports are in `docs/investigation/reports/`.
