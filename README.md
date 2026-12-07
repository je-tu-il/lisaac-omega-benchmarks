# LisaacΩ Benchmarks — Real-World Performance Showcase

**LisaacΩ** is a prototype-based systems programming language compiled to native C + machine code, featuring **COP (Concurrent Object-Oriented Programming, `-cop`)** — lock-free active objects with built-in actor queues.

This hub collects **8 real-world, reproducible benchmark projects** comparing LisaacΩ against established tools and C-backed runtimes on an 8-core Windows machine.

---

## Summary Table

| # | Project | Workload | LisaacΩ Result | Baseline Comparison | Speedup | Repository |
| :-: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | **lgrep** | Full repo text search | **229.2 ms** | `findstr /s /n`: 1,272.1 ms | **5.5x faster** | [lgrep-lisaac](https://github.com/je-tu-il/lgrep-lisaac) |
| 2 | **ljson** | 20 MB JSON parsing (AVX2) | **48.5 ms** | Python `json.load` (C): 661.8 ms | **13.6x faster** | [ljson-lisaac](https://github.com/je-tu-il/ljson-lisaac) |
| 3 | **lray** | 1920×1080 3D Raytracer | **56.9 ms** | ~36.4M pixels/sec | **~500x vs Python** | [lray-lisaac](https://github.com/je-tu-il/lray-lisaac) |
| 4 | **lhttp** | HTTP/1.1 Server (8 conns) | **485,599 req/s** | Python `ThreadingHTTPServer`: 6,081 req/s | **80x faster** | [lhttp-lisaac](https://github.com/je-tu-il/lhttp-lisaac) |
| 5 | **lcsv** | 1M rows CSV sum (32.3 MB) | **50.6 ms** | Python `csv.reader` (C): 1,200.2 ms | **23.7x faster** | [lcsv-lisaac](https://github.com/je-tu-il/lcsv-lisaac) |
| 6 | **lkv** | In-memory KV store (200k ops) | **945,600 ops/s** | Python `dict` KV: 573,796 ops/s | **1.65x faster** | [lkv-lisaac](https://github.com/je-tu-il/lkv-lisaac) |
| 7 | **lgemm** | `1024×1024` `float32` GEMM | **146.15 GFLOPS** | NumPy `OpenBLAS` ASM: 170.11 GFLOPS | **86% of ASM** | [lgemm-lisaac](https://github.com/je-tu-il/lgemm-lisaac) |
| 8 | **lsort** | 10M `uint32` Radix Sort | **69.51 ms** (143.9 M/s) | NumPy `np.sort`: 99.72 ms / Python: 7,681 ms | **1.43x vs NumPy / 110x vs Python** | [lsort-lisaac](https://github.com/je-tu-il/lsort-lisaac) |

---

## Visual Highlights

### 1. Sorting 10,000,000 `uint32` integers (`lsort`)
```text
lsort (LisaacΩ -cop Radix)  ████████████████████████████████████  143.9 M/s (69.5 ms)   [Beats NumPy!]
NumPy np.sort (C)           █████████████████████████             100.3 M/s (99.7 ms)
Python sorted() (Timsort C) ▏                                       1.3 M/s (7,681 ms)
```

### 2. Parsing 1,000,000 CSV rows (`lcsv`)
```text
lcsv (LisaacΩ -cop, 8 workers)  ██                                      50.6 ms  [23.7x faster!]
Python csv.reader (C _csv)      ████████████████████████████████████ 1,200.2 ms
```

### 3. Parsing 20 MB JSON (`ljson`)
```text
ljson (LisaacΩ AVX2 + Win32)  ███                                      48.5 ms  [13.6x faster!]
Python json.load (C ext)      ████████████████████████████████████    661.8 ms
```

### 4. Matrix Multiplication `1024×1024` `float32` (`lgemm`)
```text
NumPy (OpenBLAS ASM)       ████████████████████████████████████  170.1 GFLOPS (12.6 ms)
lgemm (LisaacΩ -cop AVX2)  ███████████████████████████████       146.2 GFLOPS (14.7 ms)  [86% of hand-tuned ASM!]
```

---

## Why LisaacΩ?

- **Zero-overhead compilation**: Compiles directly to optimized C (`-hyper_boost` = `-O3`, `-cc_option "-march=native"`).
- **Lock-free concurrency (`-cop`)**: Active objects (`- name := Worker`) run in isolated universes with FIFO message queues — **no mutexes, no data races, no manual thread management**.
- **Seamless C/SIMD interop**: Embed AVX2/FMA intrinsics or Win32/POSIX system calls directly inside clean prototype-oriented code.
