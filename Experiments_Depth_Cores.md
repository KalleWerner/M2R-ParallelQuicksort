# Next experiments: thread depth and number of cores

Two experiments. Each one changes **one thing** and measures the sorting times:

1. **Thread depth**: how many times the parallel sort splits its work between threads (0 to 10).
2. **Number of cores**: how many CPUs the program may use (1, 2, 4, 8).

Each experiment takes a few minutes and creates **one CSV file** for the statistical analysis.

## Before you start

- Plug the laptop into power and close the other programs (browser, etc.).
- Don't use the computer while an experiment runs.
- Open a terminal in the project folder:
  ```bash
  cd M2R-ParallelQuicksort
  ```

## Experiment 1: thread depth

Copy and paste this whole block into the terminal, then wait until the prompt comes back:

```bash
OUT=data/$(hostname)_$(date +%F); mkdir -p $OUT; lscpu > $OUT/machine_info.txt
echo "Depth,Size,Type,Time" > $OUT/thread_depth.csv
for depth in 0 1 2 3 4 6 8 10; do
  echo "Depth $depth ..."
  sed -i "s/^#define THREAD_LEVEL .*/#define THREAD_LEVEL $depth/" src/parallelQuicksort.c
  make -B -C src > /dev/null
  for rep in $(seq 1 10); do
    for size in 10000 100000 1000000; do
      ./src/parallelQuicksort $size | awk -v d=$depth -v s=$size '/took/ {print d "," s "," $1 "," $4}' >> $OUT/thread_depth.csv
    done
  done
done
git checkout src/parallelQuicksort.c
```

What it does: for each depth, it sets the depth in the code, recompiles, and sorts arrays of
10 000, 100 000 and 1 000 000 numbers 10 times each. The last line puts the code back as it was.

Result: `data/<your-machine>_<date>/thread_depth.csv`

## Experiment 2: number of cores

Copy and paste this whole block:

```bash
OUT=data/$(hostname)_$(date +%F); mkdir -p $OUT
make -B -C src > /dev/null
echo "Cores,Size,Type,Time" > $OUT/cores.csv
for cores in 1 2 4 8; do
  if [ $cores -gt $(nproc) ]; then continue; fi
  echo "Cores $cores ..."
  for rep in $(seq 1 10); do
    for size in 10000 100000 1000000; do
      taskset -c 0-$((cores - 1)) ./src/parallelQuicksort $size | awk -v c=$cores -v s=$size '/took/ {print c "," s "," $1 "," $4}' >> $OUT/cores.csv
    done
  done
done
```

What it does: it runs the original program while `taskset` lets it use only 1, then 2, 4 and
8 CPUs. If your laptop has fewer than 8 CPUs, the larger values are skipped automatically.

Result: `data/<your-machine>_<date>/cores.csv`

## Send the results

```bash
git add data/
git commit -m "Thread depth and cores experiments"
git push
```

## What is in the CSV files

One line per measurement:

| Column | Meaning |
|---|---|
| `Depth` or `Cores` | the value we changed |
| `Size` | number of elements sorted |
| `Type` | `Sequential`, `Parallel` or `Built-in` (the C library's sort) |
| `Time` | time in seconds |

`Parallel` is the one we study. `Sequential` and `Built-in` use only one thread, so their times
should not change much with depth or cores. If they do, the computer was busy, so redo the run.
