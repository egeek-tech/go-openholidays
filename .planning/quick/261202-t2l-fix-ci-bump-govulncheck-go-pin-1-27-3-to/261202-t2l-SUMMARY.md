---
phase: quick-261202-t2l
plan: 01
subsystem: infra
tags: [ci, github-actions, govulncheck, go-toolchain, version-pinning, dependabot]

# Dependency graph
requires:
  - phase: quick-261025-vbj
    provides: "the vuln-job pin-rationale record (manifest-lag incident, standing bump rule, dated 2026-09-24 and 2026-10-25 paragraphs) that this task extends"
provides:
  - '`vulnerabilities (govulncheck)` pinned to Go "1.27.4" (quoted exact patch), on which the CI-built govulncheck v1.10.0 reports "No vulnerabilities found."'
  - "Dated 2026-12-02 paragraph appended to the vuln pin record (L403-L414); L1-L402 byte-identical to ef1cda5"
  - "Proof that the commit composes with Dependabot commit 26c3652 (setup-go 7.0.0 -> 7.1.0): git merge-tree is conflict-free"
affects: [ci, dependabot]

# Actuals (#2632) - same estimateTokens scale (chars/4) as the plan's estimate.
actuals:
  tokens: 375         # chars/4 over the realized diff ef1cda5..HEAD -- ci.yml (1499 chars); the whole changed file is 19292 chars (4823)
  tasks: 3
  commits: 1          # MEASURED: git rev-list --count ef1cda5..HEAD -- .github/workflows/ci.yml = 1; git rev-list --count 6d27598..HEAD = 1

# Commit-claim reconciliation (#3968) - base read from the scratchpad ledger (see Deviations 2)
commits: 1
plan_head_before: 6d275983a35b05f1d0728a4d2c62d1fed1454af9
plan_head_after: d5943ad4d742575a4122d62fbb106f33e8dcddf2

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Exact-pin security gate: the pin is read from the workflow by a YAML parser, resolved to the official toolchain, and proven with one CI-built scanner binary against both the new value (clean) and the replaced value (negative control)"

key-files:
  created: []
  modified:
    - '.github/workflows/ci.yml - vuln job `Set up Go` go-version "1.27.3" -> "1.27.4"; one dated 2026-12-02 comment paragraph appended to the pin record'

key-decisions:
  - "Pin 1.27.4 by the standing rule in the step comment (the pin tracks the newest patched stable): https://go.dev/dl/?mode=json lists go1.27.4 first (stable), then go1.26.11, and GO-2026-6859 is fixed in go1.27.4"
  - 'Commit typed `ci:` per Gold Rule 6: release-please-config.json line 23 is `{ "type": "ci", "section": "CI", "hidden": true }` (non-releasing); internal CI tooling, no consumer-facing effect, fixes no shipped defect'
  - "Co-Authored-By trailer names the model that actually made the commit (Claude Opus 5.5), not the plan's fixed literal (Claude Sonnet 5.5); see Deviations 1"

patterns-established:
  - "Vuln-pin record stays append-only: each bump adds one dated paragraph naming the advisory, the exit code on the old pin, and the post-fix result"

requirements-completed: [CI-VULN-PIN-CURRENT]

coverage:
  - id: D1
    description: 'The vuln job pins exactly "1.27.4", and govulncheck built the CI way under official go1.27.4 reports no vulnerabilities; on the replaced value 1.27.3 it exits 3 on GO-2026-6859 only'
    requirement: "CI-VULN-PIN-CURRENT"
    verification:
      - kind: integration
        ref: "GATE-T1 (run twice, second run = tracer feedback gate): official go1.27.4, govulncheck v1.10.0 ./... -> 'No vulnerabilities found.', exit 0"
        status: pass
      - kind: integration
        ref: "GATE-T1 negative control: official go1.27.3, same scanner binary -> exit 3, 'Vulnerability #1: GO-2026-6859', 'Found in: net/http@go1.27.3', 'Fixed in: net/http@go1.27.4'"
        status: pass
    human_judgment: false
  - id: D2
    description: "One dated 2026-12-02 paragraph appended to the vuln pin record; every earlier line byte-identical; the parsed workflow equals the base except for the one value; actionlint clean"
    verification:
      - kind: other
        ref: "GATE-T2 -> 'yaml: ok', 'actionlint: base exit 0, edited exit 0, introduced findings: none', GATE-T2-PASS"
        status: pass
    human_judgment: true
    rationale: "The gate proves structure, literals and containment; whether the prose reads clearly is reviewer judgment"
  - id: D3
    description: "Exactly one `ci:` commit touching only .github/workflows/ci.yml, composing conflict-free with Dependabot commit 26c3652; nothing pushed"
    verification:
      - kind: other
        ref: "GATE-T3-MERGE (G5) -> merge-tree c06bf5c4e59b38ef7597ad258d54a5dcd899f987, merged vuln step carries the v7.1.0 SHA and go-version \"1.27.4\", GATE-T3-MERGE-PASS"
        status: pass
      - kind: other
        ref: "GATE-T3-COMMIT verbatim -> exit 1, no PASS line: fails only on its trailer literal (Claude Sonnet 5.5); the same command with only that literal set to the trailer actually written (Claude Opus 5.5) -> GATE-T3-COMMIT-PASS"
        status: fail
    human_judgment: true
    rationale: "The verbatim commit gate fails by deliberate deviation on the Co-Authored-By trailer; whether to keep the accurate trailer or amend to the plan's literal is the orchestrator's or the user's call"

# Metrics
duration: 8min       # 483 s from plan start (2026-12-02T20:28:44Z) to SUMMARY write (2026-12-02T20:36:47Z)
completed: 2026-12-02
status: complete
---

# Quick Task 261202-t2l Plan 01: govulncheck Go pin 1.27.3 -> 1.27.4 Summary

**The `vulnerabilities (govulncheck)` job now pins Go "1.27.4". On it, govulncheck v1.10.0 (built the CI way) reports "No vulnerabilities found.", while the replaced go1.27.3 exits 3 on GO-2026-6859 alone. The pin record gains one dated 2026-12-02 paragraph, and the single `ci:` commit d5943ad merges conflict-free with Dependabot's setup-go 7.1.0 commit 26c3652.**

## Performance

- **Duration:** 8 min (483 s, measured)
- **Started:** 2026-12-02T20:28:44Z
- **Completed:** 2026-12-02T20:36:47Z
- **Tasks:** 3 of 3
- **Files modified:** 1 (`.github/workflows/ci.yml`)

## Accomplishments

- Vuln job `Set up Go` pin moved from "1.27.3" to "1.27.4" (quoted, 10-space indent kept; the `uses:` and `cache: true` lines are byte-identical).
- The pin was proven end to end on official toolchains with one CI-built scanner binary: clean on go1.27.4, and exit 3 on exactly GO-2026-6859 on go1.27.3.
- The pin record was extended with the planner-validated 12-line block (separator plus an 11-line paragraph) after L402; L1-L402 are byte-identical to ef1cda5.
- One `ci:` commit, `d5943ad`, touches only ci.yml. `git merge-tree` with 26c3652 is conflict-free, and the merged vuln step carries both changes.

## Task Commits

1. **Task 1 (tracer): vuln job Go pin "1.27.3" -> "1.27.4"**: no commit (per plan)
2. **Task 2: dated 2026-12-02 record**: no commit (per plan)
3. **Task 3: single commit**: `d5943ad` `ci: bump govulncheck Go pin to 1.27.4 for GO-2026-6859` (ci)

**Plan metadata:** owned by the orchestrator's final `chore(quick-261202-t2l)` commit (this SUMMARY is uncommitted)

## Root Cause

PR #74 (Dependabot, actions/setup-go 7.0.0 -> 7.1.0) is red only on `vulnerabilities (govulncheck)` (verified_facts 1, orchestrator). Its commit 26c3652 changes only setup-go `uses:` lines: 3 files, 9 insertions and 9 deletions, re-checked here. The vuln job pinned go1.27.3. GO-2026-6859 (CVE-2026-97054, "HTTP/1 server crash due to MaxBytesReader header race in net/http") was published to vuln.go.dev on 2026-11-11T02:51:11Z, with stdlib ranges fixed 1.26.11 and introduced 1.27.0-0 / fixed 1.27.4 (read from https://vuln.go.dev/ID/GO-2026-6859.json). On the Go sources at ef1cda5 (unchanged; `git diff --quiet ef1cda5 -- '*.go' go.mod go.sum` exits 0), govulncheck on go1.27.3 exits 3 on that one finding, so the cause is the pin, not the bump.

The module runs no HTTP server: no non-test .go file (28 scanned) matches `MaxBytesReader|MaxBytesHandler|http\.Server|ListenAndServe|http\.HandleFunc|ServeMux` (grep exit 1). It is still flagged because the OSV entry lists 149 `net/http` symbols, client ones included (`Client.Do`, `Client.Get`, `CanonicalHeaderKey` are present). The scan's example traces reach `http.Client.Do`, `http.Header.Get`, `http.CanonicalHeaderKey` and similar symbols.

## Gate Evidence

Log directories (all outside the checkout, under the session scratchpad `/tmp/claude-1000/-data-git-private-egeek-tech-go-openholidays/62949318-6248-49dc-9ca4-9cf9e04268b4/scratchpad/`):
- GATE-T1 run 1: `/tmp/claude-1000/-data-git-private-egeek-tech-go-openholidays/62949318-6248-49dc-9ca4-9cf9e04268b4/scratchpad/tmp.oOmebTrAX7`
- GATE-T1 run 2 (tracer feedback gate): `/tmp/claude-1000/-data-git-private-egeek-tech-go-openholidays/62949318-6248-49dc-9ca4-9cf9e04268b4/scratchpad/tmp.ncbWdHksLy`
- GATE-T2: `/tmp/claude-1000/-data-git-private-egeek-tech-go-openholidays/62949318-6248-49dc-9ca4-9cf9e04268b4/scratchpad/tmp.CFem9EJgFx`
- GATE-T3-MERGE: `/tmp/claude-1000/-data-git-private-egeek-tech-go-openholidays/62949318-6248-49dc-9ca4-9cf9e04268b4/scratchpad/tmp.00PZZGiWaN`
- OSV entry snapshot: `/tmp/claude-1000/-data-git-private-egeek-tech-go-openholidays/62949318-6248-49dc-9ca4-9cf9e04268b4/scratchpad/osv.tBOY7V/GO-2026-6859.json`

| Gate | Command | Key output line | Exit |
|------|---------|-----------------|------|
| T1 precondition (a) | `git diff --quiet ef1cda5 -- .github/workflows/ci.yml` | (no output: identical) | 0 |
| T1 precondition (b) | `curl -fsS 'https://go.dev/dl/?mode=json' \| jq -r '[.[] \| select(.stable)][0].version'` | `go1.27.4` (full list: go1.27.4 stable, go1.26.11 stable) | 0 |
| Toolchain identity | `env PATH=<toolchain>/bin:$PATH GOTOOLCHAIN=local go version` | `go version go1.27.3 linux/amd64` / `go version go1.27.4 linux/amd64` (system go is `go1.27.4-X:nodwarf5`, not used) | 0 |
| GATE-T1, run 1 | Task 1 `<automated>`, verbatim | `GATE-T1-PASS` | 0 |
| GATE-T1, scanner install | `go install golang.org/x/vuln/cmd/govulncheck@latest` (go1.27.4, GOBIN=$W/bin) | `install.log` empty; `go version $GV` -> `$GV: go1.27.4` | 0 |
| GATE-T1, `@latest` resolution | `go version -m $GV` | `mod golang.org/x/vuln v1.10.0 h1:W/Im35AGknunDiqBysVe9VoMfaeTJE7lptrD+1s//aE=` | 0 |
| GATE-T1, control version | `$GV -version` on go1.27.3 | `Go: go1.27.3` / `Scanner: govulncheck@v1.10.0` / `DB updated: 2026-11-24 15:56:00 +0000 UTC` | 0 |
| GATE-T1, negative control | `$GV ./...` on go1.27.3 | `Vulnerability #1: GO-2026-6859` (only one), `Found in: net/http@go1.27.3`, `Fixed in: net/http@go1.27.4` | 3 |
| GATE-T1, proof version | `$GV -version` on go1.27.4 | `Go: go1.27.4` / `Scanner: govulncheck@v1.10.0` | 0 |
| GATE-T1, proof | `$GV ./...` on go1.27.4 | `No vulnerabilities found.` | 0 |
| GATE-T1, run 2 (tracer feedback gate, auto mode) | Task 1 `<automated>`, verbatim | `GATE-T1-PASS`; every evidence file identical to run 1 | 0 |
| Claim check (read-only) | `curl -fsS https://vuln.go.dev/ID/GO-2026-6859.json` + jq | published `2026-11-11T02:51:11Z`; alias `CVE-2026-97054`; `net/http: 149 symbols`; `CanonicalHeaderKey, Client.Do, Client.Get` present | 0 |
| Claim check (read-only) | grep of server symbols over 28 non-test .go files | no match | 1 (no match) |
| GATE-T2 | Task 2 `<automated>`, verbatim | `yaml: ok` / `actionlint: base exit 0, edited exit 0, introduced findings: none` / `GATE-T2-PASS` | 0 |
| GATE-T2, diff scope | `git diff -U0 ef1cda5 -- ci.yml` | 1 removed line (`go-version: "1.27.3"`), 13 added (new pin + 12 comment lines); 418 -> 430 lines; 23 `uses:` and 9 other `go-version:` lines unchanged; widest new line 75 chars | 0 |
| T3 precondition | `git cat-file -e 26c3652^{commit}` | parent ef1cda5; subject `chore(deps): bump actions/setup-go from 7.0.0 to 7.1.0` | 0 |
| Step 0 commit guard | HEAD/protected-branch assertion (SEQUENTIAL=true) | branch `ci/vuln-toolchain-go-1.27.4`, `is-protected` = false | 0 |
| GATE-T3-COMMIT, verbatim | Task 3 first `<automated>`, verbatim | no PASS line: the trailer assertion expects `Claude Sonnet 5.5`; actual last line `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` | 1 |
| GATE-T3-COMMIT, supplementary | same command, only the trailer literal changed to the trailer actually written | `GATE-T3-COMMIT-PASS (supplementary variant, trailer literal substituted)` | 0 |
| GATE-T3-MERGE (G5) | Task 3 second `<automated>`, verbatim | `note: origin/dependabot/github_actions/actions/setup-go-7.1.0 still points at 26c36520bb33797909778b7f03124978cbaefea4` / `GATE-T3-MERGE-PASS`; merge-tree OID `c06bf5c4e59b38ef7597ad258d54a5dcd899f987` | 0 |
| ~/go/bin untouched | `ls -la --time-style=full-iso ~/go/bin` vs pre-gate snapshot | identical | 0 |
| GATE-T3-SUMMARY | Task 3 third `<automated>`, verbatim (run after writing, re-run after the Self-Check edit) | `GATE-T3-SUMMARY-PASS` | 0 |

Merged vuln step (from the merge-tree result):

```yaml
      - name: Set up Go
        uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5  # v7.1.0
        with:
          go-version: "1.27.4"
          cache: true
```

## Files Created/Modified

- `.github/workflows/ci.yml`: vuln job go-version "1.27.3" -> "1.27.4" (L418 after the insertion) and a 12-line comment block inserted after L402.

## Decisions Made

- **1.27.4, by the standing rule.** The step comment says "Bump this when a newer patch fixes an advisory the gate flags" and the pin "tracks the newest patched stable". go.dev lists go1.27.4 as the newest stable, and the advisory is fixed there.
- **`ci:` commit type (Gold Rule 6).** `release-please-config.json` line 23 is `{ "type": "ci", "section": "CI", "hidden": true }`, a non-releasing type. The change is internal CI tooling and fixes no shipped defect.
- **Commit-body wording on httptest.** The body says "net/http/httptest is imported only by tests" rather than "httptest only in tests", because `cmd/ohcli/main.go` L112 mentions `[httptest.NewServer]` in a doc comment (see Issues Encountered).

## Deviations from Plan

**1. [Attribution] Co-Authored-By trailer is `Claude Opus 5.5`, not the plan's fixed `Claude Sonnet 5.5`**
- **Found during:** Task 3 (commit)
- **Issue:** The plan's commit contract, and the orchestrator's dispatch note, fix the last line as `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. The commit was made by Claude Opus 5.5. The harness attribution rule for commits this agent creates says to end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`, and only the user's own instructions (CLAUDE.md or memory) may override it, not an agent instruction. Every earlier trailer in this repository names the model that actually made the commit (Opus 4.8, Opus 5, Opus 5.5). The plan's literal would record a false authorship claim.
- **Fix:** The commit carries the accurate trailer.
- **Consequence:** The verbatim GATE-T3-COMMIT exits 1, and its trailer assertion is the only failing one. The same command with only that literal changed prints `GATE-T3-COMMIT-PASS`, so the subject, `Plan:` line, six body literals, single parent, single path, ancestry, per-path commit count and clean tree all hold.
- **Reversal, if the orchestrator or user wants the plan's literal:** the commit is local and unpushed. Replace the last line of `/tmp/claude-1000/-data-git-private-egeek-tech-go-openholidays/62949318-6248-49dc-9ca4-9cf9e04268b4/scratchpad/commit-msg/ci-commit-msg.txt`, run `git commit --amend -F` on it, and re-run GATE-T3-COMMIT and GATE-T3-MERGE. The SHA would change.
- **Committed in:** d5943ad
- **Orchestrator resolution (2026-12-02):** kept the accurate trailer and did not amend. The executor ran on opus (the `quality` profile at dispatch) and signed the commit with its own model name; the orchestrator re-ran the commit gate with only that trailer literal substituted and it prints `GATE-T3-COMMIT-PASS`. The reversal recipe above is therefore moot.

**2. [Process] Plan commit ledger kept in the session scratchpad, not in `.git/`**
- **Issue:** The executor protocol writes the plan-head ledger to `$(git rev-parse --git-dir)/gsd-plan-head-before-*`. The orchestrator's constraint says nothing may be written into the repository except the planned ci.yml edit and this SUMMARY.
- **Fix:** HEAD before the plan (`6d275983a35b05f1d0728a4d2c62d1fed1454af9`) was recorded at plan start in `/tmp/claude-1000/-data-git-private-egeek-tech-go-openholidays/62949318-6248-49dc-9ca4-9cf9e04268b4/scratchpad/plan-head-before.txt`. `commits: 1` is measured from it and cross-checked with the plan's `git rev-list --count ef1cda5..HEAD -- .github/workflows/ci.yml` = 1.

**3. [Accuracy] Follow-up (b) lists the measured bump history, not the plan's three dates**
- **Issue:** The plan says the bump was needed on 2026-09-24, 2026-10-25 and 2026-12-02. `git log -G'go-version: "1\.[0-9]+\.[0-9]+"' -- .github/workflows/ci.yml` also shows c6a722f (2026-07-20, -> 1.26.5 for GO-2026-5856), after the initial pin 1643908 (2026-06-03, go1.26.4).
- **Fix:** The follow-up states the full measured list.

---

**Total deviations:** 3 (1 attribution, 1 process, 1 accuracy). No code-scope change.
**Impact on plan:** ci.yml content, commit subject, body and scope are as specified. Only the trailer differs, and it is the single failing assertion of the verbatim commit gate.

## Issues Encountered

- **verified_facts 5 is imprecise on one point.** It says "`httptest` appears only in *_test.go". `cmd/ohcli/main.go` L112 mentions `[httptest.NewServer]` in a doc comment. The file imports only `context`, `errors`, `fmt`, `io`, `os` and the library, so no non-test code uses httptest or runs a server. The substance holds, and neither the comment paragraph nor the commit body relies on the imprecise wording.
- **Tracer feedback gate.** Auto mode is active (`workflow.auto_advance` = true), so GATE-T1 ran a second time end to end before Task 2. It passed with identical evidence.

## Noticed, not changed

- `.planning/WINDOWS.md` entry 1 is still `open`: the vuln job installs govulncheck via a floating `go install golang.org/x/vuln/cmd/govulncheck@latest` (T-quick-cad-SC, logged 2026-09-24 by quick-260924-cad). `@latest` resolved to v1.10.0 today. CI resolves whatever `@latest` is at job time.
- The vuln DB snapshot used by both scans reports `DB updated: 2026-11-24 15:56:00 +0000 UTC`.

## Threat Model Compliance

- T-quick-t2l-01 (Tampering, pin): the pin is an exact quoted patch. The `uses:` lines are byte-identical (GATE-T2 `cmp`), there is one removed line, and the parsed YAML equals the base except for that value.
- T-quick-t2l-02 (Spoofing, tooling): official toolchains self-identified exactly, and the scanner was built by go1.27.4 into an isolated GOBIN. `govulncheck -version` printed the toolchain under test before each scan counted. `~/go/bin` is unchanged.
- T-quick-t2l-03 (Repudiation, record): append-only, with L1-L402 byte-identical (GATE-T2). The commit body carries the evidence and the `Plan:` line.
- No new threat surface was introduced: no endpoint, auth path, permission or `run:` step changed.

## User Setup Required

None.

## Follow-ups for the user

- (a) After the fix PR merges, PR #74 needs `@dependabot rebase`, and so does any other open Dependabot PR that is red only on this gate. That is the user's call. The G5 merge-tree proof shows the rebase is conflict-free against 26c3652.
- (b) This exact-pin bump has now been needed on 2026-07-20, 2026-09-24, 2026-10-25 and 2026-12-02 (after the initial pin on 2026-06-03), so the pin could be automated. This is an option for the user, not acted on here.

## Self-Check: PASSED

- FOUND: `.github/workflows/ci.yml` (committed in d5943ad)
- FOUND: `.planning/quick/261202-t2l-fix-ci-bump-govulncheck-go-pin-1-27-3-to/261202-t2l-SUMMARY.md` (untracked, in no commit)
- FOUND: `d5943ad` is an ancestor of HEAD; HEAD = d5943ad; no remote-tracking ref exists for `ci/vuln-toolchain-go-1.27.4` (nothing pushed)
- Tree outside `.planning/` is clean; the only untracked file is this SUMMARY
- Note: the self-check covers this SUMMARY's claims. The verbatim GATE-T3-COMMIT failure is the documented trailer deviation (Deviations 1), not a missing artifact.

---
*Quick task: 261202-t2l*
*Completed: 2026-12-02*
