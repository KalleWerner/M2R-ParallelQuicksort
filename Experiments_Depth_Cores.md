# Next experiments: thread depth and number of cores


1. **Thread depth**: how many times the parallel sort splits its work between threads.
2. **Number of cores**: how many CPUs the program may use.

## Before you start

- Close the other programs (browser, etc.).
- Don't use the computer while the benchmark runs.
- Open a terminal in the project folder:
  ```bash
  cd M2R-ParallelQuicksort
  ```

Reminder: `scripts/run_benchmarking.sh` saves its results in a new file
`data/<your-machine>_<today>/measurements_<time>.txt`.
---

## Experiment 1: thread depth

The depth is set in `src/parallelQuicksort.c`, line 22:

```c
#define THREAD_LEVEL 10
```

Do the following steps **once for each depth: 0, 1, 2, 3, 4, 6, 8, 10**.

**1.** Open `src/parallelQuicksort.c` in a text editor, change the number on line 22 to the
depth you're testing, and save.

**2.** Compile and run the benchmark:

```bash
make -B -C src
bash scripts/run_benchmarking.sh
```

**3.** Move and rename the new result file so you know which depth it is (example for depth 0):

```bash
mkdir -p data/E3_thread_depth/<your-name>
mv data/<your-machine>_<today>/measurements_<time>.txt data/E3_thread_depth/<your-name>/<today>_depth00_r01.txt
```

Checklist:

| Depth | Done |
|---:|:---:|
| 0 | ☐ |
| 1 | ☐ |
| 2 | ☐ |
| 3 | ☐ |
| 4 | ☐ |
| 6 | ☐ |
| 8 | ☐ |
| 10 | ☐ |

**At the end, put line 22 back to `#define THREAD_LEVEL 10` and save.**

---

## Experiment 2: number of cores

The program is not changed. We only limit the CPUs it can use with `taskset`.

**1.** Compile the original program (line 22 must be back at 10):

```bash
make -B -C src
```

**2.** Check how many CPUs your laptop has:

```bash
nproc
```

**3.** Run the benchmark with 1 CPU, then 2, then 4, then 8. Skip the ones bigger than the
`nproc` number. Move the file to `data/E4_cores/<your-name>/` after **each** run, as in Experiment 1.

| CPUs | Command | Rename the file to |
|---:|---|---|
| 1 | `taskset -c 0 bash scripts/run_benchmarking.sh` | `<today>_cores1_r01.txt` |
| 2 | `taskset -c 0-1 bash scripts/run_benchmarking.sh` | `<today>_cores2_r01.txt` |
| 4 | `taskset -c 0-3 bash scripts/run_benchmarking.sh` | `<today>_cores4_r01.txt` |
| 8 | `taskset -c 0-7 bash scripts/run_benchmarking.sh` | `<today>_cores8_r01.txt` |

`taskset -c 0-3` means "only use CPUs number 0, 1, 2 and 3".

---

## Convert the results to CSV

For **each** `.txt` file you created, use the project's extractor (example for depth 0):

```bash
perl scripts/csv_quicksort_extractor.pl < data/E3_thread_depth/<your-name>/<today>_depth00_r01.txt > data/E3_thread_depth/<your-name>/<today>_depth00_r01.csv
```

Each CSV has the columns `Size, Type, Time` (same format as our previous experiments).
The depth or number of CPUs is in the file name.

## Send the results

```bash
git add data/
git commit -m "Thread depth and cores experiments"
git push
```

## What to look at

`Parallel` is the one we study. `Sequential` and `Built-in` use only one thread, so their times
should not change much with depth or cores. If they do, the computer was busy, so redo that run.
