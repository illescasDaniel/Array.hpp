# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single, header-only C++ library: `evt::Array<T>` (see `Array/Array.hpp`), a `std::vector`-like container. There are no runtime services, databases, or network dependencies — "running" the project means compiling and running the local example/test binaries.

### Toolchain
- Requires a C++17 compiler (`g++` or `clang++`) and `make`. These are preinstalled in the Cursor Cloud base image; there is nothing to install (no package manager, no lockfiles).
- The `Makefile` uses `$(CXX)`, so pass `CXX=g++` (or `clang++`) explicitly: `make -C Array CXX=g++`. Without it, `CXX` may be empty depending on the shell.

### Build / run / test (all from `/workspace`)
- Build the example: `make -C Array CXX=g++` → produces `Array/ArrayExample`.
  - Note: `Array/main.cpp`'s `main()` has most demo code commented out, so `./Array/ArrayExample` compiles and exits 0 with no stdout output. That is expected, not a failure.
- Unit tests (custom in-repo harness, not wired into the Makefile): compile manually and run:
  `g++ -std=c++1z -O2 -I Array Array/ArrayTest.cpp -o Array/ArrayTest && ./Array/ArrayTest`
- Clean: `make -C Array clean` (only removes `ArrayExample*`; remove `Array/ArrayTest` manually).

### Gotchas
- Building with `-O2 -Wall -Wextra` emits `-Warray-bounds` warnings from `Array.hpp` (zero-size `new[]` paths). These are warnings only; the build still succeeds (exit 0).
- There is no separate lint step; the closest equivalent is compiler warnings via `-Wall -Wextra` (already in the Makefile).
- `Array.xcodeproj` is a macOS/Xcode build alternative and is not usable on Linux.
