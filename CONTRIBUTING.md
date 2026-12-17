# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's contract and docs.
2. Run ordinary Go tests for the affected package before editing.
3. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable entries in the
[specification decision register](docs/specification-decisions.md), and complete
the Specification Decisions section of the pull request template. An unresolved
interpretation or stale source pin is release-blocking; peer behavior cannot
silently select policy. When no maintained software peer is practical, record
the differential lane as not assessed instead of implying agreement.

Mutation testing is optional and local, not a required PR status.

Do not add machine-specific paths, bypass flags, broad mutation exclusions, or
aggregate quality metrics that hide a failing package.

## Verification

Use Go 1.27.2 for development and ordinary CI; the public minimum remains
Go 1.27.0. An ordinary standalone checkout is sufficient, without sibling
repositories. The sole root module declares no services or test tags; its wire
adapters are packages in this module, not sibling or nested modules.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.

CI also runs `scripts/check-architecture.sh`, `scripts/check-security.sh` and
`scripts/check-docs.sh`, and a short fuzz smoke for each of the three root fuzz
targets. Ordinary tests run deterministic seeds and saved corpora. Select the
fuzz target affected by your change for longer local exploration:

```bash
go test . -run '^$' -fuzz '^FuzzParseAndTextRoundTrip$' -fuzztime=2s
```

glippy accepts the existing findings recorded in `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

For exact-unit, ratio or logistics changes, select the maintained canonical
unit and pinned carrier fixtures rather than inferring policy from a peer:

```bash
go test . -run '^Test(EveryFiniteUnitRatioAgainstCanonicalUnit|OfficialExactUnitDefinitions|DBSchenkerEuroPalletLoadingMetreFixture|CarrierVolumetricWeightFixtures|DSVEuroPalletVolumetricIndexFixture)$' -count=1
```

Preserve all pinned fixture/source authority. Report unavailable or failing
checks without claiming release readiness. CI/configuration-only changes do
not require a library release.

## Selected Assurance

No periodic fuzz or mutation exploration is configured. Deterministic parser
seeds and the CI fuzz smoke cover the affected text/JSON/XML-SQL inputs;
focused manual exploration remains available through the commands above.
Canonical-unit, exact-ratio and carrier fixtures address the numerical contract,
while the named context-isolation race addresses concurrent calls. A rotating
parser campaign would not strengthen those authority or concurrency proofs.
Select relevant fixtures and consumers for their material risk rather than
repeating every campaign after unchanged inputs.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
