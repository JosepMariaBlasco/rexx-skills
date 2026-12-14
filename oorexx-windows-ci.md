---
name: oorexx-windows-ci
description: >
  Build ooRexx natively on Windows and run its test suite with GitHub
  Actions, from a machine that has no Windows: at a revision of SVN, or
  with a change that is not committed yet (a patch to main/trunk, to
  test/trunk, or both), compared group by group with runs without it.
  One workflow file, included here, that needs nothing else. Read this
  whenever a change to ooRexx or to its test suite has to be proved on
  Windows before it is committed, or when only Windows can answer a
  question about ooRexx.
---

# ooRexx on Windows through GitHub Actions

A change to ooRexx (main/trunk in SVN) or to its test suite (test/trunk)
has to work on Windows, and most of us do not work on Windows. GitHub's
`windows-latest` runners have Visual Studio: ooRexx builds there in two
minutes, and the whole suite runs in four. This skill is one workflow
file that does it, on demand, for a revision of SVN alone or with a
change that is not committed yet, and tells what the change does to the
suite.

> **Tested** on 6 December 2026 with ooRexx 5.3.0 in development (SVN
> r13831, r13843 and r13845) on GitHub's `windows-latest` (image
> `windows-2025-vs2026` 20261129.326.1: Windows Server 10.0.26100, MSVC
> 19.52, CMake 4.5.0, Ninja), in a public repository, five runs.
> Several programs in `program`, one calling another: 7 December 2026,
> r13854, one run. 32-bit (`arch` `x86`): 10 December 2026, r13948,
> one run, the whole suite. The actions used: `actions/checkout@v7`, `actions/upload-artifact@v7`,
> `actions/download-artifact@v8`.

## What you need

- A repository on GitHub where you can add a workflow and start it. The
  workflow has to be on the repository's **default branch**: GitHub only
  starts a `workflow_dispatch` workflow that is there.
- A way to start it and read it: the `gh` command (the examples use it),
  the REST API, or the Actions page of the repository.
- Nothing on your machine but what makes the patches (`svn` or `git`).

## 1. Install the workflow

Copy [the workflow at the end of this skill](#the-workflow) to
`.github/workflows/windows-native.yml`, as it is, commit and push. The
file name is yours to choose; the examples use this one.

## 2. Make the patches

A patch is a file of your repository, committed and pushed before the
run (the workflow reads it from the branch it is started on).

- A patch to **main/trunk** is made at the top of main/trunk, one to
  **test/trunk** at the top of test/trunk: two files. Either may be
  missing.
- `svn diff` (applied with `-p0`) and `git diff` (`a/`, `b/`, applied
  with `-p1`) both work: the workflow tries both.
- The patch must apply to the revision you ask for. `svn diff` against a
  working copy at that revision, or check first:
  `svn export -q -r REV URL x && patch -p0 -d x --dry-run < your.patch`.
- Paths: letters, digits, `.`, `_`, `-` and `/` only, inside the
  repository.

## 3. Start a run

```bash
REPO=OWNER/REPOSITORY
gh api -X POST repos/$REPO/actions/workflows/windows-native.yml/dispatches \
  -f ref=main \
  -f 'inputs[rev]=13831' \
  -f 'inputs[main_patch]=patches/bug-2203/main.patch' \
  -f 'inputs[test_patch]=patches/bug-2203/test.patch' \
  -f 'inputs[first]=ole/OLEObject'
```

| Input | What it is | Default |
|---|---|---|
| `rev` | A revision of ooRexx's SVN repository, or `HEAD`. main/trunk and test/trunk are both taken at it (one repository, one numbering). | `HEAD` |
| `main_patch` | The patch to main/trunk, or nothing. | |
| `test_patch` | The patch to test/trunk, or nothing. | |
| `first` | Test groups to run first, by themselves: a regular expression on the groups' paths (`ole/OLEObject`, `bif/(CHARIN\|LINEIN)`). The answer you are after, in seconds. | |
| `suite` | Run the suite (`-F 'inputs[suite]=false'` for the groups of `first` alone). | `true` |
| `pattern` | Only the groups of the suite whose path matches. | `.` |
| `program` | Rexx programs of your repository to run with each build, separated by spaces: each in its own directory, with empty standard input, five minutes at most. A directory named is copied whole but not run, so that a program can call the ones next to it: `-f 'inputs[program]=probes probes/main.rex'`. | |
| `arch` | `x64` (64-bit) or `x86` (32-bit, MSVC's x86 compiler). Every run of one dispatch is built for the same one; for both, start two runs. | `x64` |

With no patch there is one run, `base`: ooRexx at that revision and its
suite. With a patch there are three or four, each on a runner of its
own, with its own build and its own copy of the suite, side by side:

| Run | ooRexx | The suite | When |
|---|---|---|---|
| `base` | as it is | as it is | always |
| `again` | as it is | as it is | with a patch: what differs from `base` is noise |
| `change` | with `main_patch` | with `test_patch` | with a patch |
| `tests-only` | as it is | with `test_patch` | with both patches: the new tests without the fix, which should fail |

A last job, `compare`, puts the runs side by side.

## 4. Read the result

```bash
gh api "repos/$REPO/actions/workflows/windows-native.yml/runs?per_page=3" \
  --jq '.workflow_runs[] | "\(.id) \(.status) \(.conclusion)"'
gh api repos/$REPO/actions/runs/RUN/jobs \
  --jq '.jobs[] | "\(.id) \(.name) \(.status) \(.conclusion)"'
gh api repos/$REPO/actions/jobs/JOB/logs > job.log          # one job's log
gh api repos/$REPO/actions/runs/RUN/artifacts --jq '.artifacts[] | "\(.id) \(.name)"'
gh api repos/$REPO/actions/artifacts/ID/zip > run.zip
```

A dispatch answers nothing: ask for the workflow's runs a few seconds
later, the newest is yours. The comparison is the summary of the run on
its page, and the end of the `compare` job's log.

- **A Windows job fails only if ooRexx does not build** (the end of the
  build's log is in the job's log). Tests that fail do not fail it: the
  suite does not pass whole on these runners (see *The baseline*).
- **`compare` fails** if a group is **worse** with the change than in
  **both** runs without it: more failures and errors, or no result
  (`timeout`, `noresult`). It also fails if a run is missing.
- A group that differs and is not worse is listed, and does not fail
  the job: a new test that passes is one test more.
- With both patches, a table shows the groups that differ between
  `tests-only` and `change`: what the change to ooRexx does to the
  changed tests. A new test that passes in both does not test the fix.
- Groups are compared by status, tests, failures and errors. The count
  of assertions varies from run to run and is not compared.

Each run's artifact, `run-NAME`, holds `suite/results.csv` (and
`first/results.csv`): `group,status,ran,assertions,failures,errors,seconds`,
with status `ok`, `fail`, `timeout` or `noresult` (no totals: a crash;
the exit status is at the end of the group's log); `suite/logs/`, one
log per group, with each failure's test, line, expected and actual
values; `cmake.log`, `make.log` and `program.log` (each program's
output after a line `=== path`, and `exit status N` if it ended badly:
124 is the time limit).

**A group that is worse is a question, not an answer.** Read its log
first. Each run is on a machine of its own, and a machine can have a bad
day: in one of the five runs, the four socket samples (`samples/scclient`,
`scserver`, `sfclient`, `sfserver`) failed in `change` alone with `Bind
failed: EACCES`, under a patch that touches none of them. If the cause is
not in your change, start the run again: what comes back is yours.

## The baseline

What ooRexx as it is gives on these runners, so that you know what is
not yours (r13845, 440 groups, 26,576 tests): **436 groups pass, 7
failures, no errors**, in four groups.

| Group | Test | Why |
|---|---|---|
| `base/bif/CHAROUT` | `TEST_STDOUT_START` | expects SYNTAX 93.958, not raised |
| `base/bif/LINEOUT` | `TEST_LINE_TRANSIENT` | the same |
| `base/rexxutil/platform/windows/SysGetXxxPathName` | `TEST_ARG_LIMIT` | short (8.3) names are off on the runners' drive D: |
| `base/rexxutil/platform/windows/SysWin_xxx_Printer` | four tests | the runners have no printer |

The same seven are the baseline of
[oorexx-bugs](https://github.com/JosepMariaBlasco/oorexx-bugs)'s Windows
runs, which run the suite in one process. Seen failing now and then, in
one run of several: `base/bif/BEEP`, `base/rexxutil/SysSearchPath`
`TEST_SEARCHPATH_RELATIVE` (an empty string for the long path under
`D:\w\suite`), `extensions/sockets` `Options`, `Select` and `Socket`,
`extensions/platform/windows/ole/RexxProcess`, and the socket samples
above.

**32-bit** (`x86`, r13948, 445 groups, 26,811 tests): the same seven
failures in the same four groups, and `SysSearchPath`'s
`TEST_SEARCHPATH_RELATIVE` of the list above; `rexx -v` says
`Addressing mode: 32`. The build took 2 min 10 s and the suite 4 min 25 s,
as on 64 bits.

## How long it takes

About **8 to 10 minutes** from the dispatch to the comparison, whatever
the number of runs, since they go side by side: the sources 25 seconds,
then on each Windows runner the build 1 min 45 s to 3 min and the suite
3 min 30 s to 4 min 30 s. With `suite` off and one group in `first`,
about 4 minutes.

## How it works, for when you change it

- **The sources come from a Linux job.** The Windows runners have no
  `svn`. The job exports main/trunk and test/trunk, applies the patches
  to copies, and hands everything over as one artifact. It runs in a
  `debian:bookworm` container, and retries `apt-get`: on 11 November
  2026 Ubuntu's archives could not be reached from the runners.
- **One revision for every run.** `HEAD` is turned into a number once,
  in that job, and every run builds the same export: a commit to SVN
  during the run reaches none of them. The comparison's title names the
  revision (and the architecture).
- **The build gets its revision.** An `svn export` is not a working
  copy, so the build would call itself r0, and the Rexx Parser that
  comes with ooRexx refuses to load on r0. The job asks SVN for the
  revision a checkout would show (`svn info --show-item
  last-changed-revision`) and passes it with `-DORX_BLD_LVL=`, which
  CMake takes since r13703; for older revisions it is also written into
  `CMakeLists.txt`. `rexx -v` in the job's log shows it.
- **MSVC** is found with `vswhere.exe`, and `vcvars64.bat` (`vcvars32.bat`
  for `x86`) is called in the same `cmd` step as CMake: its environment
  does not reach the next step. Nothing is installed. Generator **Ninja**, which comes with
  Visual Studio and builds in parallel (NMake took 4 min 45 s for the
  same build); `-DBUILD_DOCS=OFF`. No installer is built, so no NSIS.
- **A short path**, `D:\w`: tests build file names up to the path limit
  from the current directory. `build\bin` goes into `GITHUB_PATH`;
  `rxapi` starts by itself.
- **The suite runs from Git Bash**, with the runner the Linux job writes
  (`tools/run-suite.sh`, inside the workflow): one process per test
  group, so that a crash or a hang loses that group only; a queue per
  directory, as many queues at a time as the runner has processors.
  It runs under Linux and macOS too.
- **Windows' own commands first in `PATH`** for the tests. In Git Bash,
  `find` and `sort` are GNU's: `ADDRESS.testGroup` pipes through
  Windows' `find /v`, and failed 15 tests.
- **Standard input empty** for every group. Some tests depend on what
  standard input is (`CHARIN`'s `TEST_CHARIN_SYNTAX_1`), and a command
  that a test runs (`cmd.exe`) otherwise reads the runner's own input,
  the list of groups.
- **The two `SysFileTree` groups in the same queue.** One test of
  `rexxutil/platform/windows/SysFileTree.testGroup` and one of
  `rexxutil/SysFileTree.testGroup` work on a file of the current
  directory, which all groups share: side by side, either failed now and
  then. The Windows one takes over two minutes; a group has five.
- **The groups that share state through `rxapi`** (`API/classic/CLASSIC`,
  `API/oo/FUNCTION`, `rexxutil/Macrospace`) run last, one after another.
- **`compare` runs under `shell: bash`**: the script is piped into
  `tee`, and only with bash named does GitHub set `pipefail`, so that
  the script's status is the step's.
- **`upload-artifact` takes one directory.** Paths on two drives fail
  ("not a parent directory").

## Traps

- **Never run the suite twice in the same copy.** A test that fails may
  leave files in the suite's top directory, and other groups then fail
  in the next run: `SysGetXxxPathName`'s `TEST_ARG_LIMIT` fails on these
  runners before it deletes a file whose path is 259 characters long,
  and `SysSearchPath`'s `TEST_SEARCHPATH_RELATIVE`, which looks at every
  file of the current directory, fails on it. Here every run starts
  from a fresh copy, and the groups of `first` have a copy of their own.
- **Each group runs as its own file** (`rexx GROUP.testGroup`, with
  `framework` in `PATH`), not as `testOORexx.rex -R DIR -f NAME`: `-f`
  searches the subdirectories of `-R` too, so `base/rexxutil/SysFileTree`
  also ran `base/rexxutil/platform/windows/SysFileTree` (on Windows, a
  real one: 120 to 200 s for the pair; run apart, 1 s and 135 s, run
  49133076008 on r14032), and `samples/samples`
  ran `samples/windows/samples`. Only `SUITE_OPTIONS`, which are
  testOORexx's options, still go that way. (Found by another chain's CI,
  13/12/2026.)
- **Copies in directories with names of the same length**, for the same
  reason as the short path.
- **Two runs prove nothing.** A difference between one run without the
  change and one with it may be noise; that is what `again` is for.
- **A program that waits for input hangs** until its time is up: the
  programs of `program` get an empty standard input and five minutes
  each. An empty input does not help `SysGetKey()`, which reads the
  console, not standard input: it waits the five minutes (`exit status
  124`), and the output until then is kept.
- **A program can take the runner with it.** These programs run natively
  on a real Windows: a probe that calls functions blindly to see what
  they do calls `SysShutDownSystem()` too, and the job then neither ends
  nor answers a cancel, nor leaves a log, until its own limit (90
  minutes). The step's limit (twenty minutes) does not help there. A
  probe that calls things blindly says where it may run, and leaves such
  functions out.
- **For symbols** (a PDB to read a dump with), building everything
  makes `rexx.exe`'s `rexx.pdb` overwrite the DLL's: build the target
  `rexx` alone.

## Building something against that ooRexx

The workflow builds ooRexx to run it; it installs nothing. A project
that builds **against** ooRexx on Windows (a bridge, a native library, a
server module) needs more. What follows was not run by this workflow:
it is what six projects of the same family found in their own CI on 7
December 2026, with main/trunk r13851 to r13857, on `windows-latest`
and `windows-2022`, and what BSF4ooRexx (the Java bridge, which builds
a JNI library against ooRexx and runs its own groups) found on 14
December 2026, with r14068, on `windows-latest` and `macos-latest`. Each
takes the workflow's first half as it is (the `sources` job: the export
on Linux, the level from the last-changed revision, a tarball as an
artifact) and then installs.

- **`cmake --install` gives the installer's layout.** With
  `-DCMAKE_INSTALL_PREFIX=...` and `cmake --install`, ooRexx installs
  flat on Windows: `rexx.exe`, the DLLs, `rexx.img` and the `.cls` files
  at the top, the headers and `rexx.lib`/`rexxapi.lib` in `api/`. That
  is the tree of SourceForge's installer: a project written for it
  (`%OOREXX%\api`) needs no copying. A build script written for the
  layout of the portable builds wants `PREFIX/bin`, `PREFIX/include` and
  `PREFIX/lib`: copy `api/*.h` and `api/*.lib` there after the install.
- **One bash script for every system.** Instead of `vswhere` and
  `vcvars64.bat` in a `cmd` step (which works too), the action
  `ilammy/msvc-dev-cmd` puts MSVC's environment into the job, and CMake
  with Ninja then runs from Git Bash, as on Linux and macOS. Build and
  install: 1 min 40 s to 2 min 30 s on Windows; `-DBUILD_DOCS=OFF` if the
  project adds nothing to it. One project caches the installed tree by
  revision: 2 to 4 s from the cache.
- **GNU tar in Git Bash takes `D:` for a host**: `tar -C "$RUNNER_TEMP"`
  fails. Convert the path first, `cygpath -u`. (Two projects lost a run
  to it.)
- **With Git Bash's path conversion off, give native programs Windows
  paths.** A project that calls `cl`, `javac @list` and the like from
  Git Bash turns the conversion off (`MSYS2_ARG_CONV_EXCL='*'`), so that
  `/O2` or `@list` is not rewritten as a path. Then every native program
  gets `/d/a/...` as it is, and fails on it: Git for Windows' own `curl`
  is one (`curl: (23) client returned ERROR on write`). Give such
  programs `cygpath -m` paths (`D:/a/...`).
- **Git Bash has a `link` of its own** (coreutils' `link`, which makes a
  hard link), found before MSVC's `link.exe` in `PATH`. Let `cl` call
  the linker (`cl ... -LD ... -link ...`) instead of calling `link`.
- **Build on the image of the jobs that use the tree**, if it travels
  as an artifact: the MSVC runtime the build needs is then the one the
  test runner has. A `runner` input does it.
- **`rxapi` and the artifact.** `rexx.exe -v` in the installed tree
  starts `rxapi` from it. One project kills it (`taskkill //F //IM
  rxapi.exe`) before `upload-artifact`, so that no file of the tree is
  held open; whether the upload fails without it was not measured.
- **ooRexx's own Windows installer, from trunk**, for a project that
  tests its installer beside ooRexx's: two projects tried. The target
  `nsis_installer` fails at once (its `cpack.nsi` lists `rexxutil.dll`,
  no longer built); `nsis_template_installer` is the one to use. It
  needs `-DDOC_SOURCE_DIR` with every PDF that `CMakeLists.txt` names
  (placeholder files do), and an NSIS that the runners do not have: one
  with long strings and the plugins `LockedList` and `ooRexxProcess`.
  One project got it built in CI, 2 min 15 s with the build, with the
  NSIS of ooRexx's build-utilities (`wintools1.2.0/Nsis_longStrings.zip`)
  and `ooRexxProcess.dll` from `ooRexx-build-utils-1.2.0-windows.zip`,
  passed as `-DNSIS_EXECUTABLE`. The other found it not worth it, and
  copies the trunk build over SourceForge's newest installer.
- **An extension that ooRexx also ships: the trap of LoadLibrary.**
  Windows looks for a DLL in the directory of `rexx.exe` before `PATH`.
  Since r13722 ooRexx builds and installs its own `oosockets.dll` and
  `oosockets.cls` next to `rexx.exe`, so a test of a working copy of
  ooSockets loaded ooRexx's DLL, not the one just built (found on r13807,
  4 December 2026). ooSockets removes those two files from the tree
  before testing its own. The same holds for any extension that ooRexx
  ships as well.
- **A DLL copied under a second name is a second module** on Windows,
  with state of its own: loaded by both names, a program gets two copies
  of the library. On Linux and macOS a symbolic link gives the same
  library back. A test that loads a library by an old name as well as
  the new one cannot pass on Windows that way.
- **macOS, if the same script runs there**: `/bin/bash` is 3.2, where
  `"${a[@]}"` of an empty array fails under `set -u`; `/usr/bin/env` is
  protected by the system and drops `DYLD_LIBRARY_PATH` from what it
  starts (call the program directly, or set the variable in a wrapper
  that is not a protected binary); there is no GNU `timeout` (`brew
  install coreutils` gives `gtimeout`). Once, `macos-latest` found no
  runner in 17 minutes and the job was cancelled.
- **The extension tested two ways**, as ooSockets does in its CI
  ([`JosepMariaBlasco/oosockets`](https://github.com/JosepMariaBlasco/oosockets),
  `.github/workflows/ci.yml` and `intree.yml`, `scripts/get-oorexx.sh`):
  its working copy against the ooRexx just built, and its copy inside
  ooRexx's own tree, built and tested by ooRexx's build. Both on 64 and
  32 bits (MSVC x86), every run; a first job names the two revisions,
  and every other job builds those.

## The workflow

```yaml
# ooRexx built natively on Windows, and its test suite, with or without a
# change that is not in SVN yet.
#
# Builds ooRexx on windows-latest from SVN (main/trunk at a revision, MSVC)
# and runs the official suite (test/trunk at the same revision), one process
# per test group.  With a patch to main/trunk, to test/trunk or both (files
# of this repository, made with `svn diff` or `git diff`, or a directory of
# them, applied in the order of their names), it also builds and runs with
# the change, and compares, group by group:
#
#   base        ooRexx as it is, the suite as it is
#   again       the same once more: what differs from base is noise
#   change      ooRexx with main_patch, the suite with test_patch
#   tests-only  (both patches given) ooRexx as it is, the suite with
#               test_patch: the new tests without the fix
#
# Each run has a runner, a build and a copy of the suite of its own.  The
# job "compare" fails if a group is worse with the change than in both runs
# without it.  This file needs nothing else from the repository but the
# patches.
#
#   gh api -X POST repos/OWNER/REPO/actions/workflows/windows-native.yml/dispatches \
#     -f ref=main -f 'inputs[rev]=13831' -f 'inputs[main_patch]=patches/x/main.patch' \
#     -f 'inputs[test_patch]=patches/x/test.patch' -f 'inputs[first]=ole/OLEObject'
name: windows-native

on:
  workflow_dispatch:
    inputs:
      rev:
        description: Revision of ooRexx's SVN repository (main/trunk and test/trunk), or HEAD
        type: string
        default: 'HEAD'
      main_patch:
        description: A patch to main/trunk (a file of this repository, or a directory whose *.patch files apply in order), or nothing
        type: string
        default: ''
      test_patch:
        description: A patch to test/trunk (a file of this repository, or a directory whose *.patch files apply in order), or nothing
        type: string
        default: ''
      first:
        description: Test groups to run first, by themselves (a regular expression on their paths), or nothing
        type: string
        default: ''
      suite:
        description: Run the suite
        type: boolean
        default: true
      pattern:
        description: Only the suite's groups matching this regular expression
        type: string
        default: '.'
      program:
        description: Rexx programs of this repository to run with each build, separated by spaces (a directory is copied whole, not run), or nothing
        type: string
        default: ''
      arch:
        description: x64 (64-bit) or x86 (32-bit)
        type: choice
        options: [x64, x86]
        default: x64

permissions:
  contents: read

jobs:
  # The Windows runners have no svn: the sources come from Linux.
  sources:
    runs-on: ubuntu-latest
    # Debian's packages: ubuntu.com's archives cannot always be reached
    # from the runners.
    container: debian:bookworm
    timeout-minutes: 30
    outputs:
      runs: ${{ steps.plan.outputs.runs }}
      rev: ${{ steps.plan.outputs.rev }}
    env:
      REV: ${{ inputs.rev }}
      MAIN_PATCH: ${{ inputs.main_patch }}
      TEST_PATCH: ${{ inputs.test_patch }}
      PROGRAM: ${{ inputs.program }}
      SVN: https://svn.code.sf.net/p/oorexx/code-0
    steps:
      - uses: actions/checkout@v7
      - name: Tools
        run: |
          for try in 1 2 3; do
            timeout 300 apt-get update -qq > /dev/null &&
              timeout 300 apt-get install -y -qq subversion patch ca-certificates > /dev/null && break
            sleep 20
          done
          svn --version --quiet
      - name: Export main/trunk and test/trunk, apply the patches to copies
        id: plan
        shell: bash
        run: |
          set -euo pipefail
          [[ $REV =~ ^([0-9]+|HEAD)$ ]] || { echo "bad revision: $REV"; exit 1; }
          here() { [[ $1 =~ ^[A-Za-z0-9._/-]+$ && $1 != *..* && $1 != /* && $1 != . && $1 != ./ ]]; }
          for f in "$MAIN_PATCH" "$TEST_PATCH"; do
            [ -z "$f" ] && continue
            here "$f" && [ -e "$f" ] || { echo "no such file or directory here: $f"; exit 1; }
            [ -f "$f" ] || ls "$f"/*.patch > /dev/null 2>&1 || { echo "no *.patch in $f"; exit 1; }
          done
          for f in $PROGRAM; do
            here "$f" && [ -e "$f" ] || { echo "no such file or directory here: $f"; exit 1; }
          done
          [ "$REV" = HEAD ] && REV=$(svn info "$SVN" --show-item revision)
          # An export is not a working copy, so the build would call itself
          # revision 0 (and the Rexx Parser that comes with ooRexx refuses to
          # load on r0): the build gets the revision a checkout would show.
          LVL=$(svn info -r "$REV" "$SVN/main/trunk" --show-item last-changed-revision)
          echo "revision $REV, build level $LVL"
          S=$PWD/_src; mkdir -p "$S/tools"
          echo "$LVL" > "$S/tools/level.txt"
          svn export -q -r "$REV" "$SVN/main/trunk" "$S/main-clean"
          svn export -q -r "$REV" "$SVN/test/trunk" "$S/suite-plain"
          # CMake takes -DORX_BLD_LVL since r13703; before, it is written in
          sed -i "s/^set (ORX_BLD_LVL 0)/set (ORX_BLD_LVL $LVL)/" "$S/main-clean/CMakeLists.txt"
          apply() {   # apply DIR PATCH: an svn diff (-p0) or a git diff (-p1), or a directory of them
            local p q
            if [ -d "$2" ]; then
              for q in "$2"/*.patch; do echo "applying $q"; apply "$1" "$q"; done
              return
            fi
            for p in 0 1; do
              if patch -p$p -d "$1" --dry-run -f -s < "$2" > /dev/null 2>&1; then
                patch -p$p -d "$1" -f < "$2"; return
              fi
            done
            echo "$2 does not apply to revision $REV:"; patch -p0 -d "$1" --dry-run -f < "$2" || true; exit 1
          }
          build=clean; suite=plain
          if [ -n "$MAIN_PATCH" ]; then
            cp -a "$S/main-clean" "$S/main-patched"; apply "$S/main-patched" "$MAIN_PATCH"; build=patched
          fi
          if [ -n "$TEST_PATCH" ]; then
            cp -a "$S/suite-plain" "$S/suite-patched"; apply "$S/suite-patched" "$TEST_PATCH"; suite=patched
          fi
          # the programs keep their paths, so that one can call another
          if [ -n "$PROGRAM" ]; then mkdir "$S/program" && cp -a --parents $PROGRAM "$S/program/"; fi
          run() { printf '{"name":"%s","build":"%s","suite":"%s"}' "$@"; }
          runs="[$(run base clean plain)"
          if [ $build$suite != cleanplain ]; then
            runs="$runs,$(run again clean plain),$(run change $build $suite)"
            [ $build$suite = patchedpatched ] && runs="$runs,$(run tests-only clean patched)"
          fi
          echo "runs=$runs]" >> "$GITHUB_OUTPUT"; echo "rev=$REV" >> "$GITHUB_OUTPUT"
          echo "$runs]"

          # The suite's runner: one process per test group, so that a crash
          # or a hang loses that group only, and a line of CSV for each.
          cat > "$S/tools/run-suite.sh" <<'EOF'
          #!/usr/bin/env bash
          # run-suite.sh REXX SUITE OUT [JOBS=2] [TIMEOUT=300] [PATTERN=.]
          #   REXX     the interpreter, with its path
          #   SUITE    a copy of test/trunk that no other run has used: a test
          #            that fails may leave files behind that make others fail
          #   OUT      results.csv (group,status,ran,assertions,failures,errors,
          #            seconds; status: ok | fail | timeout | noresult) and logs/
          #   PATTERN  only the groups whose path matches (grep -E)
          # A queue per directory, JOBS queues at a time: tests write files
          # next to themselves.  The Windows SysFileTree group joins the queue
          # of rexxutil/: one test of each SysFileTree group works on a file
          # of the current directory.  The groups of $SERIAL
          # share state through rxapi: they run last, one after another.
          set -u
          REXX=${1:?}; SUITE=${2:?}; OUT=${3:?}; JOBS=${4:-2}; TMO=${5:-300}; PAT=${6:-.}
          [[ $REXX == */* && $REXX != /* ]] && REXX=$(cd "$(dirname "$REXX")" && pwd)/$(basename "$REXX")
          SERIAL=${SERIAL:-'API/classic/CLASSIC|API/oo/FUNCTION|rexxutil/Macrospace'}
          mkdir -p "$OUT/logs"; OUT=$(cd "$OUT" && pwd)
          cd "$SUITE" || exit 1
          TOOLS=$(dirname "$(command -v timeout)")
          # The tests' commands must be the system's: in Git Bash on Windows,
          # find and sort would be GNU's (ADDRESS.testGroup pipes through
          # Windows' find /v).
          TESTPATH=$PWD:$PWD/framework:$(dirname "$REXX"):$PATH
          [ -n "${SYSTEMROOT:-}" ] && TESTPATH=$(cygpath -u "$SYSTEMROOT")/System32:$TESTPATH
          export REXX OUT TMO TOOLS TESTPATH
          find ooRexx -name '*.testGroup' | grep -E "$PAT" | sort > "$OUT/all.txt"
          grep -vE "$SERIAL" "$OUT/all.txt" > "$OUT/groups.txt"
          grep -E "$SERIAL" "$OUT/all.txt" > "$OUT/serial.txt"
          one() {
            g=$1; log="$OUT/logs/${g//\//_}.log"; t0=$(date +%s)
            # stdin empty: some tests depend on what it is, and a command that
            # a test runs must not read the list of groups (cmd.exe does)
            # the group file itself, with the framework in PATH: testOORexx.rex's
            # -R DIR -f NAME also runs a group of the same name below DIR
            # (SysFileTree, samples); only $SUITE_OPTIONS (testOORexx's) need it
            if [ -n "${SUITE_OPTIONS:-}" ]; then set -- testOORexx.rex -R "$(dirname "$g")" -f "$(basename "$g" .testGroup)" -U $SUITE_OPTIONS
            else set -- "$g"; fi
            "$TOOLS/timeout" -k 10 "$TMO" "$TOOLS/env" PATH="$TESTPATH" "$REXX" "$@" > "$log" 2>&1 < /dev/null
            rc=$?; t1=$(date +%s)
            ran=$(grep -m1 '^Tests ran:' "$log" | awk '{print $3}')
            asr=$(grep -m1 '^Assertions:' "$log" | awk '{print $2}')
            fl=$(grep -m1 '^Failures:' "$log" | awk '{print $2}')
            er=$(grep -m1 '^Errors:' "$log" | awk '{print $2}')
            if [ $rc = 124 ] || [ $rc = 137 ]; then st=timeout
            elif [ -z "$ran" ]; then st=noresult; echo "exit status $rc" >> "$log"
            elif [ "${fl:-0}" = 0 ] && [ "${er:-0}" = 0 ]; then st=ok
            else st=fail; fi
            echo "$g,$st,${ran:-},${asr:-},${fl:-},${er:-},$((t1-t0))"
          }
          queue() { grep "^$1 " "$OUT/queues.txt" | cut -d' ' -f2 | while read -r g; do one "$g"; done; }
          export -f one queue
          echo "group,status,ran,assertions,failures,errors,seconds" > "$OUT/results.csv"
          while read -r g; do
            q=${g%/*}; [[ $g == */rexxutil/platform/windows/SysFileTree.testGroup ]] && q=${q%/platform/windows}
            echo "$q $g"
          done < "$OUT/groups.txt" > "$OUT/queues.txt"
          cut -d' ' -f1 "$OUT/queues.txt" | sort -u | xargs -P "$JOBS" -I{} bash -c 'queue "$@"' _ {} >> "$OUT/results.csv"
          while read -r g; do one "$g"; done < "$OUT/serial.txt" >> "$OUT/results.csv"
          awk -F, 'NR>1{n++; s[$2]++; ran+=$3; f+=$5; e+=$6} END{printf "groups %d:", n; for(k in s) printf " %s=%d", k, s[k]; printf " | tests %d failures %d errors %d\n", ran, f, e}' "$OUT/results.csv"
          EOF
          tar -C "$S" -czf sources.tar.gz .
          ls -la sources.tar.gz
      - uses: actions/upload-artifact@v7
        with:
          name: sources
          path: sources.tar.gz
          retention-days: 1

  windows:
    needs: sources
    runs-on: windows-latest
    timeout-minutes: 90
    strategy:
      fail-fast: false
      matrix:
        run: ${{ fromJSON(needs.sources.outputs.runs) }}
    name: ${{ matrix.run.name }}
    env:
      ARCH: ${{ inputs.arch }}
      BUILD: ${{ matrix.run.build }}
      SUITE: ${{ matrix.run.suite }}
      FIRST: ${{ inputs.first }}
      PATTERN: ${{ inputs.pattern }}
      PROGRAM: ${{ inputs.program }}
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: sources
      - name: Unpack
        shell: bash
        run: |
          # a short path: tests build names up to the path limit from it
          d=${RUNNER_TEMP:0:1}
          echo "W=$d:\\w" >> "$GITHUB_ENV"; W=/${d,,}/w; echo "WB=$W" >> "$GITHUB_ENV"
          mkdir -p "$W/in" "$W/out" && tar -C "$W/in" -xzf sources.tar.gz
          mv "$W/in/main-$BUILD" "$W/oorexx"; mv "$W/in/suite-$SUITE" "$W/suite"; mv "$W/in/tools" "$W/tools"
          [ -d "$W/in/program" ] && mv "$W/in/program" "$W/program"
          # the groups run first get a copy of their own (same length of name)
          [ -n "$FIRST" ] && cp -a "$W/suite" "$W/first"
          rm -rf "$W/in"; ls "$W"
      - name: Build ooRexx (MSVC)
        shell: cmd
        run: |
          for /f "usebackq tokens=*" %%i in (`"%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe" -latest -products * -property installationPath`) do set VSDIR=%%i
          set VCVARS=vcvars64.bat
          if "%ARCH%"=="x86" set VCVARS=vcvars32.bat
          call "%VSDIR%\VC\Auxiliary\Build\%VCVARS%" || exit /b 1
          set /p LVL=<%W%\tools\level.txt
          set GEN=Ninja
          where ninja >nul 2>&1 || set GEN=NMake Makefiles
          mkdir %W%\build && cd /d %W%\build || exit /b 1
          cmake -G "%GEN%" -DCMAKE_BUILD_TYPE=Release -DBUILD_DOCS=OFF -DORX_BLD_LVL=%LVL% ..\oorexx > cmake.log 2>&1
          if errorlevel 1 ( type cmake.log & exit /b 1 )
          cmake --build . > make.log 2>&1
          if errorlevel 1 ( powershell -Command "Get-Content make.log -Tail 80" & exit /b 1 )
          echo %GEN%
          bin\rexx.exe -v
      - name: The interpreter
        shell: bash
        run: |
          echo "$W\\build\\bin" >> "$GITHUB_PATH"
          cp "$WB/build/cmake.log" "$WB/build/make.log" "$WB/out/"
          "$WB/build/bin/rexx.exe" -e 'parse source s; say s; say .RexxInfo~platform .RexxInfo~architecture SysVersion()'
      - name: The programs
        if: inputs.program != ''
        shell: bash
        # Each program has five minutes; the step, twenty.  Neither helps if
        # a program takes the machine with it (SysShutDownSystem()): then
        # the job waits for its own limit.
        timeout-minutes: 20
        run: |
          for p in $PROGRAM; do
            [ -f "$WB/program/$p" ] || continue
            echo "=== $p" >> "$WB/out/program.log"
            ( cd "$WB/program/$(dirname "$p")" &&
              timeout -k 10 300 rexx.exe "$(basename "$p")" < /dev/null >> "$WB/out/program.log" 2>&1 ) ||
              echo "exit status $?" >> "$WB/out/program.log"
          done
          cat "$WB/out/program.log"
      - name: The groups to run first
        if: inputs.first != ''
        shell: bash
        run: |
          bash "$WB/tools/run-suite.sh" "$WB/build/bin/rexx.exe" "$WB/first" "$WB/out/first" "$(nproc)" 300 "$FIRST"
          cat "$WB/out/first/results.csv"
      - name: The suite
        if: inputs.suite
        shell: bash
        run: |
          bash "$WB/tools/run-suite.sh" "$WB/build/bin/rexx.exe" "$WB/suite" "$WB/out/suite" "$(nproc)" 300 "$PATTERN"
          grep -v ',ok,' "$WB/out/suite/results.csv" || true
      - name: Keep the results
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: run-${{ matrix.run.name }}
          path: ${{ env.W }}\out
          if-no-files-found: ignore

  compare:
    needs: [sources, windows]
    if: always() && needs.sources.result == 'success'
    runs-on: ubuntu-latest
    timeout-minutes: 10
    env:
      REV: ${{ needs.sources.outputs.rev }}
      ARCH: ${{ inputs.arch }}
      MAIN_PATCH: ${{ inputs.main_patch }}
      TEST_PATCH: ${{ inputs.test_patch }}
    steps:
      - uses: actions/download-artifact@v8
        with:
          pattern: run-*
          path: runs
      - name: Compare
        shell: bash    # with pipefail: the script's status is the step's
        run: |
          python3 - <<'EOF' | tee -a "$GITHUB_STEP_SUMMARY"
          import csv, os, sys
          names = ['base', 'again', 'change', 'tests-only']
          def load(run, part):
              try:
                  return {r['group']: r for r in csv.DictReader(open('runs/run-%s/%s/results.csv' % (run, part)))}
              except OSError:
                  return None
          key = lambda r: (r['status'], r['ran'], r['failures'], r['errors']) if r else None
          show = lambda r: '%s, %s tests, %s failures, %s errors' % key(r) if r else 'not run'
          bad = lambda r: int(r['failures'] or 0) + int(r['errors'] or 0) if r['status'] in ('ok', 'fail') else 10**9
          e = os.environ
          print('## ooRexx r%s on Windows (%s)%s%s\n' % (e['REV'], e.get('ARCH') or 'x64',
                ', main/trunk with `%s`' % e['MAIN_PATCH'] if e['MAIN_PATCH'] else '',
                ', test/trunk with `%s`' % e['TEST_PATCH'] if e['TEST_PATCH'] else ''))
          worse = []
          for part, title in (('first', 'The groups run first'), ('suite', 'The suite')):
              runs = {n: load(n, part) for n in names}
              runs = {n: d for n, d in runs.items() if d is not None}
              if not runs: continue
              print('### %s\n\n| run | groups | passing | tests | failures | errors |\n|---|---:|---:|---:|---:|---:|' % title)
              for n, d in runs.items():
                  print('| %s | %d | %d | %d | %d | %d |' % (n, len(d), sum(r['status'] == 'ok' for r in d.values()),
                        sum(int(r['ran'] or 0) for r in d.values()), sum(int(r['failures'] or 0) for r in d.values()),
                        sum(int(r['errors'] or 0) for r in d.values())))
              print()
              def table(text, groups):
                  print(text + '\n\n| group | ' + ' | '.join(runs) + ' |\n|---|' + '---|' * len(runs))
                  for g in groups:
                      print('| %s | %s |' % (g, ' | '.join(show(d.get(g)) for d in runs.values())))
                  print()
              groups = sorted(set().union(*runs.values()))
              a, a2, c = runs.get('base'), runs.get('again'), runs.get('change')
              if a is None or a2 is None or c is None:
                  if e['MAIN_PATCH'] or e['TEST_PATCH']:
                      print('**A run is missing: nothing to compare.**\n'); worse.append(part)
                  notok = [g for g in groups if any(d.get(g) and d[g]['status'] != 'ok' for d in runs.values())]
                  if notok: table('Not passing:', notok)
                  continue
              noise = [g for g in groups if key(a.get(g)) != key(a2.get(g))]
              diff = [g for g in groups if key(c.get(g)) not in (key(a.get(g)), key(a2.get(g)))]
              w = [g for g in diff if c.get(g) is None or
                   all(bad(c[g]) > (bad(r[g]) if r.get(g) else 0) for r in (a, a2))]
              if noise: table('Differ between the two runs without the change (noise):', noise)
              if w: table('**Worse with the change than in both runs without it:**', w)
              rest = [g for g in diff if g not in w]
              if rest: table('Differ with the change from both runs without it, and are not worse:', rest)
              if not diff: print('**With the change, every group is as in a run without it: the same status, tests, failures and errors.**\n')
              t = runs.get('tests-only')
              if t is not None:
                  only = [g for g in groups if key(t.get(g)) != key(c.get(g))]
                  if only: table('The changed suite without the change to ooRexx (tests-only) against with it (change):', only)
                  else: print('The changed suite gives the same with and without the change to ooRexx.\n')
              worse += w
          sys.exit(1 if worse else 0)
          EOF
```
