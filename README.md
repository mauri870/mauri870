## Mauri de Souza Meneguzzo

[mauri870.com](https://mauri870.com) | [linkedin](https://linkedin.com/in/mauri870)

Senior Software Engineer at Elastic, Go Code Owner, and open source contributor focused on low-level systems, runtimes, compilers and operating systems.

---

## Astrophysics

I'm an [independent researcher](https://orcid.org/0009-0000-0032-3262) working at the intersection of astrophysics and high-performance computing. I search astronomical archives for overlooked discoveries, from hidden stellar companions and eclipsing binaries to supernovae and minor planets. I also develop open-source, GPU-accelerated software for astronomical discovery.

### Research

- Gaia DR4: a catalogue of 3,597 transient candidates away from the Galactic plane ([preprint](https://doi.org/10.5281/zenodo.25661024))
- Gaia DR4 4564082117047450624: a supernova candidate of June 2017 with a peak of magnitude 18 ([preprint](https://doi.org/10.5281/zenodo.25512687))
- AT 2018arz: a Type II supernova in a MaNGA spectrum of April 2018 ([preprint](https://doi.org/10.5281/zenodo.25561202))
- 4XMM J052858.4−670946: a candidate 97.84 s X-ray pulsar in a Be/X-ray binary in the Large Magellanic Cloud ([preprint](https://doi.org/10.5281/zenodo.25460313))
- Gaia DR4 5101004774810115328: a possible CSM-interacting supernova ([preprint](https://doi.org/10.5281/zenodo.25432435))
- J223715.04-013702.3: a supernova of August 2011 in a BOSS galaxy spectrum consistent with Type Ia ([preprint](https://doi.org/10.5281/zenodo.25331610))
- Gaia DR4 6683468501312694784: a candidate polar with a 90.8 min period([preprint](https://doi.org/10.5281/zenodo.25560676))
- CXOU J125058.1−063407: a fast X-ray transient candidate near NGC 4731 ([preprint](https://doi.org/10.5281/zenodo.25432926))
- Two uncatalogued moving objects in Nancy Grace Roman Space Telescope commissioning images ([preprint](https://doi.org/10.5281/zenodo.25047554))
- (41555) 2000 RT53: a precovery image from 1995 ([preprint](https://doi.org/10.5281/zenodo.25201306))
- EC 22081−1916: a fast-rotating hot subdwarf with a cool companion and a 979-day Gaia orbit ([preprint](https://doi.org/10.5281/zenodo.24987285))
- TIC 280866395: an eclipsing low-mass binary weighed with its Gaia DR4 astrometric orbit ([preprint](https://doi.org/10.5281/zenodo.24987179))
- HD 170312 is a bright eclipsing binary with a period of 68.95 days ([preprint](https://doi.org/10.5281/zenodo.24807932), [code](https://github.com/mauri870/hd170312))
- BD+66 1046: a red giant eclipsed by an M dwarf in a 28.3-day Gaia DR3 orbit ([preprint](https://doi.org/10.5281/zenodo.24193563))

### Software

- **Planetes**: GPU-accelerated shift-and-stack searches for faint moving objects in astronomical image sequences. ([code](https://github.com/mauri870/planetes))
- **TransitGPU**: GPU-accelerated BLS and TLS algorithms for exoplanet transit detection. ([preprint](https://github.com/mauri870/transitgpu/blob/main/paper/main.pdf), [code](https://github.com/mauri870/transitgpu))
- **Wobbler**: Models orbital motion and its impact on Gaia astrometric solutions. ([code](https://github.com/mauri870/wobbler))
- **Velociraptor**: A GPU-accelerated drop-in replacement for TRICERATOPS that estimates exoplanet transit false-positive probabilities using exact transit light curves. ([preprint](https://github.com/mauri870/velociraptor/blob/main/paper/main.pdf), [code](https://github.com/mauri870/velociraptor))

## Go / Golang

Contributor and [Code Owner](https://dev.golang.org/owners#:~:text=mauri870,-syscall) to the Go programming language [go.mauri870.com](https://go.mauri870.com).

- Runtime internals
- Assembler support and architecture-specific assembly routines
- Newer features for modern ARM64 cores (Neoverse V2/V3+)
- 128-bit atomics support for the Go standard library (targeting Go 1.28)
- Timer precision, scheduling latency and runtime performance
- [loopvec](https://github.com/mauri870/loopvec), a prototype SIMD autovectorizer for Go loops

## LLVM

- Compiler-rt/ThreadSanitizer (tsan) support for Go

## OpenTelemetry

- Elastic components in the [Collector contrib repository](https://github.com/open-telemetry/opentelemetry-collector-contrib)

## Elastic

Senior Software Engineer on the Logstash Data Processing team.
Building the compiler and execution engine behind Streams, Elastic's next-generation unified serverless platform for data ingestion and processing.

Previously on the Ingest team (Beats / Elastic Agent / EDOT), focused on migrating to an OpenTelemetry component/collector architecture.

---

## Project Showcase

Some of my personal projects:

<details>
  <summary>Projects</summary>
  
| | |
|---|---|
| [linux-kernel](https://github.com/mauri870/linux-kernel) | My daily driver custom gaming kernel with patches and optimizations |
| [loopvec](https://github.com/mauri870/loopvec) | SIMD autovectorizer for Go loops |
| [syscall](https://github.com/mauri870/syscall) | Test a Linux system call from the command line |
| [linux.mauri870.com](https://linux.mauri870.com) | The most recent Linux release running in the browser |
| [redis-evaljs](https://github.com/mauri870/redis-evaljs) | EVALJS: Executes ECMAScript 2025 in Redis/Valkey with embedded QuickJS |
| [plan9.mauri870.com](https://plan9.mauri870.com) | Try Plan9 legacy directly from your browser |
| [9front](https://github.com/mauri870/9front) | 9front diskless VM |
| [llvm-calc](https://github.com/mauri870/llvm-calc) | A small arithmetic language with a LLVM-based compiler |
| [tensor](https://github.com/mauri870/tensor) | A fork of gorgonia/tensor with autovectorized SIMD kernels generated by loopvec |
| [gomodmerge](https://github.com/mauri870/gomodmerge) | Prototype to automatically resolve semantic merge conflicts in go.mod and go.sum files |
| [crayon](https://github.com/mauri870/crayon) | A CPU Emulator for the CRAY-1 supercomputer |
| [factorio.mauri870.com](https://factorio.mauri870.com) | An interactive map of my most recent Factorio base |
| [cats-vs-dogs](https://github.com/mauri870/kaggle-cats-vs-dogs-redux) | My solution for the Kaggle Cats vs Dogs Redux (2016), placing 51st out of 1,400 teams |
| [prison](https://github.com/mauri870/prison) | Axelrod Iterated Prisoner's Dilemma tournament with assembly strategies running on a custom vm |
| [alien](https://github.com/mauri870/alien/tree/4.x-amd-hip-port) | Port of the ALIEN simulation software from CUDA to ROCm/HIP |
| [vulkanfs](https://github.com/mauri870/vulkanfs) | FUSE filesystem that lives in VRAM, implemented over Vulkan |
| [raft-sqlite](https://github.com/mauri870/raft-sqlite) | SQLite backend for hashicorp/raft |
| [doomgeneric](https://github.com/mauri870/doomgeneric/tree/plan9) | Doom ported to Plan 9 |
| [pulsar](https://github.com/mauri870/pulsar) | Highly parallel MapReduce engine with a JavaScript runtime |
| [VoxelSpace9](https://github.com/mauri870/VoxelSpace9) | Voxel Space engine implemented in Plan 9 |
  
</details>
