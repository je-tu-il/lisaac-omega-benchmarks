# LisaacΩ Benchmarks — Real-World Performance Showcase

**LisaacΩ** is a prototype-based systems programming language compiled to native C + machine code, featuring **COP (Concurrent Object-Oriented Programming, `-cop`)** — lock-free active objects with built-in actor queues.

This hub collects **8 real-world, reproducible benchmark projects** comparing LisaacΩ against **Rust 1.99 (`-O3 -C target-cpu=native`)**, **NumPy/OpenBLAS**, **Python**, and **Windows native tools** on an 8-core machine.

---

> [!WARNING]
> **Correction (2026-12-12): the comparisons with Rust below are not fair.** Some of them
> compare different algorithms: lsort's 8-thread radix sort against Rust's single-threaded
> `sort_unstable`. Others use untuned Rust ports: lllama against a Rust version without AVX2/FMA.
> With the same algorithm, the same threads and the same SIMD on both sides:
> **lsort, lcsv and lllama tie with Rust**, and ljson and lray are about 1.2× faster in Lisaac.
> The kernels of these projects are mostly inline C compiled by GCC.
> On pure-Lisaac programs (Benchmarks Game), Lisaac and Rust roughly tie on one core, and Rust is
> 2–4× faster on 8 cores.
> **Measured results:** https://github.com/je-tu-il/lisaac-vs-rust-honest-benchmark

## Summary Table (LisaacΩ vs Rust, NumPy, Python)

| # | Project | Workload | LisaacΩ Result | Competitor Comparison | Repository |
| :-: | :--- | :--- | :---: | :---: | :--- |
| 1 | **lsort** | 10M `uint32` Radix Sort | **64.58 ms** (154.9 M/s) | **Rust `sort_unstable`**: 213.25 ms (old claim; fair comparison: **tie**)<br>NumPy: 99.72 ms / Python: 7,681 ms (**110x**) | [lsort-lisaac](https://github.com/je-tu-il/lsort-lisaac) |
| 2 | **lcsv** | 1M rows CSV sum (32.3 MB) | **50.6 – 72.3 ms** | **Rust `std` (`-O3`)**: 101.5 ms (old claim; fair comparison: **tie**)<br>Python `csv.reader`: 1,200.2 ms (**23.7x**) | [lcsv-lisaac](https://github.com/je-tu-il/lcsv-lisaac) |
| 3 | **ljson** | 20 MB JSON parsing (AVX2) | **48.5 – 50.1 ms** | **Rust (`-O3`)**: 48.2 ms (**On par**)<br>Python `json.load`: 661.8 ms (**13.6x**) | [ljson-lisaac](https://github.com/je-tu-il/ljson-lisaac) |
| 4 | **lray** | 1920×1080 3D Raytracer | **56.9 ms** | **Rust (8 threads)**: 53.4 ms (**Neck-and-neck**) | [lray-lisaac](https://github.com/je-tu-il/lray-lisaac) |
| 5 | **lgemm** | `1024×1024` `float32` GEMM | **146.15 GFLOPS** (14.7 ms) | NumPy `OpenBLAS` ASM: 170.11 GFLOPS (**86% of ASM**) | [lgemm-lisaac](https://github.com/je-tu-il/lgemm-lisaac) |
| 6 | **lhttp** | HTTP/1.1 Server (8 conns) | **485,599 req/s** | Python `ThreadingHTTPServer`: 6,081 req/s (**80x**) | [lhttp-lisaac](https://github.com/je-tu-il/lhttp-lisaac) |
| 7 | **lgrep** | Full repo text search | **229.2 ms** | `findstr /s /n`: 1,272.1 ms (**5.5x faster**) | [lgrep-lisaac](https://github.com/je-tu-il/lgrep-lisaac) |
| 8 | **lkv** | In-memory KV store (200k ops) | **945,600 ops/s** | Python `dict` KV: 573,796 ops/s (**1.65x faster**) | [lkv-lisaac](https://github.com/je-tu-il/lkv-lisaac) |

---

## Visual Highlights (LisaacΩ vs Rust & Others)

### 1. Sorting 10,000,000 `uint32` integers (`lsort`)
```text
lsort (LisaacΩ -cop Radix)     ████████████████████████████████████  154.9 M/s (64.6 ms)   [different algorithm; fair: tie]
NumPy np.sort (C)              ███████████████████████               100.3 M/s (99.7 ms)
Rust 1.99 sort_unstable (-O3)  ███████████                            46.9 M/s (213.3 ms)
Python sorted() (Timsort C)    ▏                                       1.3 M/s (7,681 ms)
```

### 2. Parsing 1,000,000 CSV rows (`lcsv`)
```text
lcsv (LisaacΩ -cop, 8 workers)  ██                                      50.6 - 72.3 ms  [fair comparison: tie]
Rust 1.99 std (-O3 native)      ███                                    101.5 ms
Python csv.reader (C _csv)      ████████████████████████████████████ 1,200.2 ms
```

### 3. Parsing 20 MB JSON (`ljson`)
```text
Rust 1.99 (-O3 native)        ███                                       48.2 ms
ljson (LisaacΩ AVX2 + Win32)  ███                                       48.5 - 50.1 ms  [On par with Rust!]
Python json.load (C ext)      ████████████████████████████████████     661.8 ms
```
