# Next experiments: thread depth and number of cores

Two experiments. Each one changes **one thing** and keeps everything else the same.
We only use what is already in the project: `make`, `scripts/run_benchmarking.sh` and
`scripts/csv_quicksort_extractor.pl`.

1. **Thread depth**: how many times the parallel sort splits its work between threads.
2. **Number of cores**: how many CPUs the program may use.

## Before you start

- Plug the laptop into power and close the other programs (browser, etc.).
- Don't use the computer while the benchmark runs.
- Open a terminal in the project folder:
  ```bash
  cd M2R-ParallelQuicksort
  ```

Reminder: `scripts/run_benchmarking.sh` saves its results in a new file
`data/<your-machine>_<today>/measurements_<time>.txt`. Tip: when typing a file name, press
**Tab** to complete it.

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

**3.** Rename the new result file so you know which depth it is (example for depth 0):

```bash
mv data/<your-machine>_<today>/measurements_<time>.txt data/<your-machine>_<today>/depth_0.txt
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
`nproc` number. Rename the file after **each** run, as in Experiment 1.

| CPUs | Command | Rename the file to |
|---:|---|---|
| 1 | `taskset -c 0 bash scripts/run_benchmarking.sh` | `cores_1.txt` |
| 2 | `taskset -c 0-1 bash scripts/run_benchmarking.sh` | `cores_2.txt` |
| 4 | `taskset -c 0-3 bash scripts/run_benchmarking.sh` | `cores_4.txt` |
| 8 | `taskset -c 0-7 bash scripts/run_benchmarking.sh` | `cores_8.txt` |

`taskset -c 0-3` means "only use CPUs number 0, 1, 2 and 3".

---

## Convert the results to CSV

For **each** `.txt` file you created, use the project's extractor (example for `depth_0`):

```bash
perl scripts/csv_quicksort_extractor.pl < data/<your-machine>_<today>/depth_0.txt > data/<your-machine>_<today>/depth_0.csv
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
