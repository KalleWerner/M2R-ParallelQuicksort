# Next experiments: thread depth and number of cores

Two simple experiments. Each one changes **one thing** and keeps everything else the same:

| Experiment | What we change | What stays the same |
|---|---|---|
| 1. Thread depth | `THREAD_LEVEL` = 0, 1, 2, 3, 4, 6, 8, 10 | all CPUs, `-O0` build, same sizes, 10 repetitions |
| 2. Number of cores | 1, 2, 4, 8 CPUs | depth 10 (the original), `-O0` build, same sizes, 10 repetitions |

Array sizes for both: **10 000, 100 000 and 1 000 000**. Small arrays are not useful here: the
parallel version always loses there (see our first experiments).

Each experiment produces **one CSV file** that is ready for the statistical analysis
(columns `Depth,Size,Type,Time` or `Cores,Size,Type,Time`). Expected time: a few minutes each.

---

## What is the "thread depth"?

In `src/parallelQuicksort.c`, line 22:

```c
#define THREAD_LEVEL 10
```

The parallel sort splits the array in two and gives each half to a new thread. Each of those
threads splits again, and so on, `THREAD_LEVEL` times. After that, each thread sorts its piece
normally (sequentially).

| Depth | Threads created in total | Threads doing the final sorting |
|---:|---:|---:|
| 0 | 1 | 1 (so it is basically the sequential sort) |
| 1 | 3 | 2 |
| 2 | 7 | 4 |
| 3 | 15 | 8 |
| 10 (original) | 2047 | 1024 |

Formula: total threads = 2^(depth+1) − 1, and threads doing the final sorting = 2^depth.
(The formula in `Notes.md`, 2^depth + 1, is only right for depth 1.)

Our laptops have 4 to 8 CPUs, so depth 10 creates far more threads than CPUs. That is probably
why the parallel version is slow. This experiment checks that.

---

## Before you start (do this once)

Run everything from the project folder, in **one terminal** (do not close it between steps).

1. Plug the laptop into power. Close the browser and other heavy programs. Do not use the
   computer while the experiment runs.

2. Go to the project folder and update your branch:
   ```bash
   cd M2R-ParallelQuicksort
   git pull
   ```

3. Create the output folder and remember its name in the variable `OUT`:
   ```bash
   OUT=data/$(hostname)_$(date +%F)
   mkdir -p $OUT
   echo $OUT
   ```
   If you close the terminal, run these lines again before continuing.

4. Look at your machine and save its description:
   ```bash
   nproc
   lscpu -e=CPU,CORE
   lscpu > $OUT/machine_info.txt
   ```
   - `nproc` prints how many CPUs (logical cores) you have. **Write this number down**, you need
     it in Experiment 2.
   - `lscpu -e=CPU,CORE` shows which CPU belongs to which physical core. Example (Abdel's laptop):
     CPUs 0–3 are on 4 different physical cores, CPUs 4–7 are their "twins" (hyper-threads) on the
     same 4 cores. So 8 CPUs here means 4 real cores × 2.

---

## Experiment 1: thread depth

**Question:** how does the depth change the parallel sorting time? Is there a best value?

**Step 1.1:** copy and paste this whole block into the terminal:

```bash
echo "Depth,Size,Type,Time" > $OUT/thread_depth.csv
for depth in 0 1 2 3 4 6 8 10; do
  sed -i "s/^#define THREAD_LEVEL .*/#define THREAD_LEVEL $depth/" src/parallelQuicksort.c
  make -B -C src > /dev/null
  echo "Running depth $depth ..."
  for rep in $(seq 1 10); do
    for size in 10000 100000 1000000; do
      ./src/parallelQuicksort $size | awk -v d=$depth -v s=$size '/took/ {print d "," s "," $1 "," $4}' >> $OUT/thread_depth.csv
    done
  done
done
```

What each line does:
- `echo ... >` creates the CSV file with its header line.
- `for depth in ...` repeats everything for each depth value.
- `sed -i ...` changes the number on the `#define THREAD_LEVEL` line of the C file.
- `make -B -C src` recompiles the program with this new depth (`-B` forces a full rebuild).
- `for rep` / `for size`: 10 repetitions of the 3 sizes.
- `./src/parallelQuicksort $size` runs the sort. `awk` turns its 3 output lines
  (Sequential, Parallel, Built-in) into 3 CSV lines, and `>>` adds them to the file.

**Step 1.2:** put the original depth back and check the code is unchanged:

```bash
sed -i "s/^#define THREAD_LEVEL .*/#define THREAD_LEVEL 10/" src/parallelQuicksort.c
git diff src/
```

`git diff src/` must print **nothing**. If it prints something, run
`git checkout src/parallelQuicksort.c`.

**Step 1.3:** check the result file:

```bash
wc -l $OUT/thread_depth.csv
head $OUT/thread_depth.csv
```

You should get **721 lines** (1 header + 8 depths × 3 sizes × 10 repetitions × 3 algorithms).
The first lines look like `0,10000,Sequential,0.001206`.

---

## Experiment 2: number of cores

**Question:** does the parallel version get faster when it is allowed to use more CPUs?

We use `taskset -c 0-K`, which forces the program to run only on CPUs 0 to K. Example:
`taskset -c 0-1` = only 2 CPUs.

**Step 2.1:** rebuild the original program (depth 10, `-O0`):

```bash
make -B -C src
```

**Step 2.2:** choose the core counts. Use `1 2 4 8`, but **remove every value bigger than your
`nproc`**. Example: if `nproc` printed 4, use `1 2 4`.

**Step 2.3:** copy and paste this block (change `1 2 4 8` if needed):

```bash
echo "Cores,Size,Type,Time" > $OUT/cores.csv
for cores in 1 2 4 8; do
  echo "Running with $cores core(s) ..."
  for rep in $(seq 1 10); do
    for size in 10000 100000 1000000; do
      taskset -c 0-$((cores - 1)) ./src/parallelQuicksort $size | awk -v c=$cores -v s=$size '/took/ {print c "," s "," $1 "," $4}' >> $OUT/cores.csv
    done
  done
done
```

What changed compared with Experiment 1:
- No recompilation: the program is always the same.
- `taskset -c 0-$((cores - 1))` runs the program on CPUs 0 to cores−1 only
  (1 core → `0-0`, 2 → `0-1`, 4 → `0-3`, 8 → `0-7`).

**Step 2.4:** check the result file:

```bash
wc -l $OUT/cores.csv
head $OUT/cores.csv
```

With `1 2 4 8` you should get **361 lines** (1 + 4 × 3 × 10 × 3). With `1 2 4`: **271 lines**.

---

## Quick look at the results (optional, in R)

Only a first visual check, the real analysis comes later.

```r
library(ggplot2)
d <- read.csv("data/<your-folder>/thread_depth.csv")
ggplot(d, aes(x = Depth, y = Time, color = Type)) +
  geom_point() + geom_line(stat = "summary", fun = mean) +
  facet_wrap(~Size, scales = "free_y") + theme_minimal()

c <- read.csv("data/<your-folder>/cores.csv")
ggplot(c, aes(x = Cores, y = Time, color = Type)) +
  geom_point() + geom_line(stat = "summary", fun = mean) +
  facet_wrap(~Size, scales = "free_y") + theme_minimal()
```

Replace `<your-folder>` with the value printed by `echo $OUT`.

What to check:
- **Sequential** and **Built-in** times should stay about the same whatever the depth or the
  number of cores (they use only one thread). If they move a lot, the machine was busy: redo
  the run.
- **Parallel** is the curve we care about.

---

## Save and share the data

```bash
git add $OUT/machine_info.txt $OUT/thread_depth.csv $OUT/cores.csv
git commit -m "Thread depth and cores experiments"
git push
```

This pushes to your own branch. Add a few lines to the notes: date, machine (`nproc`, what
`lscpu -e` showed), and anything unusual that happened during the run.
