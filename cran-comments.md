## Resubmission

This is a resubmission (0.1.1) that fixes the check results of 0.1.0 on
<https://cran.r-project.org/web/checks/check_results_ceres.html>:

* ERROR on r-devel-linux-x86_64-fedora-clang (checking tests). Two tests of
  ceres_nls() reported "c++ exception (unknown reason)" instead of the error
  raised by the user's R function. An R error raised while the C++ solver was
  on the stack was captured and re-raised after the solve had returned, by
  resuming R's unwind token across the solver's frames; that is unreliable and
  surfaced as an opaque C++ exception on clang. ceres_nls() now catches such an
  error with tryCatch() and re-raises it with its original message once the
  solve has returned, without crossing the solver's frames.

* WARNING on several flavours (checking whether package can be installed): a
  deprecated Eigen::BDCSVD constructor and a spurious -Warray-bounds in the
  bundled Ceres sources, both with Eigen 5 (RcppEigen >= 0.4.9). The bundled
  sources are now patched to use the non-deprecated BDCSVD form and an Eigen
  assignment, so they install without significant warnings under both Eigen
  3.4.0 and Eigen 5.

## Test environments

* local Ubuntu, R 4.6.1, GCC 15.2.0, RcppEigen 0.4.9.9.5 (Eigen 5.0.1)
* win-builder (devel and release)
* GitHub Actions (macos-latest, windows-latest, ubuntu-latest): R CMD check
  --as-cran

The bundled Ceres sources are patched so that they compile without significant
warnings with both Eigen 3.4.0 and Eigen 5; the package installs and its tests
pass against both.

## R CMD check results

0 errors | 0 warnings | 2 notes

* checking compilation flags used ... NOTE

  Compilation used the following non-portable flag(s):
    '-mno-omit-leaf-frame-pointer'

  This flag is not set by the package. It comes from the CXXFLAGS that
  Ubuntu's r-base package was built with (R RHOME/etc/Makeconf), and
  should not appear on CRAN's machines.

* checking HTML version of manual ... NOTE

  Skipping checking HTML validation: no command 'tidy' found.

  HTML Tidy is not installed on the test machine; this is not a problem
  with the package.

## Installation time and size

'ceres' bundles the 'Ceres Solver' 2.2.0 C++ library
(src/ceres-solver-2.2.0.tar.gz) and builds it from source with CMake at
install time, because it is not available as a system library on most
platforms. The bundled sources have already been trimmed to what the
package needs (tools/trim_ceres.sh removes the examples, tests, benchmarks,
documentation and unused generated code), and the library is built
without optional dependencies and without Schur specialisations, which
removes a large amount of template-generated code. About 115 C++ files are
compiled.

Even so, installation is slower than for most packages: on the test machine
it took 186s of CPU time (94s elapsed; the build uses at most 2 parallel make
jobs). Most of this is compiling Ceres itself, which is heavily templated and
uses Eigen. The whole of R CMD check --as-cran took 268s of CPU time.

The installed size is about 13.4Mb, of which 6.7Mb is the static library
lib/libceres.a. It is installed so that other packages can link to Ceres
through the LinkingTo/LdFlags() mechanism, which is the purpose of the
package.

Tests that compile the example files with Rcpp::sourceCpp() are skipped on
CRAN to keep the check time down. The tests of ceres_nls() and of the
precompiled example do not compile anything, and run there.

## Bundled code

The copyright holders and licenses of the bundled Ceres Solver sources (BSD
3-clause, with some files under Apache 2.0 or MIT), and the changes made to
them, are listed in inst/COPYRIGHTS. tools/trim_ceres.sh reproduces the bundled
tarball from the upstream release.

The package is licensed under GPL (>= 3) rather than GPL (>= 2) because the
compiled code includes the Apache-2.0 files, which are compatible with GPL v3
but not v2.
