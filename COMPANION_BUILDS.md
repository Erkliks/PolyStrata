# Companion Kit Windows engine builds

Based on [upstream v0.2.20-poly.18](https://github.com/simplexai-labs/PolyStrata/tree/v0.2.20-poly.18) at 1d358f5cc985e559ff9ec0517c23836cb659e4a5. This community branch ports the cold prefill and staged KV restore changes from [#1332](https://github.com/simplexai-labs/PolyStrata/pull/1332) and [#1348](https://github.com/simplexai-labs/PolyStrata/pull/1348). A forced demotion can refill the expert cache even when no blocks were released. The DP4A override is opt-in.

Build from a Windows x64 MSVC developer shell with Ninja and CMake. Use a separate output directory per row. Set the listed options in addition to the base command.

```
cmake -S engine -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DSTRATA_BUILD_TESTS=OFF <options>
cmake --build build --target strata-poly
```

For NVIDIA use -DSTRATA_ENABLE_CUDA=ON and -DCMAKE_CUDA_ARCHITECTURES=<SM>. CUDA 13.0.88 and MSVC 19.44 were used for SM75 and above. Native kernels are the default.

| Asset suffix | Target | Additional options |
|---|---|---|
| dp4a | GTX 16 SM75 | -DSTRATA_POLY_MMQ=ON -DSTRATA_GGML_DIR=<absolute-path-to-engine/third_party/strata-llama> -DCMAKE_CUDA_FLAGS=-DSTRATA_FORCE_DP4A |
| rtx20-sm75 | RTX 20 SM75 | MMQ off |
| sm86 | RTX 30 SM86 | MMQ off |
| rtx40-sm89 | RTX 40 SM89 | MMQ off |
| rtx50-sm120 | RTX 50 SM120 | MMQ off |
| experimental-sm61 | Pascal SM61 | CUDA 12.9.86, -DSTRATA_EXPERIMENTAL_SM60=ON, MMQ off |

For AMD use the HIP compiler options in terminal/tools/hip/build_windows.bat with ROCm 10.2.0a20260930, STRATA_PORTABLE=ON, STRATA_NATIVE_EXPERTS=ON, STRATA_BUILD_SPLIT=OFF and the following CMAKE_HIP_ARCHITECTURES lists.

| Asset suffix | Targets |
|---|---|
| gfx1102 | gfx1100, gfx1101, gfx1102 |
| experimental-rdna2 | gfx1030, gfx1031, gfx1032 |
| experimental-rdna4 | gfx1200, gfx1201 |

Diagnostic paths in release copies are normalized without changing the executable code sections. Check SHA256SUMS.txt before use. The binaries require matching runtime libraries. CUDA 12 needs cuBLAS 12. AMD requires the corresponding ROCm device libraries. A successful build alone does not establish hardware compatibility. Only profiles listed in the [Companion Kit](https://github.com/Erkliks/PolyStrata-Companion-Kit) are offered automatically.
