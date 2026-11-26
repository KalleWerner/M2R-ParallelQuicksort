# Notes Project

## Reading the journal

### Directory roles :

- src directory :
> - Implementation
- data/ :
> This is where raw experimental data should go.

### Compilation and Execution 

To compile the project :
```bash
make -C src/
```

To run : 
```bash
./src/parallelQuicksort n
```
with n the size of the array to sort.

## Historical claim : Parallel is faster

## One local execution

### After compilation :

```bash
./src/parallelQuicksort 1000000
```
```bash
Sequential quicksort took: 0.150755 sec.
Parallel quicksort took: 0.147554 sec.
Built-in quicksort took: 0.124713 sec.
```
For n = 1000000 :
> Parallel implementation becomes faster than sequential implementation.

> On the other hand, the parallel implementation looses when it comes to smaller arrays.

----

## Research questions :
1- How does compiler optimization level (`-O0` vs `-O2`) affect execution time and the speed of parallel quicksort relative to sequential quicksort at each tested array size ?

2- How does restricting the CPU cores available to the program affect parallel execution time and speedup at a fixed array size and optimization level ?

3- At which measured array sizes is custom parallel quicksort faster or slower than custom sequential quicksort, and how consistent is this difference across repeated runs and sessions?

4- How many repetitions are needed to estimate the parallel time with acceptable precision ?
> Plan is to maybe observe how does the confidence interval changes.

## Experiment :

- Bash script to execute the code for an array of sizes : [ n1 , n2 , n3 , n4 , ... ], several times.

This script will be used to study the research questions mentioned before.


## Parallel code
Parallel part work the following way :

A new thread is created. Let's call it the root thread. This root thread is different from the main thread that is running.
This thread will select a **pivot**, then divide the array into 2 smaller arrays. Each array will be assigned to a new child thread. Each child thread will take care of its own part of the array. Each thread will keep creating children tasks as long as the depth  passed in the parameters is respected. 


## Some concepts :

- Timing boundaries : Difference between start time and end time calculated through lib C functions. We make sure to exclude the time needed for the creation of the input, and stuff like this in order to measure the exact time.

- Thread depth : It is not the number of threads, it is more like log( nb of threads ). If depth = 1, the root thread will create 2 children and that's it. So Nb of threads ( With the root included ) = ( 2 ^ depth ) + 1 .

## Machine


### Hardware and software

| Item | Observed value |
|---|---|
| Operating system | Ubuntu 24.04.5 LTS (Noble Numbat) |
| Kernel | Linux `7.0.0-38-generic` |
| Architecture | `x86_64` |
| CPU | 11th Gen Intel Core i7-1165G7 @ 2.80 GHz |
| RAM (`free -h`, rounded) | 15 GiB total; 9.0 GiB used; 6.3 GiB available |
| Default C compiler (`cc --version`) | GCC 13.3.0, Ubuntu package `13.3.0-6ubuntu2~24.04.1` |
| C library (`ldd --version`) | glibc 2.39, Ubuntu package `2.39-0ubuntu8.9` |




## Initial conditions for the baseline experiment (Step 2B)

Environment recorded on **7 November 2026 at 23:46:30 (UTC+01:00)**. The table describes the recorded machine conditions and the setup for reproducing the original experiment; it contains no new timing results.

| Setting | Initial condition |
|---|---|
| Compiler optimization | `-O0`: compiler optimization disabled |
| Processor | Intel Core i7-1165G7: 4 physical cores, 8 logical CPUs |
| Memory | 15 GiB total; about 10 GiB available when recorded |
| Operating system kernel | Linux `7.0.0-42-generic` |
| Array sizes | 100; 1,000; 10,000; 100,000; 1,000,000 elements |
| Repetitions | 5 process executions per size: 25 executions in total |
| Size order | Increasing sizes |
| Algorithm order | Custom sequential quicksort, custom parallel quicksort, then libc `qsort` |
| Random seed | Based on `time(NULL)`; not explicitly selected or recorded by the program |
| Thread creation depth | `THREAD_LEVEL=10`; this is a depth limit, not a worker count |



## Experiments and practical steps - reminder (9 November 2026)

This is a proposed work plan, not a record of completed experiments. The four research questions above guide the study. First reproduce the original experiment, then investigate additional factors in separate series.

### What experiments will we do?

| Study | What changes? | What stays fixed? | What will we learn? |
|---|---|---|---|
| A. Original reproduction (Step 2B) | Array size: 100, 1,000, 10,000, 100,000, 1,000,000; 5 executions per size | Original `-O0` build, increasing size order, original input generator and thread depth | Does the archived result also appear on this machine? |
| B. Size | Array size; repeated runs in separate sessions | One build and opt level | At which tested sizes does parallel help ? |
| C. Optimization comparison | `-O0` versus `-O2` | Source, selected sizes, CPU availability, and other compiler flags | Does optimization change runtimes and parallel speedup? |

Study B addresses question 3. Study E reuses repeated measurements from the other studies; it does not need a new C implementation. Define what counts as acceptable precision before the main collection, for example a confidence-interval half-width below 5% of mean parallel time. This percentage is a possible choice, not a course requirement. Use the pilot to plan a fixed main sample count; do not keep collecting only until a favorable result appears.

Keep the scope manageable: do not immediately test every combination of size, optimization level, and CPU count. Complete A and B first; then use a small selection of sizes for C and D if time permits.

## Simple experiments (12 November 2026)

Machine: `abdel-kader-HP-ProBook-650-G8-Notebook-PC`. 15 sizes, 5 runs each (75 runs per file, all complete, no errors).
Times are means in seconds. Speedup = mean Seq / mean Par.

### Experiment 1 - Array size (`-O0`)

Data: `data/abdel-kader-HP-ProBook-650-G8-Notebook-PC_2026-11-12/array_size_O0.txt`

| Size | Seq | Par | Libc | Speedup |
|---:|---:|---:|---:|---:|
| 100 | 0.000007 | 0.003885 | 0.000006 | 0.00 |
| 200 | 0.000015 | 0.005826 | 0.000014 | 0.00 |
| 500 | 0.000040 | 0.007652 | 0.000034 | 0.01 |
| 1000 | 0.000093 | 0.010663 | 0.000079 | 0.01 |
| 2000 | 0.000200 | 0.017014 | 0.000158 | 0.01 |
| 5000 | 0.000552 | 0.019478 | 0.000429 | 0.03 |
| 10000 | 0.001206 | 0.024095 | 0.001022 | 0.05 |
| 20000 | 0.002510 | 0.031579 | 0.002074 | 0.08 |
| 50000 | 0.006769 | 0.030243 | 0.005481 | 0.22 |
| 100000 | 0.014290 | 0.034256 | 0.011493 | 0.42 |
| 200000 | 0.027045 | 0.042474 | 0.023495 | 0.64 |
| 400000 | 0.063531 | 0.070779 | 0.049945 | 0.90 |
| 600000 | 0.089920 | 0.091316 | 0.073704 | 0.98 |
| 800000 | 0.120646 | 0.125705 | 0.099986 | 0.96 |
| 1000000 | 0.155498 | 0.144306 | 0.128625 | 1.08 |

### Experiment 2 - Compiler optimization (`-O2`)

Data: `data/abdel-kader-HP-ProBook-650-G8-Notebook-PC_2026-11-12/optimization_level_O2.txt`

| Size | Seq | Par | Libc | Speedup |
|---:|---:|---:|---:|---:|
| 100 | 0.000004 | 0.003374 | 0.000005 | 0.00 |
| 200 | 0.000009 | 0.004189 | 0.000010 | 0.00 |
| 500 | 0.000023 | 0.008294 | 0.000029 | 0.00 |
| 1000 | 0.000048 | 0.011722 | 0.000060 | 0.00 |
| 2000 | 0.000148 | 0.017289 | 0.000129 | 0.01 |
| 5000 | 0.000299 | 0.016831 | 0.000348 | 0.02 |
| 10000 | 0.000615 | 0.026013 | 0.000743 | 0.02 |
| 20000 | 0.001261 | 0.024239 | 0.001636 | 0.05 |
| 50000 | 0.003413 | 0.028551 | 0.004645 | 0.12 |
| 100000 | 0.006845 | 0.028822 | 0.009313 | 0.24 |
| 200000 | 0.013969 | 0.039758 | 0.019536 | 0.35 |
| 400000 | 0.027168 | 0.052823 | 0.038995 | 0.51 |
| 600000 | 0.041881 | 0.077511 | 0.059158 | 0.54 |
| 800000 | 0.056166 | 0.095760 | 0.080108 | 0.59 |
| 1000000 | 0.070997 | 0.120519 | 0.101893 | 0.59 |


The perl command will transform the .txt file into .csv files.

To transform into a graph :

First graph :

```R
df <- read.csv("data/abdel-kader-HP-ProBook-650-G8-Notebook-PC_2026-11-12/array_size_O0.csv", header=T, stringsAsFactors=T)
plot(df$Size, df$Time, main="Changing array size with O0" , col=c("red","blue","green")[df$Type])
legend("topleft", legend=c("Sequential", "Parallel" , "Built in" ), 
       fill = c("blue", "green" ,"red")
)
```

Second : 
```R
df <- read.csv("data/abdel-kader-HP-ProBook-650-G8-Notebook-PC_2026-11-12/optimization_level_O2.csv", header=T, stringsAsFactors=T)
plot(df$Size, df$Time, main="Changing array size with O2" , col=c("red","blue","green")[df$Type])
legend("topleft", legend=c("Sequential", "Parallel" , "Built in" ), 
       fill = c("blue", "green" ,"red")
)
```

