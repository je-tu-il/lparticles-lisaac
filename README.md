# lparticles — 100,000-Particle AVX2+FMA Physics Engine in LisaacΩ

**lparticles** simulates **100,000 particles** across **600 frames** in **20.32 ms (29,532.5 FPS, 0.034 ms/frame)** using **LisaacΩ**'s **COP (`-cop`)** actor model (8 active workers, zero manual locks) and AVX2+FMA SIMD vectorization.

---

## Visual Performance Comparison (100,000 particles × 600 frames)

```text
Throughput (FPS) — Higher is better
──────────────────────────────────────────────────────────────────────
lparticles (LisaacΩ -cop AVX2)  ████████████████████████████████████  29,532.5 FPS (20.3 ms)  [33.2x vs NumPy!]
NumPy (vectorized C)            █                                        888.8 FPS (675.1 ms)
```

| Engine | Time (600 frames) | FPS | ms / frame |
| :--- | :---: | :---: | :---: |
| **NumPy** *(vectorized C)* | 675.08 ms | 888.8 FPS | 1.125 ms |
| **`lparticles` (LisaacΩ `-cop` + AVX2)** | **20.32 ms** | **29,532.5 FPS** | **0.034 ms (33.2x)** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lparticles\lparticles.li -cop -hyper_boost -cc_option "-march=native -ffast-math" -q
.\projects\lparticles\lparticles.exe 100000 600
```
