# eval2 tests and measurements

## v4.5.5-eval2.27

Tests of the fixes to reading and saving games and to the log files, on Windows 11 with a Ryzen 9 9950X and on Linux (x86-64-v3 and v4, GCC 11).

| What was checked | Result |
|---|---|
| 136 regression tests (32 added in this version) | On Windows, 134 passed; the other 2 are for Linux only. On Linux, all passed but the 2 for Windows only or AVX-512 only |
| Reading 25 forms of game files of 5 types (line ends, Ctrl-Z in the middle and at the end) | The same as in the previous release, but for a Ctrl-Z in the middle |
| A book or an evaluation file as the log file | Not written; a warning is printed |
| Loading and saving books with extreme values and damaged books, against the previous release | The same. heath.25 also reads the books saved by this version |
| The book saved after each book command, against the previous release (1 and 4 threads) | The same |
| Search nodes (fforum-20-39, 1 thread) | The same as in eval2.26 |

---

## v4.5.5-eval2.26

Tests of what happens when a save fails, and of GGS. Windows 11 on a Ryzen 9 9950X, and Linux (x86-64-v3, GCC 14).

| Checked | Result |
|---|---|
| 104 regression tests (18 new ones, which make writes fail, memory run out and two programs save at the same time) | Passed. On Linux, 102 passed: the other two are for Windows and for AVX-512 only |
| Tests of learning, analyzing and resuming books, and of the API of the DLL | Passed |
| Node counts of fforum-20-39 with one thread | The same as in the previous version |

---

## v4.5.5-eval2.25

Tests and measurements of the fixes of the scores of stopped searches, and of the faster commands and smaller memory for large books. Windows 11, Ryzen 9 9950X (other programs were running on the PC).

**Same results**: "before" is the source without the faster code (with the same fixes), "after" is this version. Both are builds without PGO.

| What was compared | Conditions | Result |
|---|---|---|
| Books grown, maintained and merged (16 cases) | 1, 2, 4, 9 and 12 threads; also x64, x86-64-v3, x86 and x86-sse (4 threads) | The saved books are the same to the byte, except for their date |
| Output of 130 `book` commands and the 47 files that they write | 1 and 4 threads | Same |
| 481 `book` analysis commands | 4 threads | Same |
| Output of 418 `base` commands and the 275 files that they write | 1, 4 and 12 threads | Same |
| 107 lines of `count` and `perft` | 1, 4 and 12 threads | Same |
| Books of the previous version read by this one, and books of this version read by v4.5.5-nikque.37 | 57 books | They load, with the same contents |
| 800 damaged books | 1 and 4 threads | The same ones load (352) and are refused (448) |
| `book fix` and save of a book of 521.6 million positions (23.0 GB) | 9 threads | The same to the byte, except for the date |
| Node counts (fforum-20-39; 60 midgame positions at level 18) | 1 thread | 96,350,594 and 1,204,728,357; scores and lines are the same |

**Time and memory**: the release build of v4.5.5-nikque.37 and the PGO build of nikque.38, both x86-64-v4 (both of the nikque line, which has the same `book` and `base` code).

A book of 19.1 million positions (a file of 842 MB, `n-tasks = 4`):

| Operation | nikque.37 | nikque.38 |
|---|---|---|
| Loading | 2.7 s | 1.2 s |
| One negamax | 2.7 s | 0.8 s |
| `book fix` | 18.2 s | 3.3 s |
| `book reduce 4 8` | 6.1 s | 2.1 s |
| `book prune` (`book depth 24`) | 4.6 s | 2.0 s |
| `book subtree` (`f5d6`) | 8.0 s | 2.2 s |
| `book deviate3 4 8 export` (`leaf`) | 12.9 s | 5.4 s |
| `book export` | 9.2 s | 1.0 s |
| `book import` | 60.3 s | 16.8 s |
| `book check` (300,000 games) | 6.7 s | 0.6 s |
| `book extract all` | 35.8 s | 10.1 s |
| Memory after loading | 1,002 MiB | 770 MiB |
| Peak memory (`book import`) | 3,021 MiB | 1,745 MiB |

300,000 games (`n-tasks = 4`; includes about 0.1 seconds of startup):

| Operation | nikque.37 | nikque.38 |
|---|---|---|
| txt to ggf | 3.9 s | 0.5 s |
| ggf to txt | 2.4 s | 0.5 s |
| sgf to ggf | 5.4 s | 0.6 s |
| pgn to txt | 2.7 s | 0.8 s |
| txt to pgn | 3.6 s | 0.5 s |
| wtb to txt | 0.5 s | 0.2 s |
| `base compare` | 8.8 s | 1.0 s |

- The figures of the two tables above are medians of 2 to 8 runs.
- For the book of 521.6 million positions, see [9.3 of the manual](../../manual/en/09-large-books.md).
- When the file is on a hard disk and not in the cache of Windows, loading a book of 2.3 GB went from 33 to 25 seconds.

**GGS** (both versions with a fake local server, 2 threads)

| Case | Before the fix | This version |
|---|---|---|
| The next match begins while Edax thinks (4 runs) | Noticed after 20.1 to 57.6 seconds, and the move of the old match was sent | Noticed after 0.12 to 0.14 seconds, no move sent |
| 1 second left, from 40 empties to the end (4 games) | Out of time in 2 games | Never out of time |
| After a new connection, the end of the previous match arrives late (3 cases) | Edax opens itself to other matches during the match | It does not |
| After a new connection, the moves sent do not lead to the board (12 cases) | Another position is searched | The board sent is searched |

The 85 cases of the regression tests (`tests/regression.c`) passed, except for one that this configuration does not have (`last-empty-diagonals`). They include new cases for book files, lack of memory, the clock and GGS. The other tests of `tests/` (290 checks of the API, 557 cases of `book-learn`, `protocol-io`, `cassio-eof`) had no failure.

- GitHub Actions builds the Linux, macOS and ARM64 programs with PGO. They were not run on this PC: the Linux and macOS code was only checked for syntax, and the ARM64 program was only built with MSVC.

---

## v4.5.5-eval2.24

Tests of the fix of `get_moves_mmx` in `src/board_mmx.c`. Windows, MSVC, one thread, AMD Zen 5.

- Cause: MSVC moved the MMX instructions that take out the result after `_mm_empty()`. The x87 registers stayed in use, and floating-point numbers were not computed correctly after that.
- The function is used only when `wEdax-x86.exe` (`/arch:IA32`) runs on a CPU without SSE2.
- Fix: the result is stored in memory first, and read as integers after `_mm_empty()`.
- Test builds searched with the detection of the CPU changed to "no SSE2" and "no SSE2 and no MMX" (6 positions, depth 12).

| Detection of the CPU | Source of the previous version | This version |
|---|---|---|
| Unchanged (with SSE2) | 913,870 | 913,870 |
| No SSE2 | 7,586,107 | 913,870 |
| No SSE2 and no MMX | 913,870 | 913,870 |

- The MMX instructions after `emms` were counted in the machine code of the PGO builds: one place with the source of the previous version, 0 in this version.
- The regression tests all passed (AVX-512, x86-sse, x86, and x86 with the detection of the CPU changed to "no SSE2").
- No real CPU without SSE2 was used.
- GitHub Actions builds the Linux, macOS and ARM64 programs with PGO (`.github/ci/build-pgo.sh`, and `vc-pgo-a64` of `src/NMakefile`). The jobs check that the executables solve fforum-20-39 without an error and that the API test of the libraries has no failure. On Linux and macOS, they also check that the training build and the final build take the same number of nodes.

---

## v4.5.5-eval2.23

- The fix of the move ordering of nikque.36 is taken in.
- Tests with one thread, the AVX-512 build (x86-64-v4), gcc 13 without PGO, on Intel Ice Lake.
- 20 midgame positions (20 to 40 empty squares, level 18) searched the same 22,118,051 nodes as the previous version.
- The nodes of fforum-20-39 (level 60) grew from 95,647,576 in the previous version to 96,350,594 (0.7%), with 0 errors.
- The speed of exact searches was not measured in eval2.

---

## v4.5.5-eval2.22

- The four commits of nikque.35 were taken in (`3eb9202` and `06b68b1` are by Okuhara). eval2 defines `EVAL_WEIGHT_REDUCTION` (`3feeb2a`).
- In the `eval.dat` of eval2, the weights of plies 0 and 1 are byte for byte those of plies 2 and 3, and the weights of plies 54 to 60 are those of plies 52 and 53.
- The tests used builds without PGO (AVX-512, AVX2, and ASan builds of AVX-512 and AVX2), with the 399 positions of nikque.35 and a full board.
- This version and the source of the previous version (`0351492`) gave the same depth, score, node count and principal variation in all 399 positions and on the full board. ASan reported nothing.
- Memory (the 40 positions with 52 empty squares, level 16, working set during the search): AVX-512 108.1 MB → 85.6 MB.
- The speed of eval2 was not measured.

## v4.5.5-eval2.21

The engine and standalone eval_builder built on Windows x64. Synthetic inputs covered SGF/TXT BOM handling, games after a malformed TXT line, successful OBF solving and a missing OBF input. Playing strength and games with a production book were not measured.

Checks of the Windows release files (PGO) that replaced the earlier ones on 2026-11-26:

- The five executables (`wEdax-x86-64-v4`, `-v3`, `wEdax-x86-64`, `wEdax-x86-sse`, `wEdax-x86`) were built with the `vc-pgo-*` targets of `src/NMakefile`. The profiles came from `-n 1 -l 60 -solve problem\fforum-20-39.obf` and `-n 1 -l 18 -auto-store on -auto-start on -repeat 4 -auto-quit on -mode 2`.
- The three DLLs (`libedax-x64`, `-v3`, `-v4`) were built with `/LTCG:PGI`, trained with `libedax_test <dll> bench 20 1` and the full API test of `tests/libedax_test.c`, then built with `/LTCG:PGO`.
- fforum-20-39, exact search (1 thread, `-l 60`): the five PGO executables and the CI `wEdax-x86-64.exe` from before the replacement all had no wrong move or score. All six searched 95,647,576 positions.
- This is one position more than the record of v4.5.5-eval2.20 (95,647,575 with the Windows release programs). The cause of the difference was not investigated.
- The libedax API test (290 checks) of the three DLLs: 0 failures.
- Speed was not measured. The CPU was shared with other work, so the times were not compared.
- The 15 files that were not replaced (`wEdax-arm64.exe`, Linux, macOS, Android) were not part of these checks.

## v4.5.5-eval2.20

- This version and the version before (v4.5.5-eval2.20-pre1 with lazy auto and `pc-slope`) were compared with one thread.
  - The default of this version and the version before with `-sort-eval-shift 1,0,0 -sort-min-depth 7` had the same scores, nodes and principal variations, position by position: 13,261,057 nodes for 20 positions of the midgame (level 16), 2,209,833,428 for 25 positions of 26 empties (level 21).
  - `-pc-slope on -pc-dev on -pc-mob on` and the version before with the options of the order of the moves and the three numbers were the same, position by position (12,168,797 and 1,532,002,685 nodes).
  - The three set to `off` were the same as the default.
  - From the default of the version before to the default of this version, the nodes went from 13,494,056 to 13,261,057 (midgame) and from 2,225,410,591 to 2,209,833,428 (26 empties). The score differed in 0 positions, the best move in none.
- `pc-slope`, `pc-dev` and `pc-mob` set to `on` in `config.ini` gave the same search as `on` on the command line (checked with nikque).

- The Windows programs of the distribution solved fforum-20-39 with no wrong move or score. They searched 95,647,575 positions, the same for the three x64 programs (local PGO builds) and the two x86 programs of the CI.
- The libedax test (290 checks) of the three DLLs of the CI passed with no failure.
- The 7 jobs of the GitHub CI (release binaries) passed. The macOS arm64 job was cancelled the first time, as no machine was given to it, and passed when run again.

Not checked: the effect of the three settings and the strength in this version, the strength in games, 32 threads, a large real book, an Android device, the Linux and macOS versions, the use from a GUI.

---

## v4.5.5-eval2.20-pre1

- The tests of regressions (51/51), libedax (290 checks), book analysis (11/11), resuming, and book and base (557 checks) passed with no failure.
- The test that stops `book learn` at each write and resumes it passed with no failure.
- With the default settings, the number of positions searched on 20 midgame positions (level 14) was that of the previous version (7,799,021).
- The exact solves of fforum-20-39 had no wrong move or score (96,356,604 positions searched).
- `-pc-r`, `-pc-dev`, `-pc-mob`, `-pc-gate`, `-corr`, `-lmr`, `-lazy`, `-sort-eval-shift` and `-sort-min-depth` were each run alone, with no abnormal end.
- fforum-20-39 was solved exactly with the following two combinations, with no wrong move or score and no abnormal end.
  - `-pc-r`, `-pc-end`, `-pc-dev`, `-pc-mob`, `-corr`, `-lmr`, `-sort-eval-shift` and `-sort-min-depth` (one thread)
  - `-lazy`, `-split-probe`, `-lmr` and `-corr` (four threads)
- `stop`, and `?` of XBoard, sent just before a search began were never lost in 90 runs each. A `ping` just after `go` in NBoard was never lost in 60 runs.
- `book deviate`, `deviate2` and `book enhance` made the same books with one and four threads and `book-reproducible on`.
- The midgame speedup was 0.925 of the CPU time (AMD Ryzen 9 9950X, AVX-512 build, one thread, level 21, median of 8 runs). In 27 runs of 1,050 positions, depths, scores, best moves, positions searched and lines were unchanged.
- Loading a book of 80,068 positions 80 times took 0.936 of the CPU time for a book saved in order and 0.629 for one that is not (median of 10 runs). The books saved again were byte for byte the same.
- Scores and best moves were the same before and after the endgame speedup. The positions searched on fforum-20-39 fell from 108,368,547 to 96,356,604.

Not checked: the time settings, `-pc-end` and `-split-probe` alone, playing strength, 32 threads, large production books, Android devices, running the Linux and macOS builds, and use from a GUI.

---

## v4.5.5-eval2.19

- The five executables in the Windows distribution solved 24 synthetic endgame positions scored by an independent implementation with zero move or score errors. All seven Cassio EOF cases passed.
- All 279 API checks passed for each of the three DLLs.
- The x86-64-v4 executable was retested for all seven issues. The checks covered database summaries, an estimate with known error, GTP at game end and a legal pass, `q` in XBoard, GTP, and NBoard, a local GGS mock, and both help entries.
- For trials with totals of 2 and 4, `estimate` returned a mean of 3 and an error of 0.7071068.
- The [distribution CI](https://github.com/Nikque/edax-reversi-AVX/actions/runs/44573928843) built Linux, Intel Mac, Android, and Windows ARM64 binaries. The Linux library tests passed.
- The [fallback build](https://github.com/Nikque/edax-reversi-AVX/actions/runs/44577301101) cross-compiled the Apple Silicon executable and the universal library on Intel Mac from the same fix commit. Both architectures were verified and the Intel library tests passed. Native execution on Apple Silicon was not tested.

Production books, playing strength, communication with a live GGS server, and operation on Android devices remain untested.

---

## v4.5.5-eval2.18

- The solid-disc regression returned the correct bound of +10 for the position with exact score +10.
- The five executables in the Windows distribution gave the expected moves and scores on 20 FForum positions and the expected scores on 1,205 exact-endgame positions. All seven Cassio EOF cases passed for each executable.
- All 279 API checks passed for each of the three DLLs in the Windows distribution.
- The BMI2 final-move kernel matched an independent implementation on 71,168 positions. The evaluation setup, incremental evaluation and paired stability regression cases passed.
- [The distribution CI](https://github.com/Nikque/edax-reversi-AVX/actions/runs/44466216151) built the Linux, macOS, Android and Windows ARM64 binaries.

Playing strength, a production book, and SVE behavior and speed on hardware remain untested.
