# AGENTS.md

## Project Overview
`cbitstruct` is a C11 CPython extension providing a fast, API-compatible alternative to the `bitstruct` Python library (Python >= 3.9, MPL-2.0).

## Repository Layout
- `cbitstruct/__init__.py`: Python package entry point re-exporting symbols from `_cbitstruct`.
- `cbitstruct/_cbitstruct.c`: Entire C extension implementation (format parsing, bit-level packing/unpacking, Python types `CompiledFormat` and `CompiledFormatDict`, and module functions).
- `cbitstruct/clinic/`: Argument Clinic generated code (referenced by `/*[clinic input]*/` blocks in `_cbitstruct.c`).
- `cbitstruct/tests/`:
  - `test_api.py`, `test_bitstruct.py`, `test_against_bitstruct.py`, `test_cornercase.py`: Unit test suite (`test_against_bitstruct.py` and `test_perf.py` require `bitstruct` installed).
  - `test_perf.py`: Microbenchmark comparing `cbitstruct` against `bitstruct` via `timeit`.
- `setup.py` / `pyproject.toml`: Build configuration (`setuptools`). On non-Windows platforms, `setup.py` compiles with `-std=c11 -Wall -Werror -O3` (or `-g -O0 -fprofile-arcs -ftest-coverage` when `COVERAGE=1` is set).

## Build, Test, and Benchmark
Requirements: C compiler (`gcc`), Python development headers (`Python.h` / `python3-dev`), `setuptools`, and `bitstruct` (for `test_against_bitstruct` and `test_perf`).

```bash
# Build C extension in-place
python setup.py build_ext --inplace

# Run unit tests (excluding benchmarks)
python -m unittest cbitstruct.tests.test_api cbitstruct.tests.test_bitstruct cbitstruct.tests.test_against_bitstruct cbitstruct.tests.test_cornercase

# Run full discovery (note: includes test_perf.py)
python -m unittest discover cbitstruct

# Run performance benchmarks against bitstruct
python -m unittest cbitstruct.tests.test_perf
```

## Architecture & Conventions in `cbitstruct/_cbitstruct.c`
- **Format compilation**: `c_compile_format()` parses a format string into `CompiledFormat` (`descs`, `ndescs`, `npadding`, `nbits`, `be`, `valid`) using `c_count_elements()` and `c_parse_one()`.
- **Supported field widths**:
  - `u`, `s`, `b`, `t`, `r`: 1–64 bits.
  - `f`: 16, 32, or 64 bits.
  - `p`, `P` (padding): arbitrary non-negative bit count (including `0` and `> 64`).
- **Stack vs. heap element buffer**: `pack`, `pack_into`, `unpack`, and `unpack_from` use a stack-allocated `ParsedElement elements_stack[SMALL_FORMAT_OPTIMIZATION]` when `ndescs <= SMALL_FORMAT_OPTIMIZATION`, falling back to `PyMem_RawMalloc` / `PyMem_RawFree` otherwise.
- **Bit-level engine**:
  - `c_pack()` / `c_unpack()` iterate over `Desc` entries, handling endianness (`fmt.be ^ PY_LITTLE_ENDIAN`), bit order (`desc->msb_first`), and `r`/`t` byte-padding adjustments.
  - `c_bitcpy()` and `c_bitset()` assume `nbits >= 1`; zero-bit padding (`p0`/`P0`) must be skipped before calling them.
  - `bits_in_buffer()` validates `(offset, nbits)` bounds against buffer length without integer overflow, and callers pass `buf + offset / 8` with bit offset `(int)(offset % 8)` into `c_pack`/`c_unpack`.
- **`byteswap_impl`**: Accepts either a digit string (`'0'`–`'9'`) or a sequence of non-negative integers, validates buffer bounds after `offset`, and swaps byte groups in-place on a copy returned as `bytes`.
- **Compiler strictness**: All warnings are errors (`-Wall -Werror` under `-std=c11`); rebuild in-place after any C change before running tests.
