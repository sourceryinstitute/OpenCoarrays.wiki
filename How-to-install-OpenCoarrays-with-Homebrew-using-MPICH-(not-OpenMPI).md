# Build OpenCoarrays with Homebrew GCC and MPICH

Homebrew's `opencoarrays` formula is built with an older, pinned GCC
(`brew info opencoarrays` shows which) and Open MPI, and depends on
both. OpenCoarrays does not work with Open MPI and GFortran 15 or later
([#793]). To use Homebrew's latest GCC, use MPICH instead, in one of
two ways.

## With the `zbeekman/tap` formula (recommended)

The `opencoarrays-mpich` formula in [zbeekman/tap] builds OpenCoarrays
with Homebrew's latest `gcc` and `mpich`. It uses MPICH even when Open
MPI is installed and linked. It conflicts with `opencoarrays`, because
both install `caf` and `cafrun`.

```
brew uninstall opencoarrays || true
brew install zbeekman/tap/opencoarrays-mpich
```

If you installed the development version with `--HEAD` before
OpenCoarrays 2.11.0, run `brew uninstall opencoarrays-mpich` first.

See the [zbeekman/tap] README for tapping and trusting the tap.

## From source

1. Install the tools. MPICH and Open MPI conflict in Homebrew: only one
   of them can be linked at a time.

   ```
   brew unlink open-mpi || true
   brew install gcc mpich cmake
   brew link mpich
   ```

   `mpiexec --version` must now report `HYDRA` (MPICH's launcher).

2. From an OpenCoarrays source tree (a release tarball or a git clone),
   build, test, and install. Replace `<N>` with the major version of
   Homebrew's GCC (`brew list --versions gcc`):

   ```
   cmake -S . -B build -DCMAKE_Fortran_COMPILER=gfortran-<N> -DCMAKE_C_COMPILER=gcc-<N> -DCMAKE_INSTALL_PREFIX="${HOME}/opt/opencoarrays"
   cmake --build build -j 8
   ctest --test-dir build --output-on-failure
   cmake --install build
   ```

3. Put `${HOME}/opt/opencoarrays/bin` on your `PATH` to use `caf` and
   `cafrun`.

[#793]: https://github.com/sourceryinstitute/OpenCoarrays/issues/793
[zbeekman/tap]: https://github.com/zbeekman/homebrew-tap
