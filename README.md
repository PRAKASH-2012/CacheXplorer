# Cache Memory Mapping & Performance Analysis Simulator

## Live Demo

[Open CacheXplorer](https://prakash-2012.github.io/CacheXplorer/)

## Overview

An interactive simulation of CPU cache memory with real-time performance analysis,
supporting all major cache mapping strategies and eviction policies.

## Features

### Cache Mapping Types
- **Direct Mapped** — Each memory block maps to exactly one cache line (index = addr mod sets)
- **2-Way Set Associative** — Two lines per set, best balance of speed and flexibility
- **4-Way Set Associative** — Four lines per set, higher hit rate
- **Fully Associative** — Any block maps to any cache line, maximum flexibility

### Eviction Policies
- **LRU (Least Recently Used)** — Evicts the line not accessed for the longest time
- **FIFO (First In, First Out)** — Evicts the oldest loaded line regardless of usage
- **Random** — Randomly selects a victim line

### Write Policies
- **Write-Back** — Dirty bit set; data written to memory only on eviction
- **Write-Through** — Writes propagate immediately to main memory

### Address Decomposition
For a 32-bit address:
```
[ TAG bits ][ INDEX bits ][ BLOCK OFFSET bits ]
```
- **Offset bits** = log₂(block size)
- **Index bits** = log₂(number of sets)
- **Tag bits** = 32 − offset bits − index bits

### Performance Metrics
- **Hit Rate** — Percentage of accesses found in cache
- **Miss Rate** — Percentage requiring main memory access
- **AMAT** — Average Memory Access Time = Hit_Time + Miss_Rate × Miss_Penalty
- **Bandwidth** — Data transferred (hits × block size)

## How to Use

1. **Open `index.html`** in any modern browser (Chrome, Firefox, Edge, Safari)
2. **Configure cache** using the left panel controls
3. **Auto Simulate** — runs a built-in workload demonstrating spatial/temporal locality
4. **Manual Access** — type any hex address (e.g. `0x1A3F`) or decimal and press Enter
5. **Monitor** — watch the cache table, access log, minimap, and performance bars update in real time

## Simulation Workload (Auto Mode)

The built-in workload demonstrates multiple memory access patterns:
- **Spatial locality** — sequential addresses close together
- **Temporal locality** — repeated access to the same addresses  
- **Strided access** — fixed-stride addresses (common in array loops)
- **Random access** — demonstrates worst-case for direct mapping

## Files

```
cache-sim/
├── index.html    — Main simulation page (self-contained, no build step)
└── README.md     — This file
```

No dependencies, no build step. Just open `index.html` and run.

## Browser Requirements

Modern browser with ES6+ support. Google Fonts loaded from CDN (optional, degrades gracefully).
