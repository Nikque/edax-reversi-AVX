# Edax 4.5.5: release notes

[日本語](RELEASE-NOTES.ja.md)

## v4.5.5-eval2.27

Failed loads preserve the current game. If saving a game fails, the engine attempts to restore the player list.

**Changes**

- `book extract` accepts `all` and `draw` in any letter case.

**Fixes**

- If a log would overwrite a book or the evaluation file, the engine warns you and skips that log.
- `open` and `load` accept a score such as `40-24` after the moves on a line in a `.txt` file and issue a warning. They reject empty move lists and invalid moves such as `z9` in `f5d6 z9`.
- On Windows, reading a game stopped at a Ctrl-Z in the middle of the file. `.ggf` and `.sgf` files are now read to the end; a `.txt` file with one is not opened, and a warning is printed.
- In AVX2 builds for Linux, commands that compare symmetric positions, such as `importscore`, could crash or never end.
- `save` now writes the whole game before it replaces the old file. If saving fails, the old file remains.
- In PGN, GGF, SGF, WTB and EDX collections, the engine skips only the game containing an illegal move. The engine reports incomplete reads for truncated files.
- PGN readers now recognize an untagged game immediately after a result, even when its first move spans two input buffers.
- After a successful read of zero games, `base problem` and `base tofen` write an empty file.
- Saving games concurrently could lose players added to `WTHOR.JOU` by another writer. A failed player list update now stops the save.
- Appending games and updating the player list now require file locking.
- A mismatch between the player count and file length now stops the save without discarding extra data.
- `book import` preserves the current book if memory runs out or Ctrl-Z interrupts input. Text game collections also report unread data after Ctrl-Z.
- Temporary files and player list backups use exclusive creation. File length checks now work for `.wtb` files over 2 GB on 32-bit Linux.

**Compatibility**

- Search, evaluation, book formats and defaults are unchanged. Existing books remain compatible.

**Not checked** The release binaries have not been tested yet.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval227)

---

## v4.5.5-eval2.26

Fixes for books and game files that could be lost when a save failed, and for GGS.

**Books**

- Saving a large book with several threads failed when there was not enough memory for the output (a bug of eval2.25). The book is now written by one thread.
- Without memory for the table of win, draw and loss counts, Edax ended and the unsaved book was lost. It now stops the command with an error and keeps the book in memory. A book that has lost its counts is not saved or exported until it is loaded again.
- When a large book was saved, a failed write of its first part could be missed.
- When the file was replaced by another one while a large book was being loaded with several threads, the contents of the two files could be mixed. The load is now given up.
- `book extract all` could write games beyond a move that cannot be played, with a damaged book. `book export` and `book extract all` could crash with a book that has empty parts, or in a thread with a small stack.

**Game files**

- Saving games, `base edaxify`, `base problem` and `base tofen` lost the existing file when the write failed midway. The file is now replaced only after everything is written.
- Two programs saving to the same game file at the same time could mix their games. The one that starts later now gives up.
- When the list of players of `.wtb` files (`WTHOR.JOU`) could not be read, or there was no memory to add a player, games could be saved with the names of other players. They are not saved now.
- `base correct` and `base complete` cannot save a `.wtb` file without `WTHOR.JOU` next to it. They now say so before the long computation, not after it.

**GGS**

- When Edax looked for the start of the next match, it also read the lines after it. The message of a match of other players could stop the search.
- A board could not be read when the line with the side to move ended with a space.

**Building**

- The PGO training deleted the user's `*.pgo` files in the `bin` folder. It now runs in a folder of its own.
- On old ARM CPUs, the number of leading zeros of 0 was not a fixed value.

**Compatibility**

- The results of the search (moves, scores and node counts), `eval.dat` and the book file format are the same as in the previous version.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval226)

---

## v4.5.5-eval2.25

A search that is stopped no longer reports as 100% a score that it has not finished checking. Other problems are fixed too. The commands for large books are faster, and a book takes less memory.

**Changes**

- Large books are processed faster: loading, negamax, `book fix`, `book merge`, `book prune`, `book subtree`, `book reduce`, and selecting what to expand for the `book deviate` family. With a book of 521.6 million positions (9 threads), `book merge` went from 394 to 67 seconds, and a negamax from 43 to 13 seconds.
- A book takes less memory (32 bytes a position instead of 48). With a book of 521.6 million positions, the peak went from 26.1 to 18.7 GB.
- `book export`, `book import`, `book check`, `book extract all` and the `export` of the `book deviate` family are faster. With a book of 19.1 million positions (4 threads), `book export` went from 9.2 to 1.0 seconds, and `book import` from 60 to 17 seconds.
- The `base` commands, `count positions`, `count shapes` and `perft` use several threads. With 300,000 games (4 threads), the conversion of txt to ggf went from 3.9 to 0.5 seconds, and `base compare` from 8.8 to 1.0 seconds.
- The times and memory of this section were measured with the versions of the nikque line that hold the same functions (nikque.37 and nikque.38).

**Fixes: scores and selectivity**

- When a 100% endgame search ran out of time or was stopped with `stop`, it could report the score of its first move as 100% although the other moves had not been searched. Another move was sometimes better. A score is now reported as 100% only when all the moves have been searched. Otherwise the depth and the selectivity are those of the last search that was completed. The way the move and the score are chosen does not change. This holds for games, `hint`, NBoard, GTP, XBoard, Cassio, GGS and libedax.
- The progress lines (`-verbose 3`, Cassio) are fixed in the same way.
- With two or more threads, one thread could stop alone when the time ran out. A node with moves that had not been searched was then stored in the hash table as complete. All the threads now stop together.
- An exact search could use the values stored by `book feed-hash` as 100% values. They are now stored with a selectivity of at most 99%.
- In the midgame, the value at depth 4 of a node without a legal move was stored as 100% although it came from a selective search. This does not affect the results of exact searches.

**Fixes: parallel search and time**

- A thread that helped another one while waiting for its own helpers kept its node locked. The other threads of the node could not record a better move, and the previous move could be played when the time ran out.
- When pondering started late, it could search a board on which the next move was being played, or the time of the move could be lost.
- After a wrong guess in pondering, Edax waited about 16 ms even if the search had already stopped. The time spent waiting was not deducted from the clock either.
- With hardly any time left, Edax still used 0.1 seconds a move and could run out of time. When less than 0.12 seconds is left for each move, the time left is now divided by the number of moves. On GGS, less than one second was always taken for a full second.

**Fixes: output, protocols and exit**

- Extra lines (such as `*** SEARCH STILL RUNNING ? ***`) could appear on the standard output when the time ran out.
- The total time of `-solve` and similar commands could include the time since the computer was started (when a position ran out of time).
- The node count of a progress line could be that of one thread only. The list of settings showed the sorting depths of `all` and `cut` under each other's name. The end of the line of each iteration was not written until the next line.
- Cassio: searching again a position without a legal move could crash. Stopping at once a repeated search could leave the result of the previous position.
- GGS: when a board message was cut and its rest arrived more than 50 ms later, the move was not played. When the end of a match was announced after the start of the next one, the next match was treated as finished.
- GGS: when a match ended while Edax was thinking (for example, the opponent ran out of time) and the next one began, Edax noticed it only after the search of the old match. The clock of the next match was already running.
- GGS: after a new connection, Edax did not treat the match that goes on as its own. It opened itself to other matches, and the end of an earlier match stopped its pondering. When the moves sent by the server did not lead to the board, it searched another board.
- Systems other than Windows: when the GGS connection was lost, Edax could end without saving the book, or wait for the standard input and never end.
- macOS: the deprecated spin lock functions are replaced. The Intel build needs macOS 10.12 or later, the Apple silicon build macOS 11 or later.

**Fixes: books and games**

- `book feed-hash` never ended with a large book. When it is not done after 8 million positions, it now stores only the positions nearest to the current one. It could also crash with a damaged book.
- When `book check`, `base compare`, `count positions` or `count shapes` ran out of memory, Edax ended and a book that was not saved yet was lost. It now prints an error and gives up that command only.
- Writing a game that has moves after its end to a pgn file never ended.
- Writing a game whose first move cannot be played to a pgn file could write a move of the game written before it.
- In `.edx` files, the end of a name from a previous game could be written after the name of a player.
- Reading an `.edx` file of more than 2 GB said that it could not be read completely, even when it was.

**Compatibility**

- `eval.dat` and the book file format are the same as in eval2.24. The previous versions can load the books saved by this one.
- The faster code does not change the contents of grown books, nor of the files written by the `book` and `base` commands (with the same number of threads and settings, and `book-reproducible = on`).
- The scores of exact searches are the same. The node counts with one thread are the same on FFO 20 to 39. In the midgame (level 18, 60 positions) the scores are the same and the node count changes by 0.001% (because of the value at depth 4).

**Checks**: 104 positions with 20 to 26 empties were stopped by the time limit or by `stop` (1 and 4 threads). The previous version reported 100% 602 times, and the score was wrong 23 times. This version reported 100% 492 times, always with the right score.

**Not checked**: running on Linux and macOS (the Linux code was only checked for syntax).

---

## v4.5.5-eval2.24

This release takes in the changes of [v4.5.5-nikque.37](https://github.com/Nikque/edax-reversi-AVX/blob/edax-4.5.5-fixes/RELEASE-NOTES.md#v455-nikque37): on old CPUs without SSE2 (Pentium III, Athlon XP and others), searches of `wEdax-x86.exe` were very slow. On a CPU with SSE2, the search results are the same as in the previous version.

**Fixes**

- On a CPU without SSE2, `wEdax-x86.exe` pruned almost nothing in the midgame (ProbCut), as in nikque.37. With eval2, a search of 6 positions to depth 12 took 7,586,107 nodes instead of 913,870, about 8 times as many.

**Changes**

- The Linux and macOS executables and libraries and `wEdax-arm64.exe` are now PGO builds too. In the previous version they were built without PGO.
- The Android executables and libraries are still built without PGO, as in the previous version.

**Compatibility**

- `eval.dat` and the book file format are the same as in the previous version.
- The search results (scores and node counts) are the same as in the previous version, except those of `wEdax-x86.exe` on a CPU without SSE2.

**Not checked**: a real CPU without SSE2 (checked on a CPU with SSE2, switched to the code for CPUs without it), the speed of the Linux, macOS and ARM64 builds with PGO, Android devices.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval224)

---

## v4.5.5-eval2.23

This release takes in the changes of [v4.5.5-nikque.36](https://github.com/Nikque/edax-reversi-AVX/blob/edax-4.5.5-fixes/RELEASE-NOTES.md#v455-nikque36). Exact searches to the end with no selectivity order the moves as before nikque.33 (a fix of a slowdown reported by Toshihiko Okuhara).

**Fixes**

- Exact searches with no selectivity order the moves as before nikque.33 (as in nikque.36). The other searches stay as in the previous version.

**Changes**

- `book.c` of the source names Nikque as an author too.

**Compatibility**

- `eval.dat` and the book file format are the same as in the previous version.
- The results of midgame searches (scores and node counts) are the same as in the previous version.
- Exact searches with no selectivity search other node counts. Their scores and best moves do not change.

**Not checked**: the speed of exact searches in eval2 (about 0.94 times as long for fforum-40-59 in nikque.36), the gain of the Windows PGO builds and on AMD CPUs, production books.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval223)

---

## v4.5.5-eval2.22

This release takes in the changes of [v4.5.5-nikque.35](https://github.com/Nikque/edax-reversi-AVX/blob/edax-4.5.5-fixes/RELEASE-NOTES.md#v455-nikque35) (changes by Toshihiko Okuhara, [Nikque/edax-reversi-AVX#1](https://github.com/Nikque/edax-reversi-AVX/pull/1)). The AVX2 builds no longer use the gather instructions, and the AVX-512 builds use less memory. The scores do not change.

**Changes**

- The evaluation no longer uses the AVX2 gather instructions (as in nikque.35).
- The AVX-512 builds free the original weight table once the table of each ply is made. Memory during a search: 108.1 MB → 85.6 MB.
- In the `eval.dat` of eval2, the weights of plies 0 and 1 are those of plies 2 and 3, and the weights of plies 54 to 59 are those of plies 52 and 53. So, unlike nikque.35, eval2 keeps the number of weight tables of the previous version.

**Compatibility**

- The search results (scores and node counts), `eval.dat` and the book file format are the same as in the previous version.

**Notes**

- The five Windows x64 and x86 executables and the three DLLs are local PGO builds.
- `wEdax-arm64.exe` and the Linux, macOS and Android executables and libraries are GitHub Actions builds (without PGO).

**Not checked**: the speed of eval2 (0.90 of the time in the AVX2 build of nikque.35), Intel CPUs, production books, playing strength.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval222)

---

## v4.5.5-eval2.21

- Corrected cancellation in threaded search, GGS disconnect handling and search-window boundaries.
- Book learning validates progress before resuming. If the progress file cannot be written, the engine saves the intermediate book, invalidates stale progress and issues a warning.
- SGF and TXT readers accept a UTF-8 BOM. A malformed TXT line no longer discards subsequent games.
- A missing input to `-solve` sets exit status 1. The interactive command reports an error and continues.
- The evaluation file is version 3.3.0 of the eval2 series.
- The five Windows x64 and x86 executables and the three DLLs are local PGO builds. The release ZIP was replaced on 2026-11-26. ZIP files downloaded before then were built without PGO in GitHub Actions.
- `wEdax-arm64.exe` and the Linux, macOS and Android executables and libraries are still the GitHub Actions builds (without PGO).

- libedax now honors an `edax_stop` request that arrives just before the next hint or benchmark search begins. On cancellation, `edax_hint` retains completed hints. `edax_hint_next` and `edax_hint_next_no_multipv_depth` return `LIBEDAX_NOMOVE` for a cancelled search. The benchmark omits the cancelled position from its totals.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval221)

## v4.5.5-eval2.20

The release of v4.5.5-eval2.20-pre1 with the better search of v4.5.5-nikque.33. The time of a move and the order of the moves change. The three changes of the probcut are off by default and can be turned on in `config.ini`.

**Changes**

- All the changes of v4.5.5-eval2.20-pre1.
- The changes of the search and of the settings are those of [v4.5.5-nikque.33](https://github.com/Nikque/edax-reversi-AVX/blob/edax-4.5.5-fixes/RELEASE-NOTES.md#v455-nikque33). The time of a move and the order of the moves are always on. `pc-slope`, `pc-dev` and `pc-mob` are `off` by default.
- `lazy` takes `auto`. The default is `0`.
- The test options and the options of the two fixed changes are deleted, as in v4.5.5-nikque.33.

**Compatibility**

- With the default settings too, the nodes change, as the order of the moves changes. The scores and the moves are nearly the same, but a score may change now and then in a search with probcut.
- In a game with a time, the depth reached changes.
- With `pc-slope`, `pc-dev` or `pc-mob` on, the scores and the moves change, and so does a book learned with them.
- The `eval.dat` and the book file format are the same as in the version before.

**Notes**

- With a deleted option on the command line, the program shows its usage and ends. Fix the scripts that pass one.

**Not checked**: the values of the three settings come from the games of Heath; their effect and the strength in this version are not measured.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval220)

---

## v4.5.5-eval2.20-pre1

A pre-release with the book and base functions, new search settings and fixes of v4.5.5-nikque.33-pre1.

**Changes**

- The book and base functions of Edax 4.7 and new search settings were added, as in [v4.5.5-nikque.33-pre1](https://github.com/Nikque/edax-reversi-AVX/blob/v4.5.5-nikque.33-pre1/RELEASE-NOTES.md#v455-nikque33-pre1).

- The midgame search of the AVX-512 builds is faster: 0.93 of the CPU time in a test at level 21 with one thread. Memory use grows by about 28 MB.
- Books load faster: 0.94 of the CPU time in a test with a book saved in order, 0.63 with one that is not.
- Sorting in the book and base functions is faster. The results are unchanged.
- The endgame speedup of v4.5.5-nikque.32 is included. Scores and best moves are the same, and fewer positions are searched in the endgame: 0.89 of them in the fforum-20-39 test.

**Fixes**

- In a timed search with several threads, the whole search could stop just after its time had been extended. Split searches now use the extended time.
- Reading a `.pgn` with a pass (`pass`) could lose the rest of that game and the next game. Passes are now read.
- `stop` of the standard input, and `?` of XBoard, could be lost when they arrived just before a search began. They now stop it. This fix does not cover GGS or `edax_stop` of the DLL.
- Starting a new game while pondering waited for the pondering to end. The pondering is now stopped first.
- `book learn` could fail to continue after a stop around a save to `.store` (since v4.5.5-nikque.29, eval2.17 and heath.16). It can now continue wherever it stops. A `.learn` written by the previous versions can still be used.
- In NBoard, a `ping` just after `go` did not stop the search. It now stops it and the move is sent.
- Loading a book that was not saved in order could take up to about twice the memory of its positions. It now takes the same as a book saved in order.
- Failing to allocate memory while reading `eval.dat` ended the program without a message. It now ends with an error.
- The other fixes of the book and base functions are those of [v4.5.5-nikque.33-pre1](https://github.com/Nikque/edax-reversi-AVX/blob/v4.5.5-nikque.33-pre1/RELEASE-NOTES.md#v455-nikque33-pre1).

**Compatibility**

- The previous release's `eval.dat` and books remain compatible. The book file format is unchanged.
- With the default settings, searches with a given level or depth give the same scores and best moves as the previous version.
- Timed searches with several threads can give different results because of the fix.
- `book play` and `base complete` can give results different from the previous version when they run in parallel.
- Books made by the `book deviate` family, `book enhance` and `book leaf expand` can differ slightly from the previous version, as the repeated searches are gone.
- The lines written by `book extract` end where they join, so they can be shorter and fewer than before.
- `book play` can give other values to positions that cannot be reached from the initial position.
- `book play` no longer saves at every round. An interrupted run can lose up to `book-save-interval` (60 minutes by default).
- Saving games needs free space for two copies of the file.
- `book play n` creates a `.play-to` file and `base complete` a file with `.completing` for their progress. Do not delete them before resuming.
- `book play` without a number, `book extract`, `base convert` and `base unique` keep their previous meaning, which differs from Edax 4.7.

**Notes**

- The Linux builds need glibc 2.38 or later.
- This is a pre-release for testing. Setting names and defaults may change before the final version.
- Keep a copy of important books before use.
- To continue `book learn`, load `.store` with `book load` first. Without this, `.learn` is overwritten and it may no longer be possible to continue from that `.store`.

**Not checked**: the time settings, `-pc-end` and `-split-probe` alone, playing strength, 32 threads, large production books, Android devices, running the Linux and macOS builds, and use from a GUI.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval220-pre1)

---

## v4.5.5-eval2.19

This release includes the changes from [v4.5.5-nikque.31](https://github.com/Nikque/edax-reversi-AVX/blob/edax-4.5.5-fixes/RELEASE-NOTES.md#v455-nikque31).

**Compatibility**

- The previous release's `eval.dat`, books, and search and learning settings remain compatible.

**Not checked.** Production books, playing strength, and communication with a live GGS server.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval219)

---

## v4.5.5-eval2.18

This release includes the changes from [v4.5.5-nikque.30](https://github.com/Nikque/edax-reversi-AVX/blob/edax-4.5.5-fixes/RELEASE-NOTES.md#v455-nikque30).

**Compatibility**

- The fix can change search results or node counts in affected positions. The evaluation function, `eval.dat`, and the book file format are the same as in the previous release.

**Not checked**. Playing strength, a production book, and SVE behavior and speed on hardware.

[Tests and measurements](docs/validation/eval2.en.md#v455-eval218)

---

## v4.5.5-eval2.17 (with the changes of v4.5.5-nikque.29)

The changes of v4.5.5-nikque.29 are added to v4.5.5-eval2.16: **`book correct`, `book leaf recalculate` and `book learn` go on from a book saved before they ended (marks in the book, removed when the command ends; for `book learn`, the file `<book-file>.learn`), and `book deepen` works.** A book saved before `book correct` or `book leaf recalculate` ended holds marks, and the versions up to v4.5.5-eval2.16 read it as a damaged book. The search, `eval.dat` and the book file format do not change.

Checks:

- `tests/book-resume.py` (40 checks), the 14 book suites (the same books as v4.5.5-eval2.16 except the save date; S3 with `-book-seed 1`), `tests/regression.c` (50 cases): passed.
- The 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same depths, scores, moves and node counts (78,733,311) as v4.5.5-eval2.16, and the 1,205 positions of the exact-search fix with 0 wrong scores; the 3 DLLs pass the 279 API checks; suite F of `book-reproducible` gives the same books.
- Speed: not measured (the search is not changed).

## v4.5.5-eval2.16 (with the changes of v4.5.5-nikque.28)

The fix of v4.5.5-nikque.28 is added to v4.5.5-eval2.15: **the exact search could rarely give a wrong score (and move) at level 60 from 17 empties on.** An exact search (a level whose depth is the number of empties, with no selectivity) first searches the position with selectivity (probcut), then exactly. Between those iterations, a node of the midgame search at the depth where the endgame search starts (`DEPTH_MIDGAME_TO_ENDGAME`, 15 empties) was stored in the hash table as exact, because its moves are searched by the endgame search. When that node has to pass, the search of the opponent stays in the midgame search at the same depth, where probcut can cut it: that score was stored as exact and taken by the exact iteration. The exact score of the root, and its move, could then be wrong (by a few discs). About 1 to 2 exact searches in 100,000 at 17 empties gave a wrong score (with 1 or 4 threads, with any hash table size: the same positions every time). Now such a node (a pass) is stored with the selectivity of the search (`NWS_midgame` of `midgame.c`). The same error is in Edax 4.5.5 and 4.5.6 of Toshihiko Okuhara (edax-reversi-AVX, also its master of 2026-11-03), from which this version comes (267 of the 1,205 positions below are wrong with the 4.5.5 program and with 4.5.6 built from its source; 0 with the same fix). Edax 4.6 and 4.7 of Richard Delorme do not have it (0 of 1,205). The evaluation function and `eval.dat` are those of v4.5.5-eval2.1 (the same file); nothing else is changed.

Checks:

- The 5 Windows release programs (PGO) solve the 1,205 positions whose exact scores were wrong (`-l 60`, 1 thread) with 0 wrong scores (366 with v4.5.5-eval2.15); fforum-20-39 with 1 thread gives the same depths, scores and moves as v4.5.5-eval2.15 (78,733,311 nodes, 78,733,223 with eval2.15); the 7 Cassio cases pass; the 3 DLLs pass the 279 API checks. `tests/regression.c` `core` passes with 1 and 4 threads.
- Speed: not measured.

## v4.5.5-eval2.15 (with the changes of v4.5.5-nikque.27)

The changes of v4.5.5-nikque.27 (the nikque.27 entry below: a book file held by another program at the start is not replaced, `edax_book_file_status` of libedax, the fixes of the book files that could not be loaded, `book import`, `book merge`, the `export` of the `book deviate` family, libedax and others, and the code rearranged without changing what it does) are added to v4.5.5-eval2.14. **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file). The search and its results are those of v4.5.5-eval2.14; the answers differ from eval2.14 only in the cases of nikque.27.

- Manual: 4.1, 6.6, 7.3, 8.4, 8.5, 12.2, 12.4 and 13.1 have the same text as the nikque manual.

Checks:

- Before and after the changes (builds of the same source), on test books with 1 and 4 threads: the book commands (76 cases) write the same files and give the same answers, the analysis commands (20,046) give the same answers, and 25 cases of the other commands give the same output (but the time and the line numbers of `book.c` in its error messages). The differences of `tests/regression.c` are the line numbers of `book.c`, the new cases and checks, and `enhance`, which varied from run to run before (a random seed from the clock). The new checks of the bugs (`tests/libedax_test.c`, `tests/book-analyze.c`, `tests/regression.c`) fail with the code before the fixes, but a few that cannot hit the bug on purpose (checked with test copies of the code).
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the 14 tests of damaged books and wrong words pass; so do the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs of positions, the background thread, the lines of `book bestlines` and `book findline`). The unit tests of the analyses (`tests/book-analyze.c`) pass, the earlier ones with the numbers of the previous version, and the 3 new ones (`book moveinfo` without memory, the limit of the numbers of the items, the memory of a count given away) too.
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and lines as v4.5.5-eval2.14; the 7 Cassio cases pass. The 3 DLLs: the API checks (`tests/libedax_test.c`, 279 checks), 0 failures. Suite F of `book-reproducible` gives the same books as v4.5.5-eval2.14. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 251 checks (all but the 28 for Windows only), 0 failures. Android (NDK r27d): no warning. Release CI (run 42432244412): the Linux and macOS libraries pass 251 API checks with 0 failures, and fforum-1-19 on macOS gives the same node counts as before (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs and DLLs are the local PGO builds. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (only the handling of the book files that could not be loaded or opened, the fixes of the commands above, the functions of libedax, and the code rearranged without changing what it does). The node counts above check that the search is the same.
- Size (against v4.5.5-eval2.14): the 5 Windows programs −1,024 to +1,536 bytes, the 3 DLLs +1,536 to +3,584 bytes. Built by the release workflow: the Linux programs −4,096 to +4,128 and libraries −4,096 to +8,192, the macOS programs +64 and −8,136 and library +480, Windows ARM64 +3,584, the Android programs −696 and +344 and libraries +520 and +32 bytes.
- Speed: not measured.

## v4.5.5-eval2.14 (with the changes of v4.5.5-nikque.26)

The changes of v4.5.5-nikque.26 (the nikque.26 entry below: the `export` of `book deviate`, `book deviate2` and `book deviate3`, `edax_book_deviate_export` of libedax, the mark `@cancel id=N state=none export=1`) are added to v4.5.5-eval2.13. **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file). The answers of the commands without `export` and the search are those of v4.5.5-eval2.13.

- Manual: 7.3 and 12.4 have the same text as the nikque manual.

Checks:

- The test of the export: the lines written are compared with sets computed apart in Python (the positions with a leaf to expand, the ends, all the positions of the lines): on 41 positions of 3 test books, the 4,545 cases (3 commands, 5 ranges, 3 kinds) are all the same; every line can be played from the start, its moves follow the walk, and with `book deviate2` and `book deviate3` its total loss is the smallest. The mark `export=1` in the first answer is there.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the 14 tests of damaged books and wrong words pass; so do the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs of positions, the background thread, the lines of `book bestlines` and `book findline`). The unit tests of the analyses (`tests/book-analyze.c`) pass with the numbers of the previous version.
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and lines as v4.5.5-eval2.13; the 7 Cassio cases pass. The 3 DLLs: 204 API checks (verify18), 0 failures; the test with the export (`tests/libedax_test.c`, 218 checks) has no failure either. Suite F of `book-reproducible` gives the same books as v4.5.5-eval2.13. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 218 checks, 0 failures. Android (NDK r27d): no warning. Release CI (run 41843776946): the Linux and macOS libraries pass 218 API checks with 0 failures, and fforum-1-19 on macOS gives the same node counts as before (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs and DLLs are the local PGO builds. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (only the export and its mark in `book_analyze.c`, the reading of the command and `help book` in `edax.c`, and the function of libedax are new). The node counts above check that the search is the same.
- Size (against v4.5.5-eval2.13): the 5 Windows programs +3,584 to +5,120 bytes, the 3 DLLs +17,920 to +19,456 bytes. Built by the release workflow: the Linux programs +8,192 to +12,288 and libraries +8,192 to +16,384, the macOS programs +16,512 and +12,288 and library +128, Windows ARM64 +6,656, the Android programs +7,496 and +3,656 and libraries +8,520 and +4,368 bytes (the functions of the export).
- Speed: not measured.

## v4.5.5-eval2.13 (with the changes of v4.5.5-nikque.25)

The changes of v4.5.5-nikque.25 (the nikque.25 entry below: an umigame number marked `exact=0` is the same whatever the build) are added to v4.5.5-eval2.12. **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file). The search and its results are those of v4.5.5-eval2.12 (but the umigame numbers marked `exact=0`).

- Manual: 12.4 has the same text as the nikque manual.

Checks:

- Tests (`tests/book-analyze.c`, the tests of nikque.25): every test, `umigame-order` included, passes with the same numbers as nikque.25.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the 14 tests of damaged books and wrong words pass; so do the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs of positions, the background thread, the lines of `book bestlines` and `book findline`).
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and lines as v4.5.5-eval2.12; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. Suite F of `book-reproducible` gives the same books as v4.5.5-eval2.12. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 204 API checks, 0 failures. Android (NDK r27d): no warning. Release CI (run 40650324945): the Linux and macOS libraries pass 204 API checks with 0 failures, and fforum-1-19 on macOS gives the same node counts as before (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs and DLLs are the local PGO builds. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (only the order in which `book_analyze.c` drops the terms of an umigame number is changed). The node counts above check that the search is the same.
- Size (against v4.5.5-eval2.12): the 5 Windows programs +0 to +1,536 bytes, the 3 DLLs the same size. Built by the release workflow: the Linux and macOS executables and libraries and Windows ARM64 the same size, Android executables +32 and +32 bytes and libraries +32 and +16 bytes.

## v4.5.5-eval2.12 (with the changes of v4.5.5-nikque.24)

The changes of v4.5.5-nikque.24 (the nikque.24 entry below: the umigame numbers, the numbers of positions, `book levels` and `book missing` taken over from the positions before) are added to v4.5.5-eval2.11. **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file). The search and its results are those of v4.5.5-eval2.11.

- Manual: 12.4 describes the three changes of nikque.24, with the same text as the nikque manual.

Checks:

- Tests (`tests/book-analyze.c`, the tests of nikque.24): the umigame numbers, the numbers of positions and the answers of `book missing` taken over were compared with the answers found from each position alone, for every move, with no difference. The tests of the precision stages and of the hint pass too (the same numbers as eval2.11).
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the 14 tests of damaged books and wrong words pass; so do the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs of positions, the background thread, the lines of `book bestlines` and `book findline`).
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and lines as v4.5.5-eval2.11; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. Suite F of `book-reproducible` gives the same books as v4.5.5-eval2.11. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 204 API checks, 0 failures. Android (NDK r27d): no warning. Release CI (run 40629265761): the Linux and macOS libraries pass 204 API checks with 0 failures, and fforum-1-19 on macOS gives the same node counts as before (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs and DLLs are the local PGO builds. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (only the code of `book_analyze.c` that finds the umigame numbers and the numbers of positions of `book moveinfo`, `book levels` and `book missing` is changed). The node counts above check that the search is the same.
- Size (against v4.5.5-eval2.11): the 5 Windows programs +0 to +2,048 bytes, the 3 DLLs the same size. Built by the release workflow: Linux executables +4,096 bytes and libraries +0 to +4,096 bytes, macOS executables +0 bytes and library +32,896 bytes, Android executables +1,488 and +832 bytes and libraries +1,520 and +864 bytes, Windows ARM64 +1,024 bytes.

## v4.5.5-eval2.11 (with the changes of v4.5.5-nikque.23)

The changes of v4.5.5-nikque.23 (the nikque.23 entry below: the precision stages of `book moveinfo` taken over from the answers of the positions before and after, the hint for a book command typed without `book`) are added to v4.5.5-eval2.10. **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file). The search and its results are those of v4.5.5-eval2.10.

- Manual: every book command is written in the form `book …` (`book leaf expand 30 30` and so on). The review of the wording of the nikque manual was applied to the eval2 manual too. The version described (v4.5.5-eval2.10), the names of the versions (`v4.5.5-eval2.N`), the version of `eval.dat` (3.3.0) and the place of the records (this `README-NIKQUE.*`) follow eval2, and the figures measured with nikque versions and the original `eval.dat` say so.
- The rewriting of the nikque documents (README, release notes, records moved to `docs/validation/`, `README-NIKQUE.*` removed) is not in eval2.

Checks:

- Tests (`tests/book-analyze.c`): the precision stages taken over were compared with the stages walked from each position alone, for every move, with no difference (200 random books, 3 bases, 5 ranges, 3 orders of the positions; one test book). The hint of the warning (24 cases) and the umigame test pass too.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the 14 tests of damaged books and wrong words pass; so do the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs of positions, the background thread, the lines of `book bestlines` and `book findline`).
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and lines as v4.5.5-eval2.10; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. Suite F of `book-reproducible` gives the same books as v4.5.5-eval2.10. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 204 API checks, 0 failures. Android (NDK r27d): no warning. Release CI (run 40423804909): the Linux and macOS libraries pass 204 API checks with 0 failures, and fforum-1-19 on macOS gives the same node counts as before (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs and DLLs are the local PGO builds. No program or library holds a folder of the build machine.
- The warning of `book_analyze.c` in the gcc 11.4 `x86-64-v4` build (a write that might go beyond an array, a false alarm: the number of ranges is at most 8 when the command is read) is gone with one line that checks the number of the range (it works the same).
- The search, the evaluation, the book learning and the file format are not changed (the code changed finds the precision stages of `book moveinfo`, and writes the warning of an unknown command). The node counts above check that the search is the same.
- Size (against v4.5.5-eval2.10): the 5 Windows programs +1,536 to +3,584 bytes, the 3 DLLs +512 bytes. Built by the release workflow: Linux programs +8,192 to +16,384 bytes and libraries +8,192 to +12,288 bytes, macOS programs +8,200 and +16,528 bytes and library +0 bytes, Android programs +2,520 and +4,368 bytes and libraries +2,352 and +4,368 bytes, Windows ARM64 +4,096 bytes.

## v4.5.5-eval2.10 (with the changes of v4.5.5-nikque.22)

v4.5.5-eval2.9 with the changes of v4.5.5-nikque.22 (below: less time and memory for `book reduce` and `book reducecount`, and the new settings `book-reduce-index`, `book-reduce-reuse`, `book-reduce-shrink`, `book-reduce-walk`). **The evaluation and `eval.dat` are still those of v4.5.5-eval2.1** (the same file). The search and the results are the same as v4.5.5-eval2.9.

Checks:

- The tests of `book reduce` and `book reducecount` (the tests of nikque.22) all agree, 546 cases (with 4 threads and 1 thread, with the count first).
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the tests of damaged books and wrong words (14 cases) all pass; the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs, the background thread, the lines of `book bestlines` and `book findline`) find no error.
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and principal variations as v4.5.5-eval2.9; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. The books of suite F of `book-reproducible` are those of v4.5.5-eval2.9. The 4 Linux builds (WSL, gcc 11.4) give the same rows, and the 3 libraries pass 204 API checks, 0 failures. Android (NDK r27d): no warning. Release workflow (run 40014781527): the API checks of the Linux and macOS libraries, 204, 0 failures; fforum-1-19 on macOS with the same node counts as v4.5.5-eval2.9 (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs are the local PGO builds. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (the code changed runs only when `book reduce` or `book reducecount` is typed, or reads their settings); the node counts above show that the search is the same.
- Size (against v4.5.5-eval2.9): the 5 Windows programs +4,096 to +5,120 bytes, the 3 DLLs +1,024 to +1,536 bytes. Built by the release workflow: Linux programs +4,096 to +8,192 bytes and libraries +8,224 to +12,288 bytes, macOS programs +0 and +8,200 bytes and library +80 bytes, Android programs +3,576 and +6,104 bytes and libraries +3,672 and +6,248 bytes, Windows ARM64 +6,144 bytes.

## v4.5.5-eval2.9 (with the changes of v4.5.5-nikque.21)

v4.5.5-eval2.8 with the changes of v4.5.5-nikque.21 (below: the way `book reduce` and `book reducecount` work is changed, and a damaged book and wrong words are dealt with; with a sound book, the positions kept are the same). **The evaluation and `eval.dat` are still those of v4.5.5-eval2.1** (the same file). The search and the results are the same as v4.5.5-eval2.8.

Checks:

- The tests of `book reduce` and `book reducecount` (the tests of nikque.21) all agree, 546 cases, with 4 threads and with 1 thread. The tests of a damaged book and of wrong words (the 14 cases of nikque.21) all pass.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the tests of damaged books and wrong words (14 cases) all pass; the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs, the background thread, the lines of `book bestlines` and `book findline`) find no error.
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and principal variations as v4.5.5-eval2.8; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. The books of suite F of `book-reproducible` are those of v4.5.5-eval2.8. The 4 Linux builds (WSL, gcc 11.4) give the same rows, and the 3 libraries pass 204 API checks, 0 failures. Release workflow (run 39950151867): the API checks of the Linux and macOS libraries, 204, 0 failures; fforum-1-19 on macOS with the same node counts as v4.5.5-eval2.8 (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs are the local PGO builds. No program or library holds a folder of the build machine.
- Size (against v4.5.5-eval2.8): the 5 Windows programs +4,096 to +6,144 bytes; the 3 DLLs the same size. Built by the release workflow: Linux programs +8,192 bytes and libraries +8,192 to +12,288 bytes, macOS programs +8,200 and +16,512 bytes and library +32,896 bytes, Android programs +4,112 and +7,104 bytes and libraries +4,128 and +7,104 bytes, Windows ARM64 +6,144 bytes.

## v4.5.5-eval2.8 (with the changes of v4.5.5-nikque.20)

v4.5.5-eval2.7 with the changes of v4.5.5-nikque.20 (below: `book reduce`, which makes the book lighter, and `book reducecount`, which counts before removing). **The evaluation and `eval.dat` are still those of v4.5.5-eval2.1** (the same file). The search and the results are the same as v4.5.5-eval2.7.

Checks:

- The tests of `book reduce` and `book reducecount` (the tests of nikque.20: 3 small books made for the tests, compared with a computation written apart) all agree, 529 cases.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) all agree; the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs, the background thread, the lines of `book bestlines` and `book findline`) find no error.
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and principal variations as v4.5.5-eval2.7; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. The books of suite F of `book-reproducible` are those of v4.5.5-eval2.7. The 4 Linux builds (WSL, gcc 11.4) give the same rows, and the 3 libraries pass 204 API checks, 0 failures. Release workflow (run 39887059716): the API checks of the Linux and macOS libraries, 204, 0 failures; fforum-1-19 on macOS with the same node counts as v4.5.5-eval2.7 (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs are the local PGO builds. No program or library holds a folder of the build machine.
- Size (against v4.5.5-eval2.7): the 5 Windows programs +3,072 to +5,120 bytes; the 3 DLLs the same size. Built by the release workflow: Linux programs +8,192 to +12,288 bytes and libraries +4,096 to +8,192 bytes, macOS programs +16 and +12,288 bytes and library +32,960 bytes, Android programs +3,120 and +7,136 bytes and libraries +3,216 and +7,216 bytes, Windows ARM64 +5,632 bytes.

## v4.5.5-eval2.7 (with the changes of v4.5.5-nikque.19)

v4.5.5-eval2.6 with the changes of v4.5.5-nikque.19 (below: the book analysis commands for a GUI, `book moveinfo`, `book missing`, `book levels`, `book bestlines`, `book findline`, and `stop id=N`). **The evaluation and `eval.dat` are still those of v4.5.5-eval2.1** (the same file). The search and the results are the same as v4.5.5-eval2.6.

Checks:

- The tests of the analysis commands (the same as for nikque.19: the comparisons on 3 small books, 164 runs of the real `book deviate`, 40,000 random graphs of positions, the background thread) all pass.
- Search: 17 positions with 1 thread, level 14 and no book give the same depths, scores, node counts (7,676,900 in all) and principal variations as v4.5.5-eval2.6. The 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (78,733,223) and principal variations as v4.5.5-eval2.6; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. The books of suite F of `book-reproducible` are those of v4.5.5-eval2.6. Release workflow (run 39501777572): the API checks of the Linux and macOS libraries, 204, 0 failures; fforum-1-19 on macOS with the same node counts as v4.5.5-eval2.6 (x64 2,192,396, arm64 2,196,096). The Windows x86 and x64 programs are the local PGO builds. No program or library holds a folder of the build machine.
- Size (against v4.5.5-eval2.6): the 5 Windows programs +40,448 to +41,472 bytes; the 3 DLLs the same size. Built by the release workflow: Linux programs +73,728 to +90,112 bytes and libraries +73,760 to +86,048 bytes, macOS programs +66,176 and +73,856 bytes and library +99,184 bytes, Android programs +31,528 and +52,152 bytes and libraries +31,936 and +52,968 bytes, Windows ARM64 +48,640 bytes.

## v4.5.5-eval2.6 (with the changes of v4.5.5-nikque.18)

v4.5.5-eval2.5 now holds the changes of v4.5.5-nikque.18 (the nikque.18 entry below): the programs no longer hold the folder where they were built. **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file); the search and the results are those of v4.5.5-eval2.5.

Checks (one logical CPU):

- fforum-20-39 with 1 thread: the 5 Windows programs give the same depths, moves, scores, node counts (78,733,223) and principal variations as those of v4.5.5-eval2.5. Cassio: 7 cases. The 3 DLLs: 204 API checks, 0 failures. `book-reproducible`: the books of suite F are those of v4.5.5-eval2.5.
- Linux (WSL, gcc 11.4, built as the release binaries workflow does): the 4 programs give the same rows as the Windows programs of v4.5.5-eval2.5 (78,733,223 nodes); the 3 libraries: 204 API checks, 0 failures. No build folder in them.
- Speed (CPU cycles, 12 pairs in alternating order, against v4.5.5-eval2.5): 0.995 to 1.002. The first build of `wEdax-x86-sse.exe` gave 1.0025 (median 1.0009), so it was built again (0.9998); the source of eval2.5 built again gives 1.0006: the speed of a PGO build changes by a few tenths of a percent from a build to the next.
- Speed with 32 threads (2026-10-19, the released programs, ratio of the times to v4.5.5-eval2.5, mean of 6 alternating rounds): `wEdax-x86-64-v4.exe` suite F 1.004, `book learn` 1.003, `book fill 2` 0.990, `book fill2 2` 0.992, `book leaf expand` 1.001, `book fill2 2 5 5` 0.986, `book import` 0.989 (each within the standard deviation or faster). **`wEdax-x86-sse.exe` tends to be slower**: `book learn` 1.007 and `book leaf expand` 1.013 (5 of the 6 rounds slower each), the other commands 0.997 to 1.007; one-thread `book leaf expand` (one logical CPU, CPU cycles, 12 pairs) 1.058 (all 12 slower; the same number of positions). Presumably the difference of the PGO builds (not checked). The same peak memory (±1 MiB; also in two one-thread test suites of book commands).
- Size: -1,024 to +512 bytes.

## v4.5.5-eval2.5 (with the changes of v4.5.5-nikque.16 and 17)

v4.5.5-eval2.4 now holds the changes of v4.5.5-nikque.16 and 17. **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file).

Changes taken in:

- nikque.16: the fixes of the second cross-check and others (the nikque.16 entry below).
- nikque.17: `book-seed` and `book-reproducible` (the nikque.17 entry below; the default behaviour is unchanged).

Checks (2026-10-16):

- The 5 Windows release executables: one-thread results and node counts of fforum-20-39 equal to eval2.4. 7 Cassio cases; the 3 DLLs pass 204 API checks, 0 failures.
- The seven jobs of the release CI pass.

See the [English README](README-NIKQUE.en.md) and the [Japanese README](README-NIKQUE.ja.md).

## v4.5.5-eval2.4 (with the changes of v4.5.5-nikque.15)

v4.5.5-eval2.3 now holds the changes of v4.5.5-nikque.15 (the fixes of the defects found by a cross-check, and the points of speed and memory), and the same two fixes are made in the evaluation function file of this series (the check of the header of the evaluation file, the new `eval-file` of libedax initialized again). **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file). The checks before and after publication are listed below. See the [English README](README-NIKQUE.en.md) and the [Japanese README](README-NIKQUE.ja.md).


- **Checks (2026-10-15)**: before publication, `-solve` matched eval2.3 in results and node counts (Windows 3 executables, Linux 4, macOS); 204 API checks, 0 failures (Windows 3 DLLs, Linux 3 libraries, macOS arm64). After publication, reinitializing the same eval2 DLL with the original evaluation file, a zero-weight copy and the original file changed the f5f4 depth-1 score −1→0→−1.
- Book code is shared with nikque.15; the tests in its section were run on that source. No separate complete book regression was added for eval2. This version's speed, strength and real-book behavior remain unmeasured. Tags, release assets and evaluation data are unchanged.

## v4.5.5-eval2.3 (with the changes of v4.5.5-nikque.14)

v4.5.5-eval2.2 now holds the changes of v4.5.5-nikque.14 (`book fill2`, `book leaf expand`, the range of `book fill` and its speed-up, the new name `book leaf recalculate`, the new libedax functions). **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (the same file). This series has no new change of its own. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

- The search results are those of v4.5.5-eval2.2 (one-thread `-solve`, 39 positions: same depth, score, node count and principal variation as the distribution program). 204 API checks, 0 failures. No complete test set was run for this series alone.
- Not measured: the speed and the strength of this version.

## v4.5.5-eval2.2 (with the changes of v4.5.5-nikque.10 to 13)

v4.5.5-eval2.1 now holds all the changes of v4.5.5-nikque.10 to 13. **The evaluation function and `eval.dat` are those of v4.5.5-eval2.1** (`eval.dat` is the same file). This series has no new change of its own. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

- What was taken in: everything described under v4.5.5-nikque.13, 12, 11 and 10 below (the book bug fixes, `book leaf-recalculate`, the faster `book subtree` and `book prune`, the change of `book-expand-tasks = auto`, the new libedax functions, ...). The source differs from v4.5.5-nikque.13 by about 40 lines in the four files of the evaluation function.
- The search results are those of v4.5.5-eval2.1 (one thread, `-solve` on 69 positions: same depth, score, node count and principal variation as the released v4.5.5-eval2.1 program; checked with a test build). With the upstream `eval.dat`, the results and the node counts are those of v4.5.5-nikque.13.
- After a change of `eval.dat`, the scores of a book can be computed again with the `book leaf-recalculate` commands (on a small book, 915 of the 1,437 leaves that came from the upstream `eval.dat` changed, and running the command with the upstream `eval.dat` gave back the first book).
- Not measured: the speed and the strength of this version (the numbers of v4.5.5-eval2.1 come from the source of v4.5.5-nikque.8 and 9; the search results and the node counts are the same, but the times were not measured again).

## v4.5.5-eval2.1 (a new series of the evaluation function)

**A separate series with a different evaluation function (`eval.dat`).** It is the source of v4.5.5-nikque.9 plus the change of the evaluation function, and nothing else. It is published from the branch `eval2`; the default branch and the latest release remain v4.5.5-nikque.9. Scores and search results change. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

Changes:

- **The mobility of both sides** is added to the evaluation function (the 46 patterns are kept). All the weights were trained again, starting from the upstream weights.
- `eval.dat` (version 3.3.0, 13,960,248 bytes): the previous content followed by the mobility tables. The source change is about 40 lines in the four files of the evaluation function.
- **`eval.dat` and the executable (or library) go together.** Do not use the new `eval.dat` with an executable of v4.5.5-nikque.9 or older (the tables are not read and the program is weaker). The upstream `eval.dat` with the executables of this version gives the same results and node counts as v4.5.5-nikque.9 (0.98 to 1.013 times its time).
- The book file format is the same. The scores change: a book that goes on learning holds old and new scores.
- The settings, the commands, the api of libedax and the peak memory are the same as in v4.5.5-nikque.9.

Strength (matches against the upstream `eval.dat`: same executable, same level, 1 thread, about 2200 games each, 95% confidence intervals):

- Level 6: +22.1 [+8.5, +35.7]; level 10: +18.8 [+6.1, +31.5]; level 18: +17.0 [+6.6, +27.5] (+20.0 [+9.5, +30.5] from other start positions); level 21: +17.4 [+7.9, +26.8].
- Error of the level 18 scores against the exact scores (2850 positions): mean 1.089 → 1.067 discs.
- Not measured: matches at level 24 or more, with several threads, or against other programs.

Speed (release executables: time of this version with the new `eval.dat`, divided by the time of the v4.5.5-nikque.9 release executable with the upstream `eval.dat`; less than 1 is faster):

| Executable (1 thread) | Level 10 | Level 18 | Level 21 | Exact (fforum 20-39) |
|---|---|---|---|---|
| AVX-512 (`wEdax-x86-64-v4.exe`) | **1.055** | 0.945 | 0.877 | **1.026** |
| AVX2 (`wEdax-x86-64-v3.exe`) | **1.045** | 0.943 | 0.878 | **1.036** |
| Baseline 64-bit (`wEdax-x86-64.exe`) | **1.135** | 0.994 | 0.916 | **1.029** |
| 32-bit SSE2 (`wEdax-x86-sse.exe`) | **1.204** | **1.037** | 0.949 | 0.97 (±0.05) |
| 32-bit (`wEdax-x86.exe`) | **1.239** | **1.070** | 0.973 | **1.034** |

- Other conditions with the AVX-512 build: level 18 with 8 and 32 threads 0.977 and 0.958; level 21 with 8 and 32 threads 0.907 and 0.931; level 24 with 1 and 32 threads 0.847 and 0.902.
- The node counts are 0.89 times at level 18, 0.84 at level 21 and 0.80 at level 24. Each call of the evaluation function counts the legal moves, so the nodes per second go down (4 to 7% with the AVX-512 build, 12 to 20% with the 32-bit builds).

**Slower conditions** (against the release executables of v4.5.5-nikque.9):

- Shallow searches such as level 10: 4.5 to 5.5% longer with the AVX-512 and AVX2 builds, 13.5% with the baseline 64-bit build, 20 to 24% with the 32-bit builds.
- Exact solving: 3 to 4% longer with 1 thread (fforum 40-59: 279.6 s → 290.1 s), about 6% with 32 threads (22.5 s → 23.8 s); 3 to 9% more nodes. The scores are the same for every problem.
- Level 18 with the 32-bit builds: 4 to 7% longer.
- v4.5.5-nikque.9 is the faster one if you mostly solve endgames, play or learn large numbers of games at shallow levels, or use a 32-bit build.
- Not measured: the time of book learning, the speed of levels below 10.

Training data: the search scores of self-play games of Edax itself (level 8, about 840,000 games), the positions and scores of a book learned with this fork, and the training data published on the site of [Egaroucid](https://www.egaroucid.nyanyan.dev/). For Egaroucid, only the published data was used for training: its patterns and trained weights are not used. The training data is not in the package.

Checks: With the upstream `eval.dat`, the single-thread results and node counts of the 5 Windows and 4 Linux executables and the book regression tests (1 thread, 84 files) are those of v4.5.5-nikque.9. With the new `eval.dat`, the 5 Windows and 4 Linux executables give the same node counts, the exact scores are the same as with the upstream `eval.dat` for every problem, and the 191 api checks pass (3 Windows and 3 Linux libraries). The macOS, Android and Windows ARM64 builds were not run (the Android and Windows ARM64 builds were only built).
## v4.5.5-nikque.27

A book file that another program holds when Edax starts is no longer taken for a damaged one and replaced. Other bugs found in a review are fixed (the book files that could not be loaded, `book import`, `book merge`, the `export` of the `book deviate` family, libedax and others), and the code was rearranged without changing what it does.

**Changes**

- A book file that exists but cannot be opened at the start (another program has it open without sharing, there is no permission to read it, …): Edax waits about 2 seconds and tries again. If it still cannot open it, it starts with a new book as before, but **never saves to that file** (neither `book save` nor the save at exit) and makes no `.damaged` file (`Cannot open opening book …; it is not loaded, and no save replaces it`). Once the other program has closed it, `book load` loads it. Up to nikque.26 such a file was taken for a damaged one: a later save moved it to `.damaged` and replaced it with the new book.
- Each book file that could not be loaded keeps its mark until it is loaded or kept aside (before, the failure of another file moved the mark to it, and a save then replaced the first file without keeping it as `.damaged`). The same file given under a name written another way (`./`, `\` for `/`, another case on Windows, a full name) is found too.
- libedax: `edax_book_file_status(file)` (new) tells what became of a book file that was to be loaded: 0 it may be replaced, 1 it could not be read (damaged), 2 it could not be opened (it is never replaced). Called after the initialization, it lets a program stop instead of learning into an empty book.
- libedax: a book file of non-ASCII name (in a folder of Japanese name, for instance) that could not be opened at the start is no longer replaced at the end by a book of one position.
- libedax: `edax_book_deviate_export` numbers the positions of the current book for each export (after `edax_book_load` or `edax_book_merge`, lines could be left out without an error). An `edax_stop` that comes between two searches of `edax_hint` is kept. `edax_book_add_board` clears the failure mark of the last book function. `edax_book_new` and `book new` keep the depth between 1 and 61, as `book depth` does.
- `book import`: a line whose leaf score is out of -64 to 64 is skipped as a line that cannot be read (300 was read as 44).
- `book merge`: a position written in another orientation (by another tool) is added where it is looked for, and the moves to it are linked (before, no move led to it after the merge). A file that holds the same position in two orientations is refused (`duplicated position`), as it already was in the other order.
- The `export` of the `book deviate` family: a file name between double quotes may hold spaces; a name too long, a quote that is not closed and a word other than `export` after the numbers are errors, and the book is not expanded (before, a typo such as `exprot` was skipped and the book expanded, and a long name was cut). Above 254, the total loss gives the same warning from libedax as from the commands.
- `book moveinfo` without enough memory ends with `@error id=N memory=1` and `@end id=N error=1` (before, the lines of the moves it could not analyse were left out without an error). The result of `book reducecount` gives its memory to another analysis that needs it; `book reduce` then counts again, with the same result. A walk of more than 2^31 items stops with an error instead of following a wrong parent.
- A time written `5:` (the time of a game, the xboard level, the GGS clocks) is 5 minutes (it was 5 minutes 5 seconds).
- When the name of the folder of the executable is too long for the path of its `config.ini`, no `config.ini` is read, and the warning says so (before, the `config.ini` of the current folder was read, with a wrong warning).
- Upstream parts: the table and the statistics of `weval` (`histogram`) no longer divide by 0 (`nan`, `inf`) for a row, a column or a table of 0 or 1 position; the usage of `eval_builder` tells `show` as it is read; `time_left` of GTP tells a wrong color as the other commands do.
- Tests: `tests/libedax_test.c` has 279 checks (61 more, 28 of them on Windows only), `tests/book-analyze.c` 3 more tests, `tests/regression.c` new cases; a case of `tests/regression.c` whose file cannot be opened fails with the exit code 2 instead of crashing.
- The code of `book.c`, `book_analyze.c`, libedax, `play.c`, `options.c`, `base.c`, `util.c`, a few other files and the tests was rearranged (shared functions instead of code written several times), without changing what it does.
- Manual: 4.1, 6.6, 7.3, 8.4, 8.5, 12.2, 12.4 and 13.1.

**Compatibility**

- The search results, `eval.dat` and the book file format do not change.
- The answers differ from nikque.26 only in the cases above. The error messages of the book give a line of the source (`book.c : book_load : …`), which changed.
- libedax: when the book file of the settings could not be opened at the start, no save replaces it (`edax_book_save_checked` and `edax_book_keep_unread_file` give 0). A program that saves the book itself should look at `edax_book_file_status` after the initialization.

**Checked**: before and after the changes, on test books with 1 and 4 threads, the book commands (76 cases) write the same files and give the same answers, the analysis commands (20,046) give the same answers, and 25 cases of the other commands give the same output (but the time and the line numbers of `book.c`); the new checks of the bugs fail with the code before the fixes, but a few that cannot hit the bug on purpose (checked with test copies of the code). The 279 checks of the test of libedax and the unit tests of the analyses pass; the gcc build (WSL) gives the same warnings as before, and its libraries pass 251 checks (all but the checks for Windows only).

**Not checked**: the time and the memory on a real book.

## v4.5.5-nikque.26

`book deviate`, `book deviate2` and `book deviate3` can write the lines they walk to a text file without expanding the book (`export`).

**Changes**

- With `export <file> [leaf|ends|all]` after the numbers (for instance `book deviate2 2 4 export lines.txt ends`), the command writes the lines it walks from the current position and expands nothing: `leaf` (when left out) the positions whose leaf it would expand in its first round, `ends` the ends of the lines, `all` all the positions of the lines.
- One position a line, the moves from the start in small letters (the passes are not written). A position reached by several lines is written once, with the line of the fewest moves (`book deviate`) or of the smallest total loss (`book deviate2`, `book deviate3`).
- libedax: `edax_book_deviate_export`.
- The answer to a `stop id=N` with nothing to stop is `@cancel id=N state=none export=1` (the mark of the export). An earlier version does not read the words after `export` and expands the book: a user interface should look for this mark before sending one.
- Manual: 7.3 (the export) and 12.4 (the mark). `help book` has it too.

**Compatibility**

- The commands without `export` are the same as in nikque.25. The search results, `eval.dat` and the book file format do not change.
- The answer `@cancel id=N state=none` ends with `export=1`.

**Checked**: the lines written are compared with sets computed apart in Python (the positions with a leaf to expand, the ends, all the positions of the lines): on 41 positions of 3 test books, the 4,545 cases (3 commands, 5 ranges, 3 kinds) are all the same; every line can be played from the start, its moves follow the walk, and its total loss is the smallest. The 218 checks of the test of libedax pass.

**Not checked**: the time and the memory on a real book.

## v4.5.5-nikque.25

An umigame number marked `exact=0` is the same whatever the build (the C library).

- When terms (the candidates of the count) are dropped because there are more than 128 of them, the terms of the same size are put in a fixed order, so that the terms kept are the same with any build. Before, the sort (`qsort`) left the order of equal terms open, so that a number marked `exact=0` could differ between Windows and Linux.
- A number marked `exact=0` may differ from v4.5.5-nikque.24 (both are upper bounds; one of the 46,092 `@` lines of 2 test books in 5 conditions changed). The other answers are the same.
- Manual: 12.4 says so.

Checks:

- Test `umigame-order`: the numbers and the `exact` marks are the same with the terms in random orders before they are sorted (200 graphs of about 1,300 positions and the 1,744 graphs after their nodes, 3 orders; before the fix some numbers changed). gcc and MSVC give the same numbers in the test of dropped terms (39).
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the 14 tests of damaged books and wrong words pass; so do the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs of positions, the background thread, the lines of `book bestlines` and `book findline`).
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (77,639,567) and lines as v4.5.5-nikque.24; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. Suite F of `book-reproducible` gives the same books as v4.5.5-nikque.24. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 204 API checks, 0 failures. Android (NDK r27d): no warning. Release CI (run 40650319801): the Linux and macOS libraries pass 204 API checks with 0 failures, and fforum-1-19 on macOS gives the same node counts as before (x64 2,175,751, arm64 2,181,259). The Windows x86 and x64 programs and DLLs are the local PGO builds. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (only the order in which `book_analyze.c` drops the terms of an umigame number is changed). The node counts above check that the search is the same.
- Size (against v4.5.5-nikque.24): the 5 Windows programs +0 to +1,536 bytes, the 3 DLLs the same size. Built by the release workflow: the Linux and macOS executables and libraries the same size, Android executables +32 and +32 bytes and libraries +32 and +16 bytes, Windows ARM64 +512 bytes.
- The speed on a real book and the behaviour in the GUI were not checked.

## v4.5.5-nikque.24

The umigame numbers (`part=umi`) and the numbers of positions (`part=count`) of the candidate moves of the GUI, `book levels` and `book missing` are taken over from the answers of the positions before, so that the same counts are not made again. The answers are the same as in v4.5.5-nikque.23 (an umigame number marked `exact=0` when counted from its position alone may become the exact value kept from the position before).

- Umigame numbers: when the graph of the position after a move is counted, the values of the positions 1 and 2 moves further in it are kept (with `umi=loss`, the positions reached with a loss of 0; with `umi=range`, the positions with the same side to move as the position after the move, or all when `lo=-hi`; nothing from a graph whose terms were dropped). On the games of 3 test books, with their positions looked at from the first move on, the nodes of the graphs built went down by about 38% to 46% with `umi=best`, and by about 4% to 53% with `umi=loss x=2 y=4`.
- Numbers of positions and `book levels`: the answer of each position is kept until the book changes, and `book levels` does not walk the book when a position after a move already counted has become the current position.
- `book missing`: when the kept precision stages already tell that the range asked finds nothing, it answers 0 lines without walking (not with the defaults of the GUI, `base=deviate` and `x=2 y=4`).
- Manual: 12.4 describes the three changes above.

Checks:

- Tests (`tests/book-analyze.c`): the answers taken over were compared with the answers found from each position alone, for every move, with no difference (umigame numbers: 40,000 random graphs, 100 random books and 3 test books, 6 conditions, 3 orders of the positions; numbers of positions: 200 random books and 3 test books; `book missing`: 100 random books and 1 test book).
- The `@` lines of the same commands as v4.5.5-nikque.23 (2 test books, 5 conditions) are the same.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the 14 tests of damaged books and wrong words pass; so do the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs of positions, the background thread, the lines of `book bestlines` and `book findline`).
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (77,639,567) and lines as v4.5.5-nikque.23; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. Suite F of `book-reproducible` gives the same books as v4.5.5-nikque.23. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 204 API checks, 0 failures. Android (NDK r27d): no warning. Release CI (run 40629262755): the Linux and macOS libraries pass 204 API checks with 0 failures, and fforum-1-19 on macOS gives the same node counts as before (x64 2,175,751, arm64 2,181,259). The Windows x86 and x64 programs and DLLs are the local PGO builds. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (only the code of `book_analyze.c` that finds the umigame numbers and the numbers of positions of `book moveinfo`, `book levels` and `book missing` is changed). The node counts above check that the search is the same.
- Size (against v4.5.5-nikque.23): the 5 Windows programs +0 to +2,048 bytes, the 3 DLLs the same size. Built by the release workflow: Linux executables +0 to +4,096 bytes and libraries +4,096 bytes, macOS executables +0 and +4,096 bytes and library +0 bytes, Android executables +1,488 and +832 bytes and libraries +1,504 and +848 bytes, Windows ARM64 +512 bytes.
- The speed on a real book and the behaviour in the GUI were not checked.

## v4.5.5-nikque.23

The precision of the candidate moves of the GUI (`stage=` and `missing=` of `book moveinfo`) is taken over from the answers of the positions before and after, so that less is walked. The answers are the same as in v4.5.5-nikque.22.

- What the kept stage of the current position and the kept stages of the next positions of the position after a move already tell is not walked. When the current position is complete for a range, the position after a move of loss 0 is complete for that range too (with `base=deviate`, when the value of the position after the move is the opposite of the value of the current position). With `base=deviate2` and `deviate3`, the smallest loss to a leaf is kept for each position, built from the values of the next positions and passed on to them. Whether a line of best moves reaches a solved position is found from the answers of the next positions.
- A book command typed at the top level (`leaf expand 30 30`, `fill2 2`, …) adds `(book command: type "book leaf expand 30 30" or "b leaf expand 30 30")` to the warning. Names that are also top-level commands, settings or `base` commands (`new`, `load`, `save`, `play`, `info`, `check`, …) get no hint.
- Manual: every book command is written in the form `book …`, and the wording was reviewed in Japanese and English (12.4 and 13.2 describe the two changes above).

Checks:

- Tests (`tests/book-analyze.c`): the stages taken over were compared with the stages walked from each position alone, for every move, with no difference (200 random books and 2 test books, 3 bases, 3 orders of the positions). On a test book of about 410,000 positions, looked at in the order of the book, the walks of the ranges went down by about 14% with `deviate` and about 29% with `deviate2` and `deviate3`, and the walks of the best lines by about 99%.
- The answers of `book moveinfo` to the same commands as v4.5.5-nikque.22 (2 test books, each position of 2 games, 3 bases) are the same. The hint of the warning was checked by a test of 24 cases and with a file of commands given to the executable.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the 14 tests of damaged books and wrong words pass; so do the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs of positions, the background thread, the lines of `book bestlines` and `book findline`).
- Search: the 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (77,639,567) and lines as v4.5.5-nikque.22; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. Suite F of `book-reproducible` gives the same books as v4.5.5-nikque.22. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 204 API checks, 0 failures. Android (NDK r27d): no warning. Release CI (run 40423800206): the Linux and macOS libraries pass 204 API checks with 0 failures, and fforum-1-19 on macOS gives the same node counts as before (x64 2,175,751, arm64 2,181,259). The Windows x86 and x64 programs and DLLs are the local PGO builds. No program or library holds a folder of the build machine.
- The warning of `book_analyze.c` in the gcc 11.4 `x86-64-v4` build (a write that might go beyond an array, a false alarm: the number of ranges is at most 8 when the command is read) is gone with one line that checks the number of the range (it works the same).
- The search, the evaluation, the book learning and the file format are not changed (the code changed finds the precision stages of `book moveinfo`, and writes the warning of an unknown command). The node counts above check that the search is the same.
- Size (against v4.5.5-nikque.22): the 5 Windows programs +2,560 to +3,072 bytes, the 3 DLLs +512 bytes. Built by the release workflow: Linux executables +12,288 to +16,384 bytes and libraries +8,192 bytes, macOS executables +4,096 and +16,528 bytes and library +0 bytes, Android executables +2,536 and +4,368 bytes and libraries +2,368 and +4,352 bytes, Windows ARM64 +4,608 bytes.
- The speed on a real book and the behaviour in the GUI were not checked.

## v4.5.5-nikque.22

`book reduce`, which makes the book lighter, and `book reducecount`, which counts first, take less time and memory with large books. **The positions kept and what each of them holds (values, links, leaves...) are those of v4.5.5-nikque.21.** The search, `eval.dat` and the book file format are not changed.

- `book reducecount`: a position is found from its number with a table of every 64 numbers, which narrows the search (new setting `book-reduce-index`, `table` by default; `binary`: the binary search of nikque.21; the table takes about 1/16 byte per position). With a real book of 29 GB (about 700 million positions; 331.7 million kept by 2 4 from the initial position), 757 to 857 s became 354 to 437 s with 4 threads, and 462 s became 237 s with 8 threads (see the checks).
- `book reduce`: after `book reducecount` from the same position with the same X Y, the book not changed meanwhile, it uses the positions kept and the values found by the count, without computing the values again nor walking (new setting `book-reduce-reuse`, `on` by default): a program that counts and asks before `book reduce`, as the GUI does, no longer does the same work twice. What was counted is kept until the next `book reducecount` or `book reduce`, or until a command that may change the book (a `book` command...); it takes memory meanwhile (with threads, 2 bytes per position of the book).
- `book reduce`: after most positions were removed, the book gets as many buckets (where the positions are held) as a book of its size gets when it is loaded, and the arrays no longer used are given back (new setting `book-reduce-shrink`, `on` by default). The array of the buckets takes about 1 byte per position before the cut (about 1 GB for 700 million positions) and was kept until the engine closed. With other buckets, the positions are saved in another order (the same positions; loaded and saved again, the order is the same); `off` saves in the order of nikque.21.
- `book reducecount` with threads: the lists of positions found by the threads go to the lists of the groups without being copied, and the lists done with and the room left in them are given back.
- Added as a setting: `book-reduce-walk` (`loss`: walk by increasing accumulated loss, the default; `group`: walk in the order of the groups: the children are always in later groups, so the smallest loss of each position is known when its group comes; no lists by loss). With that book `group` was 3 to 9% slower with about the same memory, so `loss` stays the default.
- The settings are given in `config.ini` or on the command line (`-book-reduce-index binary`...), and once started with a command (`book-reduce-index binary`...).

Checks:

- The tests of `book reduce` and `book reducecount` (4 small books made for the tests, compared with a computation written apart; the tests of nikque.21): all the same in 546 cases, with 4 threads and 1 thread, with and without `book reducecount` before `book reduce`, with both values of `book-reduce-index` and of `book-reduce-walk`, and with a test build that takes the parallel way for every group. With the count first, that its result was used was checked too.
- The books saved after the same `book reduce` commands as for v4.5.5-nikque.20, with the executables of v4.5.5-nikque.20 and of this version, with and without the count first: the same byte for byte in 54 cases (but for the save date). With a test build with fewer buckets at least, so that `book-reduce-shrink` works on small books: the same positions, sorted, in 54 cases.
- The tests of damaged books and wrong words (14 cases) all pass.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the tests of damaged books and wrong words (14 cases) all pass; the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs, the background thread, the lines of `book bestlines` and `book findline`) find no error.
- Search: the 5 Windows release executables (PGO) solve fforum-20-39 with one thread with the same results, node counts (77,639,567) and principal variations as v4.5.5-nikque.21. The 7 Cassio cases pass. The 3 DLLs pass 204 API checks, 0 failures. The books of suite F of `book-reproducible` are the same as with v4.5.5-nikque.21. The 4 Linux builds (WSL, gcc 11.4, built as the release workflow does) give the same rows, and the 3 libraries pass 204 API checks, 0 failures. Android (NDK r27d): no warning. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (the code changed runs only when `book reduce` or `book reducecount` is typed, or reads their settings); the node counts above show that the search is the same.
- Size (against v4.5.5-nikque.21): the 5 Windows executables +4,096 to +4,608 bytes, the 3 DLLs +1,024 to +1,536 bytes. Built by the release workflow: Linux executables +4,096 to +12,288 bytes and libraries +8,224 to +12,320 bytes, macOS executables +0 and +8,200 bytes and library +32,960 bytes, Android executables +3,560 and +6,104 bytes and libraries +3,640 and +6,264 bytes, Windows ARM64 +5,632 bytes.
- Release workflow (run 40014088094): the API checks of the Linux and macOS libraries, 204 checks, 0 failures; fforum-1-19 on macOS with the same node counts as before (x64 2,175,751, arm64 2,181,259). The Windows x86 and x64 executables and DLLs are the local PGO builds.
- Speed (the real book of 29 GB, read only; `book reducecount` from the initial position with 2 4, a test build without PGO, 8 logical CPUs): the numbers above. Measured twice; the first time, 12 to 20% slower, probably with other work at the same time, gave the same order and ratios. The memory added while counting: about 8.6 to 8.9 GB with 4 threads, about 10.4 GB with 8 (about the same for every setting). The speed and memory of `book reduce` itself were not measured (the real book is not changed).

## v4.5.5-nikque.21

The way `book reduce`, which makes the book lighter, and `book reducecount`, which counts first, do their work is changed, and the errors found by the cross-check before the release (some of them in v4.5.5-nikque.20 too) are fixed. **With a sound book, the positions kept and the book saved after `book reduce` are those of v4.5.5-nikque.20** (the same byte for byte, but for the save date).

- `book reduce`: the positions not kept are removed in one pass over each bucket of the book (where the positions are held). Before, the rest of the bucket was moved for each position removed: when most positions are removed, the moves grew with the size of the buckets (8 to 16 positions on average).
- `book reduce`: its walk only marks the positions kept. Before, it also made the list of the places of the positions walked (8 bytes a position: a list for each thread, and the list made of them), as `book deviate3` does; `book reduce` does not use that list. After the command, the memory of the list left by an earlier command is given back too.
- `book reducecount` runs with the n-tasks threads (one thread before): the values are computed again group after group, the positions grouped by empties from the group with the fewest, and the walk goes by increasing accumulated loss; in both, the positions of the same group are shared by the threads (the results are those of one thread). With threads, its main arrays take 2 bytes per position of the book (the marks and the values) and 4 bytes per position reached from the root (the numbers by group). It also uses lists of work (copies for each thread, and the room left in them): these are not all its memory, nor a limit. With one thread it walks as before, an item of its queue taking 4 bytes (the number of the position) instead of 16 (its place and number).
- `book reducecount`: with a damaged book (a link to a square already taken, a link back to the same position), it does not count and answers `@error id=N damaged=1` and `@end id=N error=1`. The version before the release read out of an array with threads and ended abnormally, and v4.5.5-nikque.20 did not end with a link back to the same position (it stopped with `stop id=N`). What `book reduce` does is not changed.
- `book reduce X Y` runs only when each of the two numbers is a whole word, with nothing after them. v4.5.5-nikque.20 removed the positions of `book reduce 0 0` with `book reduce 0 0x`, `book reduce 0 0 junk` or `book reduce 0 0 1` too; now a warning is shown and the book is not changed.
- The precision stages, the other analysis commands, the search, `eval.dat` and the book file format are not changed.
- A correction of the records: "the values of the positions kept do not change" in the v4.5.5-nikque.20 section compares them with the values after the computation that `book reduce` does first (when the values of the book read are not consistent, that computation changes them, as with `book deviate3`).

Checks:

- The tests of `book reduce` and `book reducecount` (4 small books made for the tests, compared with a computation written apart; the tests of v4.5.5-nikque.20): all the same in 546 cases, with 4 threads and with 1 thread (and with 4 threads in a test build that takes the parallel way for every group). The 546 cases are the counts, the books saved after the cuts, the tests of the words, the stops and others in all. The leaves are compared as the positions that `book deviate3` selects first from the books before and after the cut, computed apart: `book deviate3` itself was not run to its end for the comparison.
- The books saved after the same `book reduce` commands as for v4.5.5-nikque.20, with the executables of v4.5.5-nikque.20 and of this version: the same byte for byte in 54 cases (but for the save date).
- Tests of two damaged books (of 2 positions and of 1 position) and of `book reduce` with wrong words were added (14 cases: 8 fail with the executable before the fixes, all pass with this version, with 1 thread and with 4 threads).
- The speed and the memory were not measured (other programs used the CPU during the tests): it cannot be said that the commands as a whole are faster or take less memory than before. What follows from the way the work is done is only that the moves to fill the gaps when positions are removed, and the list of the walk of `book reduce`, are gone.
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests (500 cases on 2 small books) and the tests of damaged books and wrong words (14 cases) all pass; the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs, the background thread, the lines of `book bestlines` and `book findline`) find no error.
- Search: the 5 Windows release executables (PGO) solve fforum-20-39 with one thread with the same results, node counts (77,639,567) and principal variations as v4.5.5-nikque.20. The 7 Cassio cases pass. The 3 DLLs pass 204 API checks, 0 failures. The books of suite F of `book-reproducible` are the same as with v4.5.5-nikque.20. The 4 Linux builds (WSL, gcc 11.4, built as the release workflow does) give the same rows, and the 3 libraries pass 204 API checks, 0 failures. Android (NDK r27d): no warning. No program or library holds a folder of the build machine.
- The search, the evaluation, the book learning and the file format are not changed (the code changed runs only when `book reduce` or `book reducecount` is typed); the node counts above show that the search is the same.
- Size (against v4.5.5-nikque.20): the 5 Windows executables +4,096 to +5,632 bytes, the 3 DLLs the same size. Built by the release workflow: Linux executables +4,096 to +8,192 bytes and libraries +8,192 bytes, macOS executables +12,296 and +16,512 bytes and library +16 bytes, Android executables +4,112 and +7,104 bytes and libraries +4,144 and +7,120 bytes, Windows ARM64 +6,144 bytes.
- Release workflow (run 39949381811): the API checks of the Linux and macOS libraries, 204 checks, 0 failures; fforum-1-19 on macOS with the same node counts as before (x64 2,175,751, arm64 2,181,259). The Windows x86 and x64 executables and DLLs are the local PGO builds.
- Not checked with the 29 GB real book.

## v4.5.5-nikque.20

A command that makes the book lighter, `book reduce`, and `book reducecount`, which counts before removing. **The search, `eval.dat`, the book file format and the results are the same as v4.5.5-nikque.19.**

| Command | What it does |
|---|---|
| `book reduce X Y` | Keeps only the positions that `book deviate3 X Y` walks from the current position and removes the others (usually typed at the initial position). A move to a removed position may become a leaf (as with `book prune`) |
| `book reducecount id=N x=X y=Y` | The number of positions that `book reduce X Y` would keep and remove (counted in a background thread; the book is not changed; the answer is `@end id=N kept=… removed=… positions=…`) |

- What is kept: the current position, the positions reached from it by moves that lose at most X discs each with at most Y discs lost in all (the range that `book deviate3 X Y` walks when it looks for the positions to expand; a position reached by several ways counts with the smallest sum of losses), and the positions under the depth of the book and at the end of the game that a walked position reaches by such a move.
- `book reduce` first computes again the values after the current position (as `book deviate3`). `book reducecount` does the same computation without changing the book before it counts, so the numbers are those of `book reduce`.
- The values of the positions kept do not change, and `book deviate3 X Y` from the same position afterwards expands the same leaves as before.
- X is 0 to 129, Y is 0 to 254. Without two numbers, with a number out of range, when the current position is not in the book or is two or more moves beyond the depth of the book, a warning is shown and the book is not changed.
- As with `book subtree` and `book prune`, a book cut down is saved to the file of `book-file` when Edax is then ended.
- See the [user manual 8.4](manual/en/08-book-maintenance.md) and [12.4](manual/en/12-integration.md).

Behaviour changes:

- `help book` shows the 2 commands. No other command changed.

Checks:

- On 4 small books made for the tests (about 1,500 to 410,000 positions, with many transpositions and passes), compared with a computation written apart (Python; it reads the book file itself and walks as `book deviate3` does, after computing the values again): the numbers kept and removed by `book reducecount`; the positions of the book saved after `book reduce`, the value, level, links and leaf of each of them; the positions whose leaf `book deviate3 X Y` expands afterwards. All the same in 546 cases. Missing numbers, numbers out of range, a position out of the book, a position beyond the depth and `stop id=N` were checked too.
- With v4.5.5-nikque.19, from before the change, the same tests all fail (unknown commands).
- With the released `wEdax-x86-64-v3.exe`: the `book reduce` tests above (500 cases on 2 small books) all agree; the earlier tests of the analysis commands (3 small books, the real `book deviate` family, 40,000 random graphs, the background thread, the lines of `book bestlines` and `book findline`) find no error.
- Search: the 5 Windows release executables (PGO) solve fforum-20-39 with one thread with the same results, node counts (77,639,567) and principal variations as v4.5.5-nikque.19. The 7 Cassio cases pass. The 3 DLLs pass 204 API checks, 0 failures. The books of suite F of `book-reproducible` are the same as with v4.5.5-nikque.19. The 4 Linux builds (WSL, gcc 11.4, built as the release workflow does) give the same rows, and the 3 libraries pass 204 API checks, 0 failures. Android (NDK r27d): no warning. No program or library holds a folder of the build machine.
- Speed: the search, the evaluation, the book learning and the file format are not changed (the code added runs only when a new command is typed); the node counts above show that the search is the same. The speed of the new commands was not measured.
- Size (against v4.5.5-nikque.19): the 5 Windows executables +3,584 to +5,632 bytes, the 3 DLLs the same size. Built by the release workflow: Linux executables +8,192 to +12,288 bytes and libraries +4,096 to +8,192 bytes, macOS executables +16 and +12,288 bytes and library +32,944 bytes, Android executables +3,120 and +7,152 bytes and libraries +3,216 and +7,200 bytes, Windows ARM64 +6,144 bytes.
- Release workflow (run 39887011040): the API checks of the Linux and macOS libraries, 204 checks, 0 failures; fforum-1-19 on macOS with the same node counts as before (x64 2,175,751, arm64 2,181,259). The Windows x86 and x64 executables and DLLs are the local PGO builds.
- Not checked with the 29 GB real book.

## v4.5.5-nikque.19

Book analysis commands for a GUI program. **The search, `eval.dat`, the book file format and the results are the same as v4.5.5-nikque.18.**

New commands (each runs in a background thread and only reads the book; the answers are lines that start with `@`, each written whole up to its end at once):

| Command | Answer |
|---|---|
| `book moveinfo id=N` | For every legal move: the book value and level, the precision stage (0 to 7), the leaves missing for the next stage, the umigame numbers, the book positions reached after the move |
| `book missing id=N` | The lines to the leaves missing for the next stage |
| `book levels id=N` | The positions after the current position, per level (`scope=all`: the whole book) |
| `book bestlines id=N` | The number of lines where both sides play best moves only (or moves losing at most `loss=` discs); with `file=`, the moves to their ends are written to a file |
| `book findline id=N target=position` | The lines from the current position to that position through book positions only, in the order of the sum of the changes of the book value (seen by black), the smallest first: `n=` lines (1 by default) |
| `stop id=N` | Stop the analysis N only (the other analyses and the commands waiting are kept) |

- Precision stage: 3 to 7 mean that `book deviate 1 1` to `book deviate 5 5` from the position after the move would add nothing; 0: not in the book; 1: the lines of best moves do not reach a solved position; 2: the range of stage 3 is not complete. `base=deviate2`, `base=deviate3` and `stages=` change the reference.
- Umigame numbers: the smallest number of line ends to learn to know every line of the condition after the move (by default, the best moves of both sides), for black and for white. A position reached by different lines is counted once. `umi=loss` and `umi=range` can be used too (with a wide range, a number that may not be the smallest gets `exact=0`).
- During an analysis, Edax still reads `hint`, the moves and the other commands. Before a command that may change the book (`book store`, …), the analyses are stopped.
- Details: [user manual 12.4](manual/en/12-integration.md).

What changes:

- `stop` takes `id=N`. A `stop` without a number works as before (stop thinking, drop the commands waiting).
- The lines of the standard output (the prompt, the moves of a game, the lines of the book moves) are written whole, so that no analysis line comes in their middle.
- `help book` lists the 5 commands.
- The words of an analysis command are cut at spaces; a value between `"…"` is one value, with its spaces (`file="C:\a b\lines.txt"`). A number `id=` that is not an int is answered by `@error word=id` alone, and nothing is done. Written while another output (a warning, …) is half written, an analysis line may come in the middle of that line (a GUI reads the `@…` in the middle of a line; [user manual 12.4](manual/en/12-integration.md)).

Checks:

- On 3 small books made for the tests (about 1,400 to 410,000 positions, with many transpositions and passes), the answers were compared with computations written apart (in Python, reading the book file itself): the precision stages, the missing leaves, the values, the numbers of positions and the umigame numbers (against the smallest over every choice of moves) agree for 4,924 moves × 3 conditions; the lines to the missing leaves for 1,528 cases; the best lines for 608 cases (the 5,546 lines written were played again from the start).
- The precision stages were also checked by running the real `book deviate`, `deviate2` and `deviate3` 164 times (nothing is added within the range of stage k; something is added within the range of stage k+1).
- Lines to a position (`book findline`): 6,576 cases on 3 test books agree with a computation written apart (the n smallest costs and the number of lines); each line answered was played again (legal, every position in the book, the target reached, the same cost).
- Umigame numbers: 40,000 random graphs of positions (31,338 with shared positions) agree with the smallest over every choice of moves.
- The background thread: stopping (running, waiting, unknown number), the stop before a command that changes the book, no line lost while `hint` runs at the same time, `quit` during an analysis.
- Search: 17 positions with 1 thread, level 14 and no book give the same depths, scores, node counts (7,805,061 in all) and principal variations as `wEdax-x86-64-v3.exe` of v4.5.5-nikque.18. The 5 Windows release programs (PGO) solve fforum-20-39 with 1 thread with the same results, node counts (77,639,567) and principal variations as v4.5.5-nikque.18; the 7 Cassio cases pass. The 3 DLLs: 204 API checks, 0 failures. The books of suite F of `book-reproducible` are those of v4.5.5-nikque.18. Linux (WSL, gcc 11.4, built as the release workflow does): the 4 programs give the same rows, the 3 libraries 204 API checks, 0 failures. Android (NDK r27d): no warning. No program or library holds a folder of the build machine.
- Speed: the search, the evaluation, the book learning and the file format are unchanged. What the usual paths run in addition is a lock when a line is written, a check at the start of a book command (once per command) and the reading of the `stop` lines. The node counts above show that the search is the same.
- Speed of the new commands (a test book of 19.1 million positions, 4 threads): the precision stages and umigame numbers (best moves) of every move take 0.02 s or less even from the start; the number of positions from the start 2.3 s; `book bestlines loss=4` 15.5 s (9.81 million positions). The analyses take at most about 86 MB more memory (about 7 % of the book).
- Size (against v4.5.5-nikque.18): the 5 Windows programs +40,448 to +41,472 bytes (the analysis code); the 3 DLLs the same size (the unused code is dropped by the linker). Built by the release workflow: Linux programs +73,728 to +90,112 bytes and libraries +73,760 to +86,048 bytes, macOS programs +66,176 and +73,856 bytes and library +99,200 bytes, Android programs +31,544 and +52,152 bytes and libraries +31,968 and +53,000 bytes, Windows ARM64 +48,640 bytes.
- Release workflow (run 39501599439): the API checks of the Linux and macOS libraries, 204, 0 failures; fforum-1-19 on macOS with the same node counts as before (x64 2,175,751, arm64 2,181,259). The Windows x86 and x64 programs and DLLs are the local PGO builds.
- Not checked with the 29 GB real book.

## v4.5.5-nikque.18

The programs no longer hold the folder where they were built. **The search, `eval.dat`, the book file format and the results are the same as v4.5.5-nikque.17.**

What changes:

- The Windows programs and libraries held the full path of the source files on the build machine (`__FILE__`, for the error messages). They now hold only the file name, as the Linux, macOS and Android programs already did: an error message shows `book.c` instead of the build folder and `src\book.c`.
- `tests/check-build-paths.py` fails on a program that holds such a path. The release binaries workflow runs it on the programs each job builds.
- The documents no longer name folders of the work machine, nor say what was asked or allowed.
- The earlier releases were corrected in the same way: the build folders in their Windows programs (the file names are kept, nothing else changes) and the folders of the work machine in their documents. Their ZIP files and `SHA256SUMS` were replaced.
- edax_runner 5.3.0+nikque.10 (separate release): the libraries of this version. A `book.dat` that could not be read is now kept as `book.dat.damaged` (with `edax_book_keep_unread_file`), and a second edax_runner started in the same folder stops.

Checks (one logical CPU):

- fforum-20-39 with 1 thread: the 5 Windows programs give the same depths, moves, scores, node counts (77,639,567) and principal variations as those of v4.5.5-nikque.17. Cassio: 7 cases. The 3 DLLs: 204 API checks, 0 failures. `book-reproducible`: the books of suite F are those of v4.5.5-nikque.17.
- Linux (WSL, gcc 11.4, built as the release binaries workflow does): the 4 programs give the same rows as the Windows programs of v4.5.5-nikque.17 (77,639,567 nodes); the 3 libraries: 204 API checks, 0 failures. No build folder in them, nor in the Android programs (NDK r27d).
- Speed (CPU cycles, 12 pairs in alternating order, against v4.5.5-nikque.17): 0.976 to 1.000.
- Speed with 32 threads (2026-10-19, the released `wEdax-x86-64-v4.exe`, ratio of the times to v4.5.5-nikque.17, mean of 6 alternating rounds): suite F (the `book deviate` family, level 21) 0.997, `book learn` (30 games, level 18) 1.003, `book fill 2` 1.005, `book fill2 2` 0.987, `book leaf expand` 0.998, `book fill2 2 5 5` 0.993, `book import` (a text book of 4 million positions) 0.988: each within the standard deviation (0.7 to 3.4 %) or faster. The same peak memory (±1 MiB; also in three one-thread test suites of book commands).
- Size: -3,072 to +512 bytes. The strings of the error messages are about 800 bytes shorter; the code of a PGO build changes by a few hundred bytes from a build to the next (the same source built twice: -512 to 0 bytes).

## v4.5.5-nikque.17

Two new settings make a book the same from a run to the next. **The default behaviour (without the settings) gives the same books, speed and memory as v4.5.5-nikque.16.** `eval.dat`, the book file format and the search are unchanged.

New settings:

- `book-seed` (0 to 2^64 - 1, default `auto`, the clock): the seed of the random choice among book moves of equal score. With a number, `book learn` learns the same games from a run to the next.
- `book-reproducible` (default `off`): with `on`, every search of the book commands has one thread, and the results of the positions expanded at the same time are put into the book in the order they were chosen (an expansion whose links changed is searched again). The `book deviate` family, `enhance` and `fill` then give the book of `n-tasks 1`, whatever the number of threads.

What changes:

- `book learn` with several games at the same time seeds the random choice of book moves for each game.
- An error of the user manual (7.6) is corrected.

Speed and memory (`book-reproducible = on`):

- 32 threads take 0.84 to 1.20 times the time depending on the case, and 7% to 82% more peak memory.

Checks:

- In the 14 book suites of the previous comparison, every file is the same except the save date, on one logical CPU and on 32 cores.

See the [English README](README-NIKQUE.en.md), the [Japanese README](README-NIKQUE.ja.md) and the [Japanese validation report](manual/ja/validation-nikque17.md).

## v4.5.5-nikque.16

Fixes of defects found by a second cross-check of the source after v4.5.5-nikque.15 was published (most of them from upstream). `eval.dat`, the book file format and the search results do not change.

Bug fixes:

- The choice of the hash table locks.
- The last game of a game file could be lost.
- A stop during `base correct` or `base complete` broke the game file.
- Damaged game files, Wthor files and unusable boards (FEN, setboard, libedax) were loaded.
- The sign of the score of a game of an odd number of moves.
- The ranges of `book stats` and `book depth`.
- The reading of times, coordinates and `mode`.
- Races between the input thread and the end.
- Defects of XBoard, Cassio and GGS.
- The flips of aarch64 builds with `MOVE_GENERATOR_NEON`.
- 32-bit and statistics builds; eval_builder and other tools.
- Additional fix (2026-10-16): Cassio did not exit on EOF after a final input line without a newline.
- Additional fix (2026-10-16): MSVC 19.44's 32-bit AVX2 build produced wrong scores and stack overflow when the CRC hash was inlined; inlining is disabled for this configuration.

Speed:

- `base unique`, `base save` and the recount of saturated positions are faster. `base unique` is approximately 9.8 times faster for the CLI process.

libedax:

- New function `edax_book_keep_unread_file` (it keeps a book that could not be read as `.damaged`).

Distribution:

- The Windows PGO builds (5 executables) and the 3 DLLs were rebuilt and checked.
- Update: Android was added after a one-line header correction. All seven CI jobs pass. See the [additional validation and corresponding source](manual/ja/android-nikque16.md). Initial failure logs are retained.

Checks:

- Normal-build regression and reproduction tests pass.
- The speed comparison is complete. Leaf expand was initially 2.10% slower, 0.94% on the additional ABBA.
- Strict byte equality and the observed multithreaded variation bounds did not pass in all conditions; the validation report records these differences.
- See the [Japanese validation report](manual/ja/validation-nikque16.md), including mismatches and procedure incidents.

See the [English README](README-NIKQUE.en.md) and the [Japanese README](README-NIKQUE.ja.md).

## v4.5.5-nikque.15

Fixes of defects found by another reading of the source (a cross-check) after v4.5.5-nikque.14 was published (some of them from upstream). `eval.dat`, the book file format and the search do not change.

Bug fixes:

- `book prune` and `book subtree` never ended after the `book import` of a text book with a board that is not unique.
- A damaged book file made Edax crash (`book load` and `book merge` no longer load it).
- The header of the evaluation file passed with one half right.
- A failed `book import` replaced the book with the part read.
- Each change of the hash table size leaked the locks.
- Removing links with exhausted memory removed all of them.
- libedax did not load another `eval-file`.

Speed and memory:

- The unused part of the pool is released on Linux and macOS too, and the places of the pool that learning no longer uses are released.
- The lists of the `book fill` commands take less sorting and memory.
- `book import` of a text book of 4 million positions: 9.7 s → 7.9 s.

What changes:

- A correct book gives the same book as v4.5.5-nikque.14 (the `book import` of a large text book changes the number of buckets).

Checks:

- **The fixed source was published after the builds and a start check only; the test set ran after the release (no problem; one repository test file fixed).**
- Additional checks (2026-10-15): recreated missing inputs; all 63 runs of the 21 omitted cases × 3 sanitizer settings completed normally with no detection.
- Checked preservation of the current book on import allocation failure, allocation-free link shrinking, evaluation-file reload, noncanonical binary-book normalization and prune completion, libedax base-command stop handling, and Linux pool release after prune and learning.
- The 2,432-byte ThreadSanitizer report already existed; race reports other than the fixed progress counters remain.
- The real book was not used.

Conditions and limits are in the [English README](README-NIKQUE.en.md) and the [Japanese README](README-NIKQUE.ja.md).

## v4.5.5-nikque.14

New commands fill the gaps of a book and expand the leaves that are better than every link. `eval.dat`, the book file format and the search are unchanged.

New commands:

- `book fill2` fills the gaps after the leaves.
- `book leaf expand` expands the leaves that are better than every link.
- `book fill`, `fill2` and `leaf expand` take the same range as `book deviate3` (`book fill 2 5 5`).
- Every round of these three commands first adds the missing links (moves that lead to a position of the book but are not links: in every position for `fill` and `fill2`, in the positions whose leaf leads to a position of the book for `leaf expand`).

Speed:

- `book fill` uses several threads, as `book deviate` does (the book it makes changes; `book fill 1` is unchanged).

Renamed:

- `book leaf-recalculate` is renamed `book leaf recalculate` (the names with a hyphen no longer work).

libedax:

- Five new functions.

What changes:

- The books made by `book deviate`, `deviate2`, `deviate3`, by learning games, by `book fix`, the negamax and the commands that cut a book are the same as with v4.5.5-nikque.13.

See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

## v4.5.5-nikque.13

The changes made after v4.5.5-nikque.9 (nikque.10 to 12) were audited and the bugs that were found are fixed (some come from upstream). One setting is new. `eval.dat` and the book file format are unchanged. In the search code, one line changes (the fix of a bug in the search of a position without a move, a pass), and three assertions that only the development builds hold; the test that tells whether a move can be played (used when a game file is loaded and when the line of play of a search is read back) has one more condition. The search results do not change. The books made by `book deviate`, `deviate2`, `deviate3`, by learning games, by `book fix`, the negamax and the commands that cut a book are the same as with v4.5.5-nikque.12 (except in some cases with a small `hash-table-size`). See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

A user manual (English and Japanese, 16 pages each) is in the folder `manual` ([English](manual/en/README.md), [Japanese](manual/ja/README.md)); it is in the ZIP too.

Bug fixes:

- `book correct`, `book deepen`: the leaf of a position without move and without link (the end of a game, a pass whose next position is not in the book) was erased, which broke the scores of the book (from upstream; the concurrent search of v4.5.5-nikque.11 had the same form). Such a position is now searched again. A book damaged by an earlier version is repaired by the `book correct` of this version (checked on test books). The real book of 661.62 million positions has 397 such positions (counted only).
- `book leaf-recalculate`: the leaf of a pass position was not searched again. It is now (35 positions in the real book of 661.62 million positions; tried at 4 of them: each leaf was searched again, with the same score).
- A line of more than 80 plies (moves + passes) was not learned ("illegal move") when several games are learned at the same time (`book-store-tasks` of 2 or more or `auto`, `edax_book_store_games`): left over from v4.5.5-nikque.10. Such a game also exists from the usual initial position (82 plies).
- The search of a position without a move (a pass) could crash, rarely (from upstream: when it is the first position that a search gets; reproduced with `-solve`). A one-line fix; the search results do not change.
- A game with a pass saved as SGF could not be loaded again (from upstream).
- A saved game (`.edx`) held memory that was never set (from upstream). It is the file that differs at each run of the book regression, called "a file that holds a date" so far.
- `book subtree` from a position deeper than the book depth emptied the book (from upstream). It now warns and does nothing.
- With a small `hash-table-size` (19 or less with a `level` of 18 or less), the rounds with many positions of `book-expand-tasks = auto` took more memory than v4.5.5-nikque.9 (8 threads, 19: 458 MB against 404 MB). The tables of the one-thread searches are now half the size (404 MB again in the same test; the smallest size, 10, cannot be halved). Nothing changes with the bundled settings (`level = 18`, `hash-table-size = auto`).
- `load` accepted a game file (`.ggf`, `.sgf`, `.pgn`, `.edx`) with a move that turns over no disc, and put the disc on the board without turning anything over (from upstream; `book store` on that board added impossible positions to the book). Such a game is no longer loaded (the board stays as it was).
- Leaving Edax right after `book new` replaced the file of `book-file` with the new empty book (from upstream). After `book new`, a save without a file name (when Edax ends, `book save` without a name) now keeps the previous file as `<book-file>.old` (a file with the initial position only is not kept; `book save <file>` with the name replaces the file as asked).
- `book save` without a file name failed and saved nothing (from upstream). It now saves to the file of `book-file`.
- `book export` then `book import` changed the depth of the book (from upstream: a book of depth 12 came back with depth 13). The exported file now ends with a line `% depth n`, and the import gives the book that depth (the earlier versions skip this line and read the file: checked with the build of v4.5.5-nikque.12).
- Three display faults (from upstream): the lines of `auto-store`, `auto-swap` and `auto-quit` in the output of `options`, the `-nan(ind)` in the summary of `analyze`, the totals of XBoard at the end.
- Leaving Edax after `book load` of another file and a change of the book, or after `book import`, replaced the file of `book-file` (from upstream). As after `book new`, the previous file is now kept as `<book-file>.old` (after loading a file named `book-file` plus an extension, `.dev2`, `.store`, ..., the book is the same book going on and the file is replaced as before).
- Seven faults of display and the like (from upstream): a `load` that fails tells why; a line of a `.txt` game file that is read only in part gives a warning; no `uncomplete game` warning for a PGN that is not finished; `book info` prints 10 positions of another level at most, and their number; no `New book ...` line when `book load` fails; `hash-table-size` typed while running (and `n-tasks`, with `auto`) rebuilds the tables of the search; the defaults of the built-in help (`help options`).
- `book leaf-recalculate4` from a position of the deepest layer of the book searched nothing (it now searches the leaf of that position, as `3` does).
- The word `stop` (or `quit`) typed during a book or base command cut the running search short, and its unfinished result went into the book (from upstream). The search of such a command is no longer stopped.
- libedax: `edax_stop` during `edax_base_complete` / `edax_base_correct` put the unfinished result of the search that it cut into the game file (from the original libedax). It no longer stops these searches.
- `base complete` (`edax_base_complete`) did not set the level of its searches: depending on what was done before, it solved the games or played random moves (from upstream). It now uses the `level` setting.
- `book add`, `book check`: the record of the moves and passes of a game has 128 entries (it was 99; from upstream: a game with 40 passes or more would have written past it).
- One warning of the gcc build (Linux) is gone.
- A development build with the assertions on stopped at the exact search of a position with 10 empties (from upstream). The released builds are not concerned.
- A development build also stopped at two assertions from upstream: `book merge` into a new book, and a stopped search that had gone through a pass. The released builds are not concerned.

New setting:

- `book-leaf-recalculate-rounds = n`: the `book leaf-recalculate` commands are repeated up to n times (they stop after a round that changed no leaf). The scores that a round changes move the range that the command walks (on the book of 6.49 million positions, `book leaf-recalculate4 1 1` changes nothing at the fifth round). 1, the default, is the behaviour of v4.5.5-nikque.12.

What behaves differently:

- **A book cut by `book subtree` or `book prune` is saved to `book-file` when Edax ends, even without `book save`** (it used to be saved only if a score had changed). To keep the book as it was before the cut, copy the file first.
- Leaving Edax right after `book new` makes the file of `book-file` the new book, and **the previous file is kept as `<book-file>.old`** (it used to be overwritten).
- `book save` alone (no file name) saves to `book-file`. The file of `book export` ends with a line `% depth n`.
- A game file with a move that cannot be played (it turns over no disc) is not loaded by `load` (it used to give a wrong board).
- After `book load` of another file (and a change of the book) and after `book import` too, leaving Edax keeps the previous file of `book-file` as `<book-file>.old`.
- `hash-table-size` typed while running (and `n-tasks`, with `auto`) rebuilds the tables of the search: the memory in use changes.

Not changed (see "Not changed, and good to know" in the README): why a leaf that was just made can change when it is searched again (the board on which a new position is searched; making it the same costs 0.35 to 0.46% more nodes, so it was left out), `book deepen` does not raise the level of a position, and a position that cannot be reached from the initial position is not negamaxed, a game that starts from a set-up position cannot be read back from `.txt` or `.sgf`, and on Windows a save such as `.store` can fail when the full path of `book-file` is long (keep it within 240 characters).

edax_runner is 5.3.0+nikque.7 (a line of more than 80 plies is now also learned when the games are learned one by one).

Checks: This version is published when the Windows part of the complete test set had ended. Finished on the final source: the one-thread search (69 positions; same node counts for the 5 Windows and 4 Linux distribution executables), the book regression (the files that differ from v4.5.5-nikque.12 are the three kinds that this version changes), 198 API checks (Windows, Linux), the tests with a limited number of threads, the repeated exact solves and the repeated learning, the settings and file-name tests, the 36 checks of the fixes, the tests of edax_runner. On an idle PC (`book deviate2 5 5` on the real book of 661.62 million positions, and smaller cases), no slowdown and no more memory than v4.5.5-nikque.12 were measured. **Not finished yet** (the results will be added to the README): the Linux test set with ThreadSanitizer and the 88 cases with a build that detects memory errors (both were run completely on the source before the last 17 fixes), and more runs of the one-thread timing of the small book.

## v4.5.5-nikque.12

Adds the commands `book leaf-recalculate` (searching the leaves of a book again) and makes `book subtree` and `book prune` faster again. `eval.dat`, the book file format and the search code are unchanged. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

New commands:

- `book leaf-recalculate X Y`, `book leaf-recalculate2 X Y`: search again the leaf (the best move that is not a link, with its score) of the positions that `book deviate X Y` / `book deviate2 X Y` would expand. `book leaf-recalculate3 X Y`, `book leaf-recalculate4 X Y`: same walks, the leaves of all the positions walked. They are meant to replace the scores of a book by those of a new `eval.dat`. No position is added. The walk is done once. The leaves of solved positions are left. The book is saved to `book.dat.leaf` ... `.leaf4` every `book-save-interval` minutes and at the end.
- Every search starts with empty hash tables: with one-thread searches the result does not depend on the number of threads. **The book changes even with the same `eval.dat`**: most leaves made by `book deviate` come back to the same score (98.4 to 99.9% of those made by the one-thread searches of this version), but leaves made by searches with several threads, and the values that a cut by `book subtree` puts in the leaves, do change (the README has the figures).
- libedax: `edax_book_leaf_recalculate`, `2`, `3`, `4`.

Speed (same book):

- `book subtree`, `book prune`: the positions to keep are marked with `n-tasks` threads (`-n 1`: as before). On a book of 6.49 million positions the marking went from 2.2 s to 0.25 s with 32 threads, and from 2.2 s to 0.89 s with 2 threads (builds without PGO, one run each). The saved books, the counts printed and the peak memory were the same (45 comparisons).
- On the real book of 661.62 million positions, reducing the depth from 40 to 39 (`book depth 39`, `book subtree`) went from 603.6 s to 176.6 s from loading to the end (marking: 369.5 s → 22.0 s; linking again: 110 s → none; builds without PGO, one run each, on different days). Same peak memory (31.8 GB).
- `book leaf-recalculate2 5 5` on the real book, stopped after 7 minutes: 2,753,399 leaves to search (the number that `book deviate2 5 5` selects), about 2,350 done a minute (`book deviate2 5 5` expanded about 1,500 positions a minute in the same conditions). A whole run was not timed.

What behaves differently:

- **`book subtree` no longer links the book again after the cut.** Cutting adds no position, so that step only added the links that the book already lacked before (`book deviate` does not link transpositions on the spot). Run `book fix` if they are wanted. On a book that lacks no link, the result is the same book. `book prune` is unchanged.
- The word after `book` or `base` may have capitals (`book Deviate 5 5`). The arguments, as file names, are used as typed.

Checks: book regression (all files identical to the release build of v4.5.5-nikque.11, `book deviate`, `deviate2` and `deviate3` included), comparison of the saved books for each change, the 197 checks of the API test, ThreadSanitizer, results and node counts of single-thread `-solve`. The release builds were not compared on an idle machine, since only book commands changed.

## v4.5.5-nikque.11

Makes the commands that cut a book down, `book subtree` and `book prune`, and `book correct` and `book enhance`, faster. No new feature or setting. `eval.dat`, the book file format and the search code are unchanged. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

Speed (same book):

- `book subtree`, `book prune`: while marking the positions to keep, a position was walked again once for every line of play leading to it (since upstream). The repeated walks are gone, and the negamax before the cut and the removal of the links to the removed positions use several threads. On a book of 6.49 million positions with 32 threads, reducing the depth by one (`book depth 19`, then `book subtree` at the initial position) went from 120.4 s to 5.5 s, and `book prune` from 6.3 s to 1.6 s (builds without PGO, one run each). The saved books and the peak memory are the same.
- On the real book of 661.62 million positions, reducing the depth from 40 to 39 (`book depth 39`, `book subtree`) took 603.6 s from loading to the end, with a peak memory of 31.8 GB (one run; not timed with the former version; with the upstream version it took a very long time).
- After the cut, the memory of the removed positions is given back (Windows builds only): 31.8 GB → 24.3 GB in the case above.
- `book enhance`: the negamax at the start and after each round uses several threads.

What behaves differently:

- `book subtree` from another position than the initial one, with a depth reduced by `book depth`: the negamax is run from the position the book was cut from. So far the negamax did nothing (since upstream), and the counts of wins, draws, losses and lines and the score bounds were those of the former book. Moves and scores do not change. Only the display of `book show` uses these values.
- `book correct`: with `book-expand-tasks` 2 or more, or `auto`, several solved positions are searched at the same time (as many as `book deviate` expands). A small book with 120 solved positions, 32 threads: 2.0 s → 0.47 s. It uses more memory, for the searches run at the same time. When several moves have the same score, the choice of the leaf move can vary from a run to the next, as before. Unchanged with `book-expand-tasks = 1` or `-n 1`.
- Display: the N of `Book subtree N... done` and `Book prune N... done` no longer counts repeated walks, so it is smaller. The progress line `Book prune N to keep` is printed once per 100,000 positions.
- `book check`: when no move of the games is in the book, the percentage of bad moves is shown as 0% (it was 0/0).

Checks: book regression (all files identical to the release build of v4.5.5-nikque.10), comparison of the saved books for each change, the 193 checks of the API test, results and node counts of single-thread `-solve`. The release builds were not compared on an idle machine, since only book commands changed.

## v4.5.5-nikque.10

Fixes three bugs found after v4.5.5-nikque.9, and makes `book negamax`, `book fix` and `book merge` on large books, and the expansion of `book deviate`, faster. No new feature or setting. `eval.dat`, the book file format, and the results and node counts of single-thread searches are unchanged. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

Bug fixes:

- A game of more than 80 plies (moves + passes) wrote outside the game record (from upstream; games with many passes; the move counter and the clocks were damaged). The record now holds 128 entries. libedax had the same problem.
- The previous string was not released when a string setting (`book-file`, ...) was set again (from upstream).
- libedax: `edax_stop` during `edax_bench` now ends the bench (only one problem was cut, the others went on, and the time of the result was wrong).

Speed (same results):

- `book negamax` with several threads and the linking step of `book fix` and `book merge` ask for the memory of all the positions that the moves of a position lead to before reading them. The real book of 661.62 million positions, 32 threads: one negamax 18.9 s → 17.8 s, the linking of `book fix` 153.7 s → 136.3 s, the linking of `book merge` 139.6 s → 127.2 s. The saved books are the same, and so is the peak memory.

What behaves differently:

- `book-expand-tasks = auto` (the value of the bundled `config.ini`): up to level 18, a round with at least 32 times `n-tasks` positions to expand runs `n-tasks` searches of one thread (it was half as many searches of 2 threads). The book of 6.49 million positions, 32 threads: about 1.25 times as many positions expanded in 60 s, peak memory 1,432 MB → 1,001 MB. On the real book of 661.62 million positions with `book deviate2 5 5`, the nodes for each position went down by about 6.5% (the gain in time is expected to be 6 to 7%; what was verified is the node count). **The resulting book differs a little from the one of `auto` in v4.5.5-nikque.9** (the leaf move or the value of 0.065% of the positions after a round; almost all the values differ by 1). Runs of this version made one after the other (2 runs, then 3 runs) gave the same book each time (it is not verified that they always will). Rounds with fewer positions, levels above 18 and a number instead of `auto` are unchanged. The previous rule is `book-expand-tasks = 16` (half of `n-tasks`).

In the comparison of the release builds (Windows v4, 14 conditions), no condition used more memory than v4.5.5-nikque.9. For the time, only the `-solve` of 0.36 s with 32 threads came out slower beyond the error (1.012 ± 0.005); a `-solve` with 32 threads that takes 23 s shows no difference (1.002 ± 0.006), and no other condition is slower (see the table of the README).

Checked: single-thread `-solve` results and node counts; the book regression tests (every file the same); all the tests of v4.5.5-nikque.9 run again (identical books with test builds that fix the searches to one thread, repeated "stop and continue" searches, test builds short of threads and memory, the 32-bit build, ThreadSanitizer); 193 API checks; `book fix` at levels 31 to 36.

## v4.5.5-nikque.9

Fixes the bugs found by a final audit of v4.5.5-nikque.8 and edax_runner v5.3.0-nikque.2, and makes the learning of games a little faster. No new feature (two functions added to libedax, and one setting). `eval.dat`, the book file format, and the results and node counts of single-thread searches are unchanged. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

Search:

- Two races of the parallel search, inherited from upstream (v4.5.5), are fixed. A stopped search could go on and a helper thread could end without searching its move, so nodes were stored in the transposition table with a move left unsearched (1,294 nodes in 4,000 solved endgame positions with 32 threads; 0 now). A request to stop a search could also be lost. A wrong final result is rare, but the "stop, add threads and go on" step of v4.5.5-nikque.8 was more exposed: a leaf of the book could get a move that is not the best one. Single-thread searches are unchanged. Multi-thread searches took 0.98 to 1.01 times the time of v4.5.5-nikque.8 (builds made the same way).

Book:

- A second `book merge` in the same run could fail with "duplicated position" and remove the positions added by the previous merge (since v4.5.5-nikque.3).
- `book negamax` with several threads crashed on a damaged book (a link leading back to its own position or above) (since v4.5.5-nikque.3).
- A failed `book import` lost the current book, and the book file was overwritten on exit (from upstream). The current book is kept when the file cannot be opened or holds no position; lines that cannot be read are skipped.
- A book file that could not be read at startup (damaged, or open in another program) is kept as `<name>.damaged` when the book is saved under that name (it used to be overwritten after learning).
- `base complete` and `base correct` no longer delete a file that could not be loaded. `book new` with a level out of range, a book file name that is too long, and a damaged book with positions above level 60 no longer crash or hang.
- The book is saved on exit also when `book store` only added links. The search log is no longer cut by the searches done at the same time.

Learning (`book learn`, `edax_book_store_games`):

- Lines longer than 255 bytes (many spaces between the moves) were cut, and a shorter game could be learned (since v4.5.5-nikque.7).
- With a time per game, the games played at the same time did not use up their time (since v4.5.5-nikque.7).
- No upper limit (it was 127) for the randomness of a line, as for the `book-randomness` setting.
- **A little faster**: the threads of the games that ended early are given to the searches of the games still played, from their next move on (only for games played with 7 threads or fewer). 128 games at level 18 (32 threads): 33.6 s → 30.3 s (0.90); 30 games: 0.94; a few games at level 21 or 24: same time (0.98 to 1.00). Same peak memory. The last games of a group are played by searches with several threads, so their moves can change from a run to the next (one game = 7 positions on a book of 270,000 positions). `book-store-tasks = 1` is unchanged.

When memory or threads are missing:

- The program terminated when the memory for the searches done at the same time could not be allocated (32-bit builds, ...): it now goes on with fewer searches. It no longer hangs when a thread cannot be created (it goes on with the threads that were created). 32-bit builds: an out-of-bounds write when loading a book of 89.47 million positions or more is fixed, and 128 MB are kept free when the searches done at the same time are created.

Settings and commands:

- A value that is not a number, or not on/off, is ignored with a warning. Lowering `n-tasks` keeps `book-store-tasks` and `book-expand-tasks`. A warning is shown when Edax is started through the PATH and no `config.ini` is found.
- With commands from a file (`edax < file`), `quit` is run in its turn.
- Windows: a `book.dat.tmp.<number>` left by a killed run is removed at the next save.
- `-cpu` on Linux: the threads of the book commands are bound to one CPU each; the searches done at the same time are not used with `-cpu`.
- New setting `book-store-auto-save` (default `on`, as before): with `off`, `book store` and `book learn` do not save the book to `<book-file>.store`. For programs that save the book themselves after each learning (edax_runner sets it to `off`).

Speed and memory (32 threads; builds made the same way, without PGO):

- Against v4.5.5-nikque.8, the time ratio is 0.95 to 1.005 for `book learn` (levels 18, 21 and 24), `book store`, `book add`, `book fix` and `book deviate`, within the measurement error, with the same peak memory (about 150 MB less for `book deviate`). `book merge` of a book of 6.49 million positions is 0.5 to 0.75% slower (4.86 s, ratio 1.0075 ± 0.0028; it comes from the fixes of the parallel code and of the book; same peak memory).
- The real book of 657 million positions (28.95 GB): load + save 36 s (the saved file equals the original), `book negamax` 19 s, `book merge` of another book of that size 255 s with a peak of 32.9 GB, `book fix` 239 s; same times and memory as v4.5.5-nikque.8, and identical books for load/save, negamax and merge. The book saved after `book fix` differs by the leaf move of 1 or 2 positions between two runs of the same version (same scores: searches with several threads), and by 1 position between the two versions.
- No condition slower than v4.5.5-nikque.8 with the 32-bit build, `n-tasks` 4 to 16 or `book-store-tasks` 2 to 16 (the 32-bit build uses about 110 to 120 MB more at its peak in the commands that use searches done at the same time). The hash tables of these searches keep their size: smaller ones are slower (about 2% for 1 bit less).
- Between the release builds (with PGO), no condition is slower either (`-solve` 1.000, 128 games learned at level 18: 0.90, `book merge` of the 6.49 million position book: 1.001 ± 0.003). The Linux executables have the same speed. Learning one game at level 30 takes 0.99 ± 0.05 times the time.

libedax:

- New function `edax_book_save_checked` (`book save` that returns 1 if the book was saved, 0 otherwise) and `edax_book_failed` (1 if the last book function could not add a position, the memory being exhausted). New status character `'2'` of `edax_book_store_games` (failure: the line is still to be learned).
- While a function that changes the book is running, `edax_stop` no longer stops the search (the partial result of the interrupted search went into the book).
- Fixed: a hang when a book function is called while pondering, crashes on NULL arguments, a negative number for `edax_hint`, the `edax_get_bookmove` functions when there is no move. The `link` of a `LibedaxPosition` stays valid for the next 63 positions.
- The Linux and Android libraries are linked with `-Bsymbolic` (functions of the same name in the program do not take the place of the ones of the library). The Linux library is also compiled with `-fno-semantic-interposition`, and is about 8% faster (`edax_bench`: 0.926 times the time, same node counts).

Checked: single-thread `-solve` results and node counts; the book regression tests (every file as v4.5.5-nikque.8); identical books with the test build where every search keeps one thread; repeated runs of the "stop and go on" step; test builds without enough threads or memory; 32-bit builds; ThreadSanitizer; 191 API checks.

## v4.5.5-nikque.8

Fixes `book-store-tasks = auto`, the default since v4.5.5-nikque.7, which was slower than v4.5.5-nikque.6 when few searches were needed or at a high level. This is the only change: `eval.dat`, the book file format, the search results and `book-store-tasks = 1` are unchanged, and no book was damaged. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

- The problem: the searches of the learning commands (`book store`, `book add`, `book learn`) and of the link rebuild (`book fix`, `book merge`, `book import`, ...) ran at the same time with one thread each, so with few searches, or with a long search among short ones, the other threads waited until the longest search ended. Measured (32 threads, `1` against `auto` of v4.5.5-nikque.7): playing a game then `book store` at level 24 took 13.4 s against 26.0 s, at level 21 4.2 s against 6.4 s; `book fix` with one leaf at level 24 took 1.1 s against 6.2 s. `book merge` of 6.49 million positions was about 0.4 s slower, with a peak memory of 0.96 GiB instead of 0.55.
- The fix: with fewer searches than threads, each search starts with several threads; when no search is left to start, the searches still running are stopped and continued with the threads of the ones that ended (same hash tables). A single search is the search of `1`. The searches of the pool are only created when needed.
- Measured after the fix (`1` against `auto` of v4.5.5-nikque.8): a game then `book store` at level 24: 13.4 s against 5.8 and 10.6 s; at level 21: 4.2 s against 2.0 s; 30 games stored one by one at level 18: 34.5 s against 18.2 s (29.0 s with v4.5.5-nikque.7); `book fix` with 16 leaves at level 24: 7.8 s against 3.2 s; with 1,000 leaves at level 18: 54 to 59 s against 9.2 to 9.7 s (about 18 s with v4.5.5-nikque.7); 128 games learned by edax_runner: 37.2 and 38.8 s before, 35.1 and 35.9 s now; `book merge` of 6.49 million positions: the time of v4.5.5-nikque.6 and nearly its memory (0.57 GiB). `auto` was as fast as `1` or faster in everything that was measured.
- A search that gets more threads is a search with several threads: its result can slightly change from a run to the next (two runs of the learning of 128 games: another leaf move in 7 of 272,576 positions, same scores). `auto` uses more memory than `1` (with 32 threads: up to about 450 MB up to level 18, 0.9 GB up to level 21, 1.8 GB above).
- Checked: `-solve` results and node counts; the book regression tests (every file as v4.5.5-nikque.6 with `-book-store-tasks 1`, and also with the default in these tests); with a test build where every search keeps one thread, the same books as the searches done one after the other; 300 runs for the searches continued with more threads.

## v4.5.5-nikque.7

A library (libedax), learning games with several threads (new setting `book-store-tasks`; its default, `auto`, learns `n-tasks` games at the same time), a faster `book fix`, and two book bug fixes. `eval.dat`, the book file format and the search results are unchanged. **The books learned from games slightly differ from those of v4.5.5-nikque.6** (with `book-store-tasks = 1`, the learning and its books are the same as with v4.5.5-nikque.6). See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

libedax (Edax as a library for other programs):

- The same 93 functions and the same data layout as libedax by lavox and sensuikan1973: programs written for libedax (libedax4dart, edax_runner, ...) work by replacing the library file.
- `libedax-x64.dll` (any x86-64 CPU), `libedax-x64-v3.dll` (AVX2), `libedax-x64-v4.dll` (AVX-512); `libedax-x86-64.so`, ... on Linux; `libedax.universal.dylib` on macOS (both Apple silicon and Intel).
- Settings are read from `edax.ini` and `config.ini` of the current folder, then from the arguments of the initialization.
- New functions: `edax_book_deviate2`, `edax_book_deviate3`, `libedax_cpu_level`, `edax_book_store_games` (play and learn several games together), `edax_book_store_tasks`.
- Android libraries (`libedax-arm64-v8a.so`, `libedax-armeabi-v7a.so`) are also built (build checked only).
- The edax program is not affected (an edax built from the sources with only libedax added is byte-identical to the one of v4.5.5-nikque.6). The library and the edax program search the same nodes at the same speed. Compared with the original libedax (Edax 4.4), a single-thread endgame search is 1.3 to 1.7 times faster, with about half the peak memory.

Learning games with several threads (new setting `book-store-tasks`):

- `book-store-tasks = auto` (the default: in the bundled `config.ini`, and without `config.ini`) learns `n-tasks` games at the same time (one thread per game); a number of 2 or more, that many games. `1` works as up to v4.5.5-nikque.6, with the same book as a result. This applies to `book store`, `book add`, the new command `book learn <file>` (for each line: play the moves, let Edax play both sides to the end, then `book store`; the "edax vs edax" of edax_runner) and `edax_book_store_games` of libedax.
- How: the positions to add and the moves excluded from their searches are found first; all the searches are done at the same time as one-thread searches; then the positions are added to the book in the usual order. `book learn` also plays the games at the same time, and the book is linked, negamaxed and saved once per group of games.
- Measured (32 logical CPUs, a book of 270,000 positions at level 18, 128 games learned by edax_runner): 112.9 s with `1` (133.5 s with `n-tasks` 8), 39.4 to 41.6 s with `auto` (2.8 to 3.3 times faster). Peak memory: 290 MB to 722 MB. This is about the speed of several edax_runner at the same time (41.1 s with 8 of them and 4 threads each, 35.2 s with 16 x 2 threads, without the time to merge their books), with one process and one book. `book store` of a single game, and small values such as 2 or 4, gain little (105.3 s with 2, 76.4 s with 4).
- The book learned with `auto` is not the same as with `1` (for these 128 games, compared with the book of one thread and `1`: 372 positions with different contents out of about 272,600, and 5 and 8 positions in one book only; this is no more than the difference made by 8 threads in the original learning (381, and 192 and 196). `auto` gives the same book every time). This is why `auto` is the default. The expansion commands (`book deviate`, ..., which use `book-expand-tasks`) and `book fill` are unchanged.

Faster `book fix`:

- The checking (Fixing), linking and sorting steps of `book fix` (also used by `book import`, `correct`, `prune`, `subtree`, and after `book store`) use all the threads. The book is the same as with one position after the other. `book fix` of a book of 6.49 million positions: 22.9 s to 2.3 s with 32 threads (25.4 s with upstream v4.5.5), unchanged with one thread (24.7 s); same peak memory (407 MB).
- The leaf searches needed while the links are rebuilt (`book fix`, `book merge`, `book import`, ...) are done at the same time, one thread each, when `book-store-tasks` is not 1 (as the games are learned; the book is the same as with these searches done one after the other with empty hash tables). `book fix` of a level 18 book of 270,000 positions with 1,000 leaves to search again (32 threads): 56.5 to 58.3 s with `1`, 18.2 to 18.5 s with `auto` (peak memory 288 MB to 730 MB). A usual `book merge` reuses the leaves of the merged book and has almost no search to do (1 search when merging two real books), so it gains almost nothing. `book merge` rebuilds its links as in v4.5.5-nikque.6.
- The hash tables of each of these one-thread searches take 14 MB up to level 18, 28 MB up to level 21 and 57 MB above, whatever `hash-table-size` is.

Executables:

- macOS: `mEdax-arm64` for Apple silicon, and the library `libedax.universal.dylib` (built by the release-binaries workflow).

Bug fixes:

- When a learning command saved its progress to a side file (`.store`, `.dev`, ...), the book was marked as saved, so quitting without `book save` did not save `data/book.dat` (since v4.5.5-nikque.2). A progress save does not mark the book as saved anymore.
- "Fixing book..." of `book fix` printed nothing until the end when no position needed a fix. The checked positions are now printed once per second. The book is unchanged.
## v4.5.5-nikque.6

Startup settings, the limit on legal moves, and the progress display of book merge. `eval.dat`, the book file format and the search results with the same options are unchanged (single-thread search results and node counts checked against v4.5.5-nikque.5). See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for details.

Startup settings (values of the bundled `config.ini`, also the defaults without `config.ini`):

- `level = 18`: startup search level. **The built-in default level is now 18 instead of 21** (searches without `-l` give different results from previous versions). A `level` in `config.ini` or `edax.ini` only sets the startup level and does not cap timed games (use `-l` or the `level` command of the prompt for a cap).
- `n-tasks = auto`: number of search threads (1 to the number of logical CPUs; `auto` is the number of logical CPUs). `-n auto` also works on the command line.
- `book-depth = auto` (new setting): book depth at startup (as with the `book depth` command). `auto` keeps the depth of the book file; a number from 1 to 60 sets it. `-book-depth <n|auto>` on the command line.
- `book-usage = on`: play from the opening book.

Syntax of `config.ini` and `edax.ini`:

- `name = value`, `name=value` and `name value` are all accepted, with tabs, full-width spaces and equal signs, and a UTF-8 BOM.
- Names and values such as on/off/auto ignore the case; spaces, `_` and `-` in names are the same (`book depth` = `book-depth`). `#` starts a comment.
- Unknown names are reported at startup with the file name and the line number.

Bug fix:

- Since v4.5.5-nikque.3, "Linking book..." and "Fixing book..." of `book merge` and `book fix` showed no progress. The progress (positions) is printed once per second again, also while `book merge` reads the file. The book is unchanged.

Limit on legal moves:

- The maximum number of legal moves of a position (`MAX_MOVE`) is now 34 instead of 33. Reachable positions have at most 33 legal moves, but positions entered with `-solve` or `setboard` can have 34 (never 35 or more). The move list only grows by 32 bytes; the book memory and the speed are unchanged.

## v4.5.5-nikque.5

Better clock use in games and less book memory (48 bytes per position instead of 56). Fixed-level search results (book learning, `-solve`, games at a given level) are unchanged (single-thread best moves, scores, principal variations and node counts checked against v4.5.5-nikque.4). The book file format and the saved contents are unchanged (except, possibly, `book enhance` with errors above 63). `eval.dat` is unchanged. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for measurements.

Games with a time control:

- Without an explicit level, timed games (`-t`, `-move-time`, xboard time controls) cap the search at level 60 instead of the default 21. Edax used half of its clock or less (16 s per game, 1 thread: +90 Elo, 600 real-time games).
- The time is shared from the measured search speed (twice the measured value). An explicit `-speed n` is used as before (`-speed auto`: measured).

Book memory (657 million positions: 35.55 GiB to 30.64 GiB):

- The deviate2 working value (4 bytes per position) is no longer part of each position: the position selection of `book deviate`, `deviate2` and `deviate3` uses a table of 1 byte per position while it runs.
- Scores (value, lower, upper) take 1 byte each in memory (2 bytes each in the file, as before). With `book enhance` errors above 63, out-of-range bounds are saturated to ±127.
- The done and todo marks share one byte (5-bit learning epoch; the marks of every position are reset once every 31 epochs).
- The total loss of `book deviate2`/`deviate3` is limited to 254.

New settings:

- `book-expand-tasks = auto` (used by the bundled `config.ini`): the number of positions expanded at the same time comes from the book level (each search uses 2 threads at level 18 or below, 4 up to level 24, 8 above). Without `config.ini` the default is still 1.
- `probcut-model = refit` (experimental; default `standard`): a ProbCut error model refit on measurements. It changes the search results.
- With `-nps`, the game clock is also charged in nodes (reproducible match comparisons).

## v4.5.5-nikque.4

Search and book learning speed, books of up to 4,294,967,295 positions and 1 bug fix. The book file format is unchanged. With the same options the search results are unchanged (single-thread best moves, scores, principal variations and node counts checked against v4.5.5-nikque.3); the new `hash-table-size = auto` of the bundled `config.ini` changes the hash table size, and `book-expand-tasks` above 1 changes the learning order. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for measurements and output checks.

Performance (same results):

- `search_cleanup()` no longer rewrites the search hash tables before each position searched by book learning: entries older than the last cleanup are handled exactly as empty ones, and the memory is wiped only when the date range is used up (level 18, one thread: `-h 26` 180 s to 108 s, `-h 21` 100 s to 97 s).
- Windows: the hash table, search and task locks are a spin lock and an SRW lock instead of `CRITICAL_SECTION` (like the pthread locks of the other systems).
- x86-64-v4: the evaluation reads its 46 weights with three 16-lane AVX-512 gathers (integer sums, the same evaluation to the bit).
- The Windows release executables except ARM64 are built with profile-guided optimization (`vc-pgo-*` targets in `src/NMakefile`).

New settings:

- `book-expand-tasks` (`config.ini`, or `-book-expand-tasks n`; default 1): `book deviate`, `deviate2`, `deviate3`, `enhance` and `play` expand n positions at the same time, each search with `n-tasks / n` threads and its own hash tables. On a 657-million-position book (deviate3, 10,000 expansions, 32 threads), 16 took 174 s instead of 832 s and 805 s, with the same positions and link moves and a few leaf and score differences of 1 or 2 points.
- `hash-table-size = auto` (`config.ini`, or `-h auto`; used by the bundled `config.ini`): 21 for 1-3 search threads, 22 for 4-15, 23 for 16-63, at most 25 and at most 1/32 of the memory. Without `config.ini` the default is still 21.

Change of ID 28: the position count of the book header is read and written as an unsigned 32-bit number, so a book can hold up to 4,294,967,295 positions (was 2,147,483,647). Smaller books are saved byte for byte as before; larger ones cannot be read by earlier versions.

| ID | Corrected behavior |
|---|---|
| 30 | Search threads freed soon after being created are stopped reliably (the stop signal could be lost and Edax wait forever, or a task be freed before its thread started). |

Builds: Windows with Visual Studio 2022 (MSVC 19.44), profile-guided except ARM64 (the x86 targets from an x86 prompt); Linux with gcc 11.4 on Ubuntu 22.04; Android with NDK r27d; macOS x64 with the release-binaries workflow.

## v4.5.5-nikque.3

Book performance, 11 bug fixes and an automatic save after `book merge`. The book file format is unchanged. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for measurements and the output checks against v4.5.5-nikque.2.

Performance (the results of every command are unchanged, except where noted in the READMEs):

- Books are read and written through a 16 MB buffer.
- An in-memory position takes 56 bytes (was 64) and stores up to 4 links itself; a book saved by Edax is loaded into one exactly sized block.
- Negamax, the selection of the positions to expand by `book deviate`, `deviate2` and `deviate3`, and the link rebuild, check and sort of `book merge` run on `n-tasks` threads.
- `book_clean` no longer rewrites every position, and positions to expand are recorded instead of being searched for in the whole book (same expansion order).
- `deviate2`/`deviate3` process positions by increasing accumulated loss, so each position is walked once.
- `book merge` streams the source file (check pass, then merge pass) instead of loading it, and reuses the source Leaf of a relinked position instead of searching it again when the source Leaf is still not a Link. This reuse makes a merge of two 657-million-position books about 42 times faster (10,934 s to 263 s; 16,408 s and 117.2 GiB with v4.5.5-nikque.2, 263 s and 37.0 GiB now), but a few scores may differ slightly from a new search: 27,897 of 659 million positions (0.004%) in that merge, mostly by 1 or 2. v4.5.5-nikque.2 itself varies by a similar amount between runs.

| ID | Corrected behavior |
|---|---|
| 19 | Skip links to positions missing from the book instead of crashing; `book fix` removes them. |
| 20 | Initialize the engine before reading piped commands: a `quit` received while the book was loading crashed Edax. |
| 21 | `book fill` no longer walks a board stored in a bucket array that may move while positions are added (use after free). |
| 22 | Report duplicate or failed position additions, release the links of a child that is not added, and stop learning when memory is exhausted. |
| 23 | Flush a saved book to disk before it replaces the previous file. |
| 24 | Positions added by `book merge` start with their Leaf score, so positions not reachable from the root no longer keep +/-127. |
| 25 | An empty or truncated `.edx` file, or one with an illegal move, no longer erases the current game. |
| 26 | Use `GetTickCount64` on Windows (`GetTickCount` wraps after 49.7 days). |
| 27 | Clear the padding byte of the book date written in the header. |
| 28 | Refuse to add positions beyond the `int` limit of the book format. |
| 29 | Choose the number of buckets from the number of positions (no fixed 2^26 limit) and grow them before a merge that would overload them. |

New option: `book-merge-auto-save` (`config.ini`, or `-book-merge-auto-save on/off`; default `on`) saves the book to `<book file>.mrg` after each successful `book merge`. The original book file is not overwritten, and the save on exit is unchanged. With `off`, `book merge` behaves exactly as before.

Builds: Windows with Visual Studio 2022 (MSVC 19.44), Linux with gcc 11.4 on Ubuntu 22.04, Android with NDK r27d, macOS x64 with the release-binaries workflow. The 32-bit Linux build links libatomic statically (i486 or later). The 32-bit macOS executable is still omitted.

## v4.5.5-nikque.2 and earlier: 18 bug fixes and build notes

This fork starts from upstream tag `v4.5.5` (`4cde6ff588f0eade07fcba0c7f02d5cd0cacd4ee`). It adds `book deviate2`, `book deviate3`, and configurable book autosave, and corrects the following 18 bugs. The original `book deviate` now re-probes its root after the first `book_expand`: `book_add` can move a hash bucket's `Position` array with `realloc`, so passing the old root pointer to the second `position_deviate` could access freed memory. Its selection rules are unchanged. See the [English](README-NIKQUE.en.md) and [Japanese](README-NIKQUE.ja.md) READMEs for command examples and the `book merge` workflow.

| ID | Corrected behavior |
|---|---|
| 01 | Re-probe the original `book deviate` root after expansion to avoid a stale pointer. |
| 02 | Read and write binary `.edx` files in binary mode on Windows. |
| 03 | Reject unsupported game-save extensions before opening a file. |
| 04 | Save books through a checked temporary file, then replace the destination only after a complete write. |
| 05 | Reject truncated or surplus book records, retain the active book on explicit load/merge failure, and avoid overwriting a malformed startup book. |
| 06 | Continue `book enhance` until expansion converges and save each productive round. |
| 07 | Handle XBoard `level 0` without dividing by zero and credit Fischer increment after a move. |
| 08 | Allow enough space for a dense FEN in PGN export. |
| 09 | Recognize the PGN FEN tag and round-trip the time tag. |
| 10 | Bound backward game-analysis history traversal and initialize pass history. |
| 11 | Honor destination capacity in string field and command parsing. |
| 12 | Reserve a terminator for maximal-length GGF fields. |
| 13 | Bound PGN move import at 60 placements. |
| 14 | Handle filenames shorter than four characters safely. |
| 15 | Return the actual result of GTP `reg_genmove`. |
| 16 | Reject invalid GTP `time_left` colors before indexing player clocks. |
| 17 | Reset GTP response IDs per command and pass them in the correct order on errors. |
| 18 | Format NBoard node counts and elapsed seconds with their actual types. |

The release bundle includes rebuilt Windows, Linux, macOS x64, and Android binaries, `bin/data/eval.dat`, the initial `bin/data/book.dat`, and the problem files. The evaluation data is copied unchanged from the upstream v4.5.5 distribution. The old 32-bit macOS `mEdax-x86` is omitted because current Xcode SDKs cannot link a corrected i386 binary. Run a binary from `bin/` or set `-eval-file` explicitly. To rebuild the Windows v4 binary, run `build-win-v4.cmd` from a Visual Studio 2022 x64 Developer Command Prompt; `.github/workflows/release-binaries.yaml` builds the other variants and `package-release.py` assembles the runtime ZIP. The AVX-512 build requires an x86-64-v4-capable CPU. Keep the source, this modification notice, and `LICENSE` when redistributing the binaries.

`book-save-interval` in `config.ini` is in minutes. `book-deviate-save-rounds` independently controls completed-round saves for all three deviate commands: `0` saves on completion, `1` after every productive round (the default), and `N` after every N productive rounds and on completion. The original deviate command counts its two expansion passes as one round. A book save needs enough free space for a second copy of the book while the temporary file is written. A failed write leaves the previous destination book in place. A malformed input book is rejected; the existing active book is retained for explicit `book load` and `book merge` commands.

Validation included regression cases for the corrected behavior, 300 random legal games and 549,161 flip comparisons, eight symmetries per position, 96 independent exact endgame positions at empties 1–12 with one and four search threads, Cassio endgame API checks, and event-queue checks.
