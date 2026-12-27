# std-make-lib

Shared GNU make infrastructure for the C++ and RPM projects.

The public make-level API is versioned by `STD_MAKE_LIB_VERSION`; the initial
release is `1.0.0` and is tagged `v1.0.0`.

## Project integration

Add this repository as a Git submodule and set project parameters before the
include:

```make
STD_PROFILE := cxx-apps
USE_EL1 := 1
WITH_GTEST := 1

PROGRAM_IDS := MAIN
PROGRAM_MAIN_NAME := example
PROGRAM_MAIN_SOURCES := main.cpp worker.cpp

include submodules/std-make-lib/Makefile.common
```

Project-specific targets and additional prerequisites may be defined after the
include. Variables that are intentionally extended after the include, such as
`LDLIBS`, are referenced lazily by the generated rules.

## Git facts without a repository

CI build workspaces are restored from a Jenkins source stash, which does not
hand over a usable `.git`. `std-jenkins-lib`'s `runCxxMatrix` therefore runs git
once on the checkout node and hands the facts over to every build node:

- `$(STD_GIT_INFO_DIR)/git.mk` is included automatically (silently skipped when
  absent) and provides `PACKAGE_VERSION`, `GIT_COMMIT*` and `GIT_IS_CLEAN`.
- `$(STD_GIT_INFO_DIR)/files.txt` is the tracked file list, used by
  `std_tracked_files`/`std_tracked_source_files` instead of shelling out to
  `git ls-files` (which projects need for `RPM_<id>_SOURCE_FILES`).
- `GIT_IS_CLEAN` decides what `RPM_<id>_REQUIRE_CLEAN := 1` and `deploy` do:
  `true` skips `$(ENSURE_GIT_CLEAN)`, `false` fails it with an explicit reason,
  unset (a local build inside a repository) keeps using `ensure-git-clean.sh`.

Do not set `STD_GIT_INFO_DIR` in a project makefile: it is owned by the CI
driver and passed on the make command line.

## Profiles and shared facilities

- `STD_PROFILE=cxx-apps`: parameter-driven release/debug executables and tests.
- `STD_PROFILE=subdirs`: top-level subdirectory orchestration, used by SPIhome.
- `STD_PROFILE=custom`: only common facilities; used by the specialized `el1`
  library build.
- `STD_PROFILE=package-only`: RPM/deploy helpers without C++ build rules.
- `USE_EL1=1`: local/system `el1` discovery, version detection, rebuild stamp,
  and Jenkins `EL1_RPM_DIR` bootstrap support.
- `WITH_GTEST=1`: shared GoogleTest CMake bootstrap. GoogleTest is bundled as
  this repository's `submodules/googletest` submodule and the default
  `GTEST_SOURCE_DIR` points at it, so projects need no googletest submodule of
  their own (clone with `--recursive`); override `GTEST_SOURCE_DIR` to use a
  different copy.
- LLVM source-based coverage, on by default when the profile has tests
  (`WITH_COVERAGE=0` opts out): test binaries are built with
  `-fprofile-instr-generate -fcoverage-mapping`, profiles land in `$(OUT_DIR)`
  via `LLVM_PROFILE_FILE` (`default-<pid>.profraw`, git-ignored build tree).
  `make coverage` runs the release tests and prints a line+branch report and
  an LCOV export; `make ci` also writes `gen/jenkins/coverage.lcov`
  (DA counts normalized to 0/1), which std-jenkins-lib's `runCxxMatrix`
  publishes to the Jenkins dashboard — no per-project wiring needed.
  `STD_COVERAGE_IGNORE` (regex, extend before the include) scopes the report;
  `STD_COVERAGE_MIN_PERCENT` (e.g. 80) turns the report into a CI gate.
- `WITH_ASAN=1` (default): debug builds are AddressSanitizer-instrumented via
  `DEBUG_ASAN_CXXFLAGS`/`DEBUG_ASAN_LDFLAGS` (`ASAN_CXXFLAGS`/`ASAN_LDFLAGS`
  overridable before the include). Because ASan binaries produce false
  positives under Valgrind, debug test runs use `DEBUG_TEST_RUNNER` (empty when
  ASan is on) instead of `TEST_RUNNER`.
- `WITH_VALGRIND=1` (default): test runs execute under Valgrind via
  `TEST_RUNNER` (`VALGRIND`/`VALGRIND_FLAGS` overridable, lazily expanded so
  they may also be set after the include); `check-valgrind` verifies the tool
  exists. Valgrind still covers uninitialized-memory reads that ASan misses.
- `RPM_PACKAGE_IDS`: parameter-driven `easy-rpm`, deploy and optional generic CI
  handling.

The common defaults intentionally follow the `el1` Makefile conventions:
`clang++`, release/debug output trees, `lld`, dependency files, optional
`x86-64-v2`, and `gen/jenkins` CI artifact locations.
