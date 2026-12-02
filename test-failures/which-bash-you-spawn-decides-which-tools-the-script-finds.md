---
title: "Which bash you spawn on Windows decides which tools the script finds"
date: 2026-08-15
category: test-failures
module: azure-infra-tests
problem_type: test_failure
component: testing_framework
severity: medium
root_cause: config_error
resolution_type: test_fix
applies_when:
  - "A vitest or node test shells out with spawnSync(\"bash\", ...) and must run on Windows as well as CI"
  - "Tests interpose fake executables by prepending a directory to PATH and need those fakes to win"
  - "A whole shell-out suite fails fast with exit 127, or with a status the script itself never returns"
  - "A shell script under test declares require_command for a tool CI has and a laptop may not"
  - "Building a PATH string in JavaScript and about to type a literal \":\" separator"
symptoms:
  - "30 of 35 tests in tests/azure-infra.test.ts fail in ~120ms each with `expected 127 to be +0` when vitest is launched from PowerShell"
  - "The same suite fails only 1 of 35 from Git Bash, and is green on CI Linux, so the scripts themselves are never suspect"
  - "`bash infra/azure/deploy.sh --help` answers `set: pipefail: invalid option name` — the WSL stub, not msys bash"
  - "After pointing at Git's bin\\bash.exe the deploy-flow tests return 128: the real git outranks the fake git the test wrote"
  - "After switching to usr\\bin\\bash.exe the fakes win but `type: sed: not found` and a shebang reports `No such file or directory` for a file that exists"
root_causes_covered:
  - "Interpreter resolution and PATH ordering in the test harness"
  - "ripgrep absent from the machine while validate.sh declares it"
tags:
  - windows-dev
  - git-bash
  - msys
  - spawnsync
  - path-resolution
  - exit-127
  - test-harness-portability
  - ripgrep
related_components:
  - development_workflow
  - tooling
---

# Which bash you spawn on Windows decides which tools the script finds

## Context

`tests/azure-infra.test.ts` is not a unit suite. It is the delivery contract for `infra/azure/`,
and it enforces that contract by running the real shell scripts. Every one of its 35 tests goes
through `spawnSync` against an actual `.sh` file — `validate.sh --source`, `deploy.sh --check`,
`teardown.sh --confirm`, `assert-schema-current.sh`, `deploy-image.sh --apply` — and asserts on
exit status, stdout, and stderr:

```ts
function run(script: string, args: string[], environment: Record<string, string> = {}) {
  return spawnSync(bash, [`${infra}/${script}`, ...args], {
    cwd: root,
    encoding: "utf8",
    env: { ...process.env, ...environment },
  });
}
```

Shelling out is the point. These scripts are the only thing standing between a merge and a
production rollout, and a reimplementation of their logic in TypeScript would assert that the
reimplementation is correct, not that the deployment path is. So the suite pays the cost of a real
interpreter and, for the deploy-flow tests, of a fake Azure.

Launched from PowerShell, 30 of the 35 failed. Every failure was the same assertion,
`expected 127 to be +0`, and every one of them landed in roughly 120ms. That uniform timing is the
diagnostic. A test that genuinely runs `deploy.sh --check` and a test that runs
`assert-schema-current.sh` against a fabricated journal do different amounts of work and take
visibly different times; 120ms across the board is not thirty scripts failing thirty ways, it is
thirty processes never starting. Exit code 127 says so outright: command not found. Not "the script
returned 127" — the script never ran.

The same suite from Git Bash failed exactly one test. CI on Linux had always been green. So the
variable was the parent shell, which means the variable was PATH.

On Windows, `spawnSync("bash", ...)` does not consult any notion of "the POSIX shell"; it resolves
the literal name `bash` against the inherited PATH, and Windows ships one:

```
PS> (Get-Command bash -All).Source
C:\Windows\system32\bash.exe
C:\Users\<you>\AppData\Local\Microsoft\WindowsApps\bash.exe
```

`C:\Windows\system32\bash.exe` is the WSL launcher stub. It is not a shell — it is a shim that
hands the command line to a Linux distribution, and if no distribution is installed or the
arguments are Windows paths, it fails immediately. Even when it does reach a shell, that shell is
not bash-as-these-scripts-expect:

```
PS> bash infra/azure/deploy.sh --help
infra/azure/deploy.sh: line 2: set: pipefail: invalid option name
```

Every script in `infra/azure/` opens with `set -Eeuo pipefail`, so line 2 is as far as any of them
gets. Git for Windows was installed at `D:\Program Files\Git`, but only its `cmd\git.exe` directory
was on PATH — enough for `git`, nothing for `bash`. Git Bash worked because launching from it puts
msys directories on PATH before System32 ever gets a look, which is also why the failure was
invisible to anyone who only ever started the suite from that terminal.

This note covers two independent causes. The interpreter is the first and the interesting one; a
missing ripgrep is the second, and it accounted for the single test that failed even from Git Bash.

## Guidance

Resolve the interpreter explicitly on Windows rather than trusting name lookup, and resolve it to
Git for Windows' **msys** bash, not its wrapper:

```ts
// From PowerShell/cmd, bare "bash" resolves to the WSL stub in System32, which
// cannot run these scripts, and Git's bin\bash.exe wrapper re-prepends mingw64
// ahead of the fake-tool directories these tests interpose. Use the real msys
// bash from Git's usr\bin, and put that directory first on PATH so the scripts
// and the fake tools' #!/usr/bin/env shebangs find msys coreutils rather than
// the WSL stubs — usr\bin carries no git.exe, so fake and real git still win.
function resolveBash(): string {
  if (process.platform !== "win32") return "bash";
  const where = spawnSync("where.exe", ["git.exe"], { encoding: "utf8" });
  for (const line of (where.stdout ?? "").split(/\r?\n/)) {
    const gitPath = line.trim();
    if (!gitPath) continue;
    // git.exe lives at <installRoot>\cmd\git.exe (or <installRoot>\mingw64\bin\git.exe)
    for (const installRoot of [dirname(dirname(gitPath)), dirname(dirname(dirname(gitPath)))]) {
      const usrBin = join(installRoot, "usr", "bin");
      const candidate = join(usrBin, "bash.exe");
      if (existsSync(candidate)) {
        process.env.PATH = `${usrBin}${delimiter}${process.env.PATH}`;
        return candidate;
      }
    }
  }
  return "bash";
}

const bash = resolveBash();
```

`where.exe git.exe` is the anchor because `git` is the one Git for Windows executable that is
reliably on PATH; the install root is then two or three levels up depending on whether the hit is
`<root>\cmd\git.exe` or `<root>\mingw64\bin\git.exe`. Both candidates are probed. On any non-Windows
platform the function returns the literal `"bash"` before doing anything, so Linux CI and macOS
behave exactly as they did. All six `spawnSync` call sites in the file — `run`, `runSchemaGate`,
`runDeployImage`, and the three inline `bash -c "source lib.sh; …"` invocations — take `bash` rather
than the string.

The real lesson is the three-way distinction between things all named bash on a Windows machine.

**`C:\Windows\system32\bash.exe`** is the WSL launcher. It is not a shell and it cannot take a
Windows path argument. This is the one bare-name resolution finds first from PowerShell or cmd.

**`<gitRoot>\bin\bash.exe`** is a launcher too, just a friendlier one. It is a wrapper that
re-prepends `/mingw64/bin` and `/usr/bin` to whatever PATH it inherits before exec'ing the real
shell. For interactive use that is exactly right. For a test that establishes precedence by
prepending a directory to PATH, it is fatal: the wrapper's own prepend lands in front of yours, so
anything shipped in `mingw64\bin` — `git.exe` among them — outranks the fakes.

**`<gitRoot>\usr\bin\bash.exe`** is the msys bash binary itself. It executes with the PATH it was
handed, in the order it was handed, which is what a test harness needs. What it does not do is add
msys coreutils, so you must prepend `usr\bin` yourself — and that directory is the right choice
precisely because of what it lacks. `usr\bin` ships `sed`, `grep`, `awk`, `env`, `tar`, and the rest
of the toolchain the infra scripts and the fake tools' shebangs need, and it ships **no `git.exe`**.
Prepending it therefore fixes the coreutils problem without reintroducing the precedence problem.
The final probe, run against a temp dir holding the fake tools:

```
git is /tmp/voxops-fake-repro-3ynqyE/git   <-- fake wins
sed is /usr/bin/sed
grep is /usr/bin/grep
awk is /usr/bin/awk
env is /usr/bin/env
git-exit=0
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa  <-- fake git's canned HEAD
```

That last line is the whole test contract in miniature: `createFakeDeploymentTools` writes a `git`
that answers `rev-parse HEAD` with forty `a`s, and `deploymentEnvironment` sets `AZURE_IMAGE_TAG` to
the same string. If real git wins, the tag and the commit disagree and the deploy flow diverges.

Alongside the interpreter fix, eleven fake-tool PATH prepends were hardcoding the POSIX separator:

```ts
PATH: `${fakeBin}${delimiter}${process.env.PATH}`,
```

`delimiter` comes from `node:path` and is `;` on Windows, `:` elsewhere. msys bash tolerated the
mixed `fakeBin:C:\...;C:\...` string, so this was never the live failure — it is hardening against
the day something less forgiving reads that variable, and it removes a second platform assumption
from a file that just learned the cost of the first.

The second cause is unrelated to any of the above. The one test that failed even under Git Bash was
"passes source-only validation without an Azure account", which runs `validate.sh --source`. That
script's `source_checks` opens with `require_command bash`, `require_command jq`,
`require_command rg` (`infra/azure/validate.sh:26-28`), and then leans on `rg` for both the
committed-secret scan and its Bicep content assertions:

```bash
! rg -n '(sb_secret_[A-Za-z0-9_-]{12,}|…|sk-[A-Za-z0-9_-]{20,}|…)' "$AZURE_INFRA_DIR/parameters.example.json" "$REPO_ROOT/.env.azure.example" >/dev/null \
  || die "potential committed secret found in Azure examples"
rg -q "allowBlobPublicAccess: false" "$AZURE_INFRA_DIR/modules/platform.bicep"
```

ripgrep was simply not installed:

```
$ bash infra/azure/validate.sh --source
error: rg is required
```

The test was correct and the script was correct; the machine was missing a declared prerequisite
that CI installs for itself. `.github/workflows/deploy-production.yml:35` runs
`sudo apt-get install --yes ripgrep`, and `tests/azure-infra.test.ts:657` asserts that exact line is
present — so the suite verifies that the CI runner gets ripgrep while running on a machine that has
none. Fixed with `winget install BurntSushi.ripgrep.MSVC` — ripgrep 15.2.0. winget's Links shim
directory was already on PATH, since `jq` resolves there.

Verification: `npx vitest run tests/azure-infra.test.ts` from PowerShell went from 5/35 to 35/35;
from Git Bash, from 34/35 to 35/35, confirming the previously-working path did not regress. The full
run now takes 25–30 seconds, which is what real script execution costs — the 120ms-per-test board
was the symptom. `npm run typecheck` and `npm run lint` are clean. `tests/azure-infra.test.ts` is the
only file that changed; nothing under `infra/azure/` was touched, because nothing there was wrong.

### What didn't work

**`<gitRoot>\bin\bash.exe`.** The obvious resolution — find Git, take its `bin\bash.exe` — moved
PowerShell from 5 passing to 30 passing and stopped there. The five stragglers were exactly the
deploy-flow tests, the ones that interpose fake executables. Those tests write a fake `az`, `git`,
and `curl` into a temp directory and put it first on PATH so the scripts talk to deterministic stubs
instead of a real Azure subscription. They failed with exit 128 and wrong statuses rather than 127,
which was itself informative: the scripts were now running, and running *wrongly*. A `type -a git`
probe under that shell explained it:

```
git is /mingw64/bin/git          <-- real git wins
git is /tmp/voxops-fake-repro-7Hrs7T/git
git is /cmd/git
```

`bin\bash.exe` re-prepends `/mingw64/bin` and `/usr/bin` to the inherited PATH before handing
control to the shell, so the fake directory the test carefully placed first ended up second. Real
git then ran against the actual working tree and answered `status --porcelain` and `rev-parse HEAD`
with real values, and the image-tag and clean-commit logic diverged from what the tests expect. The
interposition was silently defeated by the interpreter, not by anything in the test or the script.

**`<gitRoot>\usr\bin\bash.exe` without prepending `usr\bin` to PATH.** Switching to the real msys
binary fixed precedence and broke everything downstream of it:

```
git is /tmp/voxops-fake-repro-j6TPgE/git    <-- correct precedence now
/usr/bin/bash: line 1: type: sed: not found
/usr/bin/bash: line 1: type: grep: not found
/usr/bin/bash: line 1: type: awk: not found
/bin/bash: C:/.../voxops-fake-repro-j6TPgE/git: No such file or directory
```

Two failures at once. The infra scripts and `lib.sh` need msys `sed`, `grep`, and `awk`, and
`usr\bin\bash.exe` adds nothing to PATH on its own. Worse, the fake tools are written with
`#!/usr/bin/env bash` shebangs, and `env` resolved to a non-msys `~/.local/bin/env (under the Windows home directory)`
that could not launch them. The resulting `No such file or directory` naming the fake `git` is the
classic shebang red herring: the file exists and is executable and `chmodSync(git, 0o755)` ran on
it — what could not be found was the *interpreter named in its first line*. Chasing the literal
message leads to checking whether the temp file was written, which it was.

## Why This Matters

PATH-based fake-tool interposition is one of the most common ways to test a program that shells out.
Write a stub, put its directory first, let the subject find it. The technique's entire correctness
rests on one assumption — that the child process sees the PATH order you set — and a launcher that
rewrites PATH on the way in violates it without any error, warning, or observable trace. The tests
did not report "your fakes were bypassed"; they reported exit 128 from a deploy script, which points
attention at the deploy script. If you ever interpose executables by PATH and the results look like
the real world leaked in, suspect the interpreter before the harness.

A test that shells out to POSIX scripts has an implicit dependency the harness never declares. The
suite declares vitest, TypeScript, and Node; it does not declare "a bash that understands
`pipefail`", "msys coreutils", or "ripgrep". Two of those three were satisfied by accident on every
machine that mattered, right up until someone ran the suite from a different terminal. The
dependency was always there — it just had no name anywhere in the repository.

Exit codes carried real information at every stage, and reading them saved a lot of guessing. **127**
is "command not found": the interpreter itself never resolved, nothing in the script ran, and the
uniform sub-second timing corroborated it. **128** with plausible stderr means the script ran and its
logic went somewhere unexpected — a different problem class entirely, and the transition from 127 to
128 after the first fix was the signal that the first fix was partially right. A **wrong assertion
status** on an otherwise-executing script (0 where 1 was expected) means the script ran correctly
against the wrong inputs. Three symptoms, three distinct causes; conflating them would have led to
re-fixing the interpreter when the actual remaining problem was PATH precedence.

The broader shape is that a cross-platform test suite which only ever gates on Linux CI accumulates
developer-machine breakage that no gate catches. This failure predated the branch it was found on,
was noticed once and deferred as "unrelated but real, and it predates this branch — worth its own
look sometime", and could have sat there indefinitely. CI stayed green the entire time and was
correct to; it was testing the delivery contract on the platform that delivers. The cost lands
entirely on the developer, in the form of a red board they learn to scroll past — which is the worst
possible outcome for a suite whose job is to be believed.

Is pinning a platform-specific interpreter inside a test file the right call, or is it a workaround
for an undeclared prerequisite? Honestly: it is both, and it is still the right call here. The purist
position is that the repository should document "install Git for Windows, put its `usr\bin` on your
PATH" and let bare `bash` resolve correctly, keeping platform knowledge out of test code. That
position is wrong for this specific case for two reasons. First, the requirement is not merely "have
bash" but "have *this* bash and not that other bash three directories over in the same install" — a
distinction no developer will get right from a README line, and one where the wrong choice produces
five confusingly-wrong tests rather than a clean failure. Second, the resolver is genuinely local
knowledge about *these* tests: the reason `usr\bin` is correct is that it carries coreutils and no
`git.exe`, and that fact only matters because these tests interpose a fake git. Documentation cannot
carry a constraint that is derived from the test's own design. Twenty lines of resolver that
short-circuit on `process.platform !== "win32"` cost nothing on the platform that ships and remove a
whole afternoon on the platform that develops. What would be wrong is pinning the interpreter and
*not* also documenting the prerequisites — the fix should reduce the surprise surface, not just move
it.

## Prevention

**Assert the resolved interpreter once, at the top of the file, instead of thirty times through
failing scripts.** Every one of the thirty failures was the same fact stated in the least useful
possible way. A single preflight check turns that into one line naming the cause:

```ts
const bash = resolveBash();

// A WSL or WindowsApps stub cannot run `set -Eeuo pipefail`; failing here names the
// problem once, instead of thirty tests each reporting `expected 127 to be +0`.
if (process.platform === "win32" && !bash.toLowerCase().includes(`${sep}usr${sep}bin${sep}`)) {
  throw new Error(
    `tests/azure-infra.test.ts needs Git for Windows' msys bash (<gitRoot>\\usr\\bin\\bash.exe); resolved "${bash}" instead. Install Git for Windows, or run this suite from Git Bash.`,
  );
}
```

The same reasoning applies to the toolchain the fakes need. A one-time
`spawnSync(bash, ["-c", "command -v sed grep awk env"])` that throws with a readable message costs a
few milliseconds and converts the `No such file or directory` shebang red herring into a statement
of what is actually missing. Neither guard is in the file today; both are cheap.

**Copy `require_command`.** `lib.sh` already has the model, and it is the part of this whole episode
that behaved perfectly:

```bash
require_command() { command -v "$1" >/dev/null 2>&1 || die "$1 is required"; }
```

`validate.sh --source` calls it for `bash`, `jq`, and `rg` before doing any work, and when ripgrep
was missing it said `error: rg is required` — the tool's name, the fact that it is required, and
nothing else to interpret. That test failure took under a minute to diagnose and one winget command
to fix, while the interpreter failure, which had no such guard anywhere in its path, took an
afternoon. Declare prerequisites at the entry point and name them individually.

**Close the gap between the two `validate.sh` modes.** `infra/azure/README.md` P0 offers
`npm run infra:azure:tools` as "verify in one step", which is `validate.sh --tools`. That mode's
`tool_checks` requires `az`, `docker`, `jq`, `node`, `npm`, `psql`, and `shellcheck` — but **not
`rg`**, even though its sibling `--source` mode hard-requires it a few lines above. A developer who
runs the advertised one-step verification is told their toolchain is complete and then hits
`error: rg is required` on the next command. Adding `require_command rg` to `tool_checks` makes the
one-step check honest and would have caught this before any test ran.

**Document the Windows developer prerequisites, and do it where they will be read.** `README.md:42-47`
lists Node 22.13.0+, npm, and PostgreSQL; `infra/azure/README.md` P0 opens with "Linux shell,
Node.js 22.13+, Docker, Azure CLI, jq, psql (PostgreSQL client 16+), ShellCheck". Neither mentions
ripgrep, and neither says anything about what a Windows developer needs to run `npm test` to
completion. The honest list is Git for Windows (for msys bash and coreutils), `jq`, and `rg`, the
latter two available from winget. Worth noting that `docs/README.md:31` already carries the explicit
commitment "Commands match package.json and work on Windows" — that claim was false for `npm test`
for the entire period this failure was deferred, and nothing tested it.

**Prefer `path.delimiter` and `path.join` over literals in any test that builds a PATH or a
filesystem path.** The eleven `${fakeBin}:${process.env.PATH}` sites were tolerated by msys bash and
so never failed, which is exactly why they survived — a latent platform assumption that produces no
symptom until the interpreter changes. Node hands you the correct value; there is no reason to type
the wrong one.

**Treat a suspiciously uniform per-test time as a signal.** Thirty tests that each take the same
120ms are not thirty tests doing different work. Vitest prints those durations by default; the
answer was on screen before any investigation started.

## When to Apply

- Adding a test that invokes an external interpreter — `bash`, `python`, `ruby` — by bare name from
  Node. Resolve it explicitly on Windows or accept that the suite is Linux-and-Git-Bash-only.
- Interposing fake executables via a PATH prepend. Verify with `type -a <tool>` inside the spawned
  shell that your directory really is first; a launcher between you and the shell may have moved it.
- Diagnosing a shell-out test that fails uniformly and instantly. Check the exit code first: 127 is
  the interpreter, not the script.
- Chasing a `No such file or directory` on a file you just wrote and `chmod`ed. Read the shebang;
  the missing file is usually the interpreter it names.
- Adding a new `require_command` to `infra/azure/`. The tool becomes a developer prerequisite the
  moment it lands, and both `tool_checks` and `infra/azure/README.md` P0 are where that gets
  recorded.

## Examples

Distinguishing the three bashes on a Windows machine, from PowerShell:

```
PS> (Get-Command bash -All).Source
C:\Windows\system32\bash.exe                                   # WSL stub — not a shell
C:\Users\<you>\AppData\Local\Microsoft\WindowsApps\bash.exe    # store stub — also not

PS> & "D:\Program Files\Git\bin\bash.exe" -c 'echo $PATH | tr : "\n" | head -3'
/mingw64/bin          # wrapper prepended these two ahead of whatever you set
/usr/bin
/tmp/your-fake-dir    # your interposed directory, now third

PS> & "D:\Program Files\Git\usr\bin\bash.exe" -c 'echo $PATH | tr : "\n" | head -1'
/tmp/your-fake-dir    # inherited order preserved
```

Confirming interposition actually took, from inside the spawned shell — the probe that settled all
three rounds of this:

```bash
type -a git sed grep awk env
```

The first line of `git` output is the whole answer. If it is `/mingw64/bin/git`, the wrapper won and
your fakes are decorative. If `sed`, `grep`, `awk`, or `env` report `not found`, you have the
opposite problem: correct precedence, no toolchain.

Confirming ripgrep is present the way `validate.sh` will ask:

```bash
command -v rg && rg --version
bash infra/azure/validate.sh --source && echo "source checks passed"
```

`validate.sh --source` prints its success note to stderr and nothing to stdout, which is exactly what
the first test in the suite asserts (`expect(result.stdout).toBe("")`).

## Related

- `tests/azure-infra.test.ts` — `resolveBash`, the six `spawnSync(bash, …)` call sites, and the
  eleven `PATH: ${fakeBin}${delimiter}${process.env.PATH}` prepends the fix touched. The only file
  changed; `infra/azure/*.sh` was correct throughout.
- `infra/azure/validate.sh:26-28` — `require_command bash`, `jq`, `rg`. The third is the second root
  cause: the script correctly declared ripgrep, the machine did not have it, and the test correctly
  went red. Its `tool_checks` sibling omits `rg`, which is the gap worth closing.
- `infra/azure/lib.sh` — `require_command`, `die`, and the deploy-gate helpers the suite exercises
  through `bash -c "source lib.sh; …"`.
- `infra/azure/README.md` — P0 prerequisites, the natural home for the missing ripgrep and Windows
  entries.
- `.github/workflows/deploy-production.yml:35` — installs ripgrep on the CI runner. The dependency is
  declared for the machine that never had the problem and nowhere for the machine that did.
- [green-test-gates-do-not-prove-a-feature-is-reachable](../workflow-issues/green-test-gates-do-not-prove-a-feature-is-reachable.md) —
  the same file, the opposite failure. That doc prescribes this suite's source assertions as a cheap
  guard that runs on every push, which is true in CI; on a PowerShell-launched machine 30 of its 35
  tests could not execute at all, so the guard it recommends was locally unverifiable for as long as
  this went unfixed. There the signal is green and wrong; here it is red and right, and both cost the
  same thing — trust in the board.
- [media-capture-needs-https-dev-origin](../developer-experience/media-capture-needs-https-dev-origin.md) —
  the other documented case where correct code fails only on one developer's environment and the fix
  is to the environment rather than the product. That one is silent (`navigator.mediaDevices` is
  simply undefined); this one is loud (`exit 127`), which is the easier failure to own and still took
  three attempts because each fix exposed the next layer.
- [manual-deploys-report-success-when-nothing-changed](../workflow-issues/manual-deploys-report-success-when-nothing-changed.md) —
  related only through `infra/azure/`, and listed to be dismissed: that is a deployment reporting a
  success it did not earn, with no local-toolchain component.
