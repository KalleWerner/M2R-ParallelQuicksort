# Data

One folder per experiment, then one folder per person.

| Folder | What changes | What stays fixed | Runs |
|---|---|---|---|
| `E1_array_size/` | Array size: 15 sizes from 100 to 1M | `-O0`, thread depth 10, all CPUs | abdel 2, karl 4 |
| `E2_optimization/` | `-O2` instead of `-O0`, same 15 sizes | Thread depth 10, all CPUs | abdel 2, karl 3 |
| `E3_thread_depth/` | Thread depth: 0, 1, 2, 3, 4, 6, 8, 10, same 15 sizes | `-O0`, all CPUs | abdel 8 |
| `E4_cores/` | CPUs allowed: 1, 2, 4, 8, same 15 sizes | `-O0`, thread depth 10 | abdel 4 |
| `E5_cores_large/` | CPUs allowed: 1, 2, 4, 8, sizes 1M, 2M, 4M | `-O0`, thread depth 10 | abdel 4 |
| `karl_other_runs/` | Not for analysis, see below | | |
| `sama_2014-10-13/` | Original data of the project, see `journal.org` | | |

`E2_optimization/` contains only the `-O2` runs. Compare them with the `-O0` runs of the same person in
`E1_array_size/`.

## File names

`<date>_<setting>_r<run>`

Example: `E3_thread_depth/abdel/2026-12-09_depth04_r01.csv` is Abdel's run 1 with thread depth 4, on 9 December 2026.

| File | Content |
|---|---|
| `.txt` | Raw output of the benchmark. Do not edit. |
| `.csv` | Same measurements, made from the `.txt` with `scripts/csv_quicksort_extractor.pl` |
| `.png` | Graph of the `.csv` (not available for every run) |

The files were renamed. `ORIGINAL_NAMES.csv` gives the old name of each one.

## CSV columns

| Column | Meaning |
|---|---|
| `Size` | Number of elements in the array |
| `Type` | `Sequential`, `Parallel` or `Built-in` (libc `qsort`) |
| `Time` | Execution time in seconds |

Each size is measured 5 times. Every 3 lines (Sequential, Parallel, Built-in) come from one execution of the
program, on the same array.

To load all the runs in R, from the project folder:

```r
files <- list.files("data", pattern = "_r[0-9]+\\.csv$", recursive = TRUE, full.names = TRUE)
df <- do.call(rbind, lapply(files, function(f) cbind(file = f, read.csv(f, strip.white = TRUE))))
```

## Machines

| Person | Machine |
|---|---|
| abdel | HP ProBook 650 G8, Intel i7-1165G7, 4 cores / 8 threads |
| karl | Dell Latitude E7450 |

## Karl's runs

The 7 runs in E1 and E2 were chosen because their original CSV name gives the build (`o0` or `o2`) and each raw file
contains exactly one run. They were not chosen for their results.

`karl_other_runs/` keeps his other files with their original names. Do not use them for analysis as they are:

- many of them do not say which build was used;
- some raw files contain two runs;
- `measurements_18:05_O2_long_format.csv` and `measurements_18:14_o2_long_format.csv` contain both `-O0` and `-O2` runs.
