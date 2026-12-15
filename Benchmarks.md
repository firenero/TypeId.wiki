[BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) is used for all benchmarking done for this library. It's used extensively to make comparisons to competitors, as well as for benchmarking different approaches used in this library.

All benchmarks are reproducible and can be found in the [TypeId.Benchmarks](https://github.com/firenero/TypeId/tree/main/src/FastIDs.TypeId/TypeId.Benchmarks) project.

## Comparison with competitor libraries

These benchmarks compare FastIDs.TypeId with three other .NET implementations of TypeId.

1. [TenCoKaciStromy/typeid-dotnet](https://github.com/TenCoKaciStromy/typeid-dotnet) (`TcKs.TypeId` 1.3.0)
2. [cbuctok/typeId](https://github.com/cbuctok/typeId) (`Evgreg.TypeId` 1.0.3)
3. [rmja/TypeSafeId](https://github.com/rmja/TypeSafeId) (`TypeSafeId` 2.0.0)

The [TypeId.Benchmarks/LibraryComparison](https://github.com/firenero/TypeId/tree/3d8b8c386ee2140d6cd39b4769f3974622d733dc/src/FastIDs.TypeId/TypeId.Benchmarks/LibraryComparison) benchmarks ran in Release mode with the code in commit [3d8b8c3](https://github.com/firenero/TypeId/tree/3d8b8c386ee2140d6cd39b4769f3974622d733dc).

Times and managed allocations are per operation. For each prefix length and runtime, the first FastIDs method is the baseline. A lower `Ratio` means less time per operation. A dash in `Allocated` means BenchmarkDotNet measured no managed allocation. When the baseline allocates nothing, `Alloc Ratio` is undefined.

**Empty prefixes.** TcKs 1.3.0 formats an empty prefix with a leading underscore. It rejects the plain 26-character ID used here. For that input, `Parse` throws and `TryParse` returns `false`. The tables mark these cases as N/A in the parsing and query benchmarks.

### ID generation

Each operation creates one new TypeId. `FastIdsBenchmark` validates the prefix and `FastIdsNoCheckBenchmark` skips that check. TypeSafeId sets the prefix once per entity type during setup. The benchmark does not call `ToString()`.

#### .NET 10

```
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
AMD Ryzen 9 7950X3D 4.20GHz, 1 CPU, 32 logical and 16 physical cores
.NET SDK 10.0.204
  [Host]     : .NET 10.0.8 (10.0.8, 10.0.826.23019), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 10.0.8 (10.0.8, 10.0.826.23019), X64 RyuJIT x86-64-v4
```

```
                  Method | PrefixLength |      Mean |    Error |   StdDev | Ratio | RatioSD |   Gen0 | Allocated | Alloc Ratio |
------------------------ |------------- |----------:|---------:|---------:|------:|--------:|-------:|----------:|------------:|
        FastIdsBenchmark |            0 |  64.73 ns | 1.731 ns | 5.103 ns |  1.01 |    0.12 |      - |         - |          NA |
 FastIdsNoCheckBenchmark |            0 |  61.63 ns | 1.204 ns | 1.126 ns |  0.96 |    0.08 |      - |         - |          NA |
     TypeSafeIdBenchmark |            0 |  82.24 ns | 1.671 ns | 2.746 ns |  1.28 |    0.12 |      - |         - |          NA |
           TcKsBenchmark |            0 | 173.71 ns | 3.496 ns | 5.937 ns |  2.70 |    0.25 | 0.0052 |     272 B |          NA |
        CbuctokBenchmark |            0 | 184.09 ns | 3.652 ns | 6.201 ns |  2.86 |    0.27 | 0.0086 |     432 B |          NA |
                         |              |           |          |          |       |         |        |           |             |
        FastIdsBenchmark |            5 |  59.93 ns | 1.046 ns | 1.074 ns |  1.00 |    0.02 |      - |         - |          NA |
 FastIdsNoCheckBenchmark |            5 |  57.19 ns | 0.961 ns | 0.899 ns |  0.95 |    0.02 |      - |         - |          NA |
     TypeSafeIdBenchmark |            5 |  80.22 ns | 1.623 ns | 1.870 ns |  1.34 |    0.04 |      - |         - |          NA |
           TcKsBenchmark |            5 | 178.24 ns | 3.555 ns | 7.182 ns |  2.98 |    0.13 | 0.0055 |     280 B |          NA |
        CbuctokBenchmark |            5 | 180.70 ns | 3.626 ns | 5.537 ns |  3.02 |    0.10 | 0.0086 |     432 B |          NA |
                         |              |           |          |          |       |         |        |           |             |
        FastIdsBenchmark |           15 |  60.77 ns | 0.686 ns | 0.642 ns |  1.00 |    0.01 |      - |         - |          NA |
 FastIdsNoCheckBenchmark |           15 |  56.30 ns | 0.836 ns | 0.698 ns |  0.93 |    0.01 |      - |         - |          NA |
     TypeSafeIdBenchmark |           15 |  83.24 ns | 1.380 ns | 1.843 ns |  1.37 |    0.03 |      - |         - |          NA |
           TcKsBenchmark |           15 | 175.48 ns | 3.475 ns | 6.442 ns |  2.89 |    0.11 | 0.0060 |     304 B |          NA |
        CbuctokBenchmark |           15 | 190.35 ns | 3.781 ns | 7.723 ns |  3.13 |    0.13 | 0.0086 |     432 B |          NA |
                         |              |           |          |          |       |         |        |           |             |
        FastIdsBenchmark |           63 |  61.59 ns | 0.615 ns | 0.514 ns |  1.00 |    0.01 |      - |         - |          NA |
 FastIdsNoCheckBenchmark |           63 |  57.50 ns | 0.742 ns | 0.658 ns |  0.93 |    0.01 |      - |         - |          NA |
     TypeSafeIdBenchmark |           63 |  83.58 ns | 1.656 ns | 2.094 ns |  1.36 |    0.04 |      - |         - |          NA |
           TcKsBenchmark |           63 | 194.36 ns | 3.799 ns | 4.375 ns |  3.16 |    0.07 | 0.0079 |     400 B |          NA |
        CbuctokBenchmark |           63 | 184.59 ns | 3.690 ns | 5.292 ns |  3.00 |    0.09 | 0.0086 |     432 B |          NA |
```

<details>
<summary><strong>.NET 8 benchmark results</strong></summary>

```
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
AMD Ryzen 9 7950X3D 4.20GHz, 1 CPU, 32 logical and 16 physical cores
.NET SDK 10.0.204
  [Host]     : .NET 8.0.34 (8.0.34, 8.0.3426.52217), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 8.0.34 (8.0.34, 8.0.3426.52217), X64 RyuJIT x86-64-v4
```

```
                  Method | PrefixLength |      Mean |    Error |   StdDev | Ratio | RatioSD |   Gen0 | Allocated | Alloc Ratio |
------------------------ |------------- |----------:|---------:|---------:|------:|--------:|-------:|----------:|------------:|
        FastIdsBenchmark |            0 |  48.48 ns | 0.337 ns | 0.299 ns |  1.00 |    0.01 |      - |         - |          NA |
 FastIdsNoCheckBenchmark |            0 |  50.48 ns | 0.997 ns | 1.066 ns |  1.04 |    0.02 |      - |         - |          NA |
     TypeSafeIdBenchmark |            0 |  69.84 ns | 1.388 ns | 2.395 ns |  1.44 |    0.05 |      - |         - |          NA |
           TcKsBenchmark |            0 | 158.43 ns | 2.602 ns | 2.434 ns |  3.27 |    0.05 | 0.0052 |     272 B |          NA |
        CbuctokBenchmark |            0 | 168.21 ns | 2.970 ns | 2.778 ns |  3.47 |    0.06 | 0.0086 |     432 B |          NA |
                         |              |           |          |          |       |         |        |           |             |
        FastIdsBenchmark |            5 |  48.14 ns | 0.262 ns | 0.232 ns |  1.00 |    0.01 |      - |         - |          NA |
 FastIdsNoCheckBenchmark |            5 |  50.02 ns | 1.025 ns | 1.849 ns |  1.04 |    0.04 |      - |         - |          NA |
     TypeSafeIdBenchmark |            5 |  69.29 ns | 1.360 ns | 1.815 ns |  1.44 |    0.04 |      - |         - |          NA |
           TcKsBenchmark |            5 | 157.10 ns | 3.115 ns | 3.333 ns |  3.26 |    0.07 | 0.0055 |     280 B |          NA |
        CbuctokBenchmark |            5 | 176.40 ns | 1.544 ns | 1.444 ns |  3.66 |    0.03 | 0.0086 |     432 B |          NA |
                         |              |           |          |          |       |         |        |           |             |
        FastIdsBenchmark |           15 |  48.20 ns | 0.363 ns | 0.340 ns |  1.00 |    0.01 |      - |         - |          NA |
 FastIdsNoCheckBenchmark |           15 |  49.34 ns | 0.653 ns | 0.610 ns |  1.02 |    0.01 |      - |         - |          NA |
     TypeSafeIdBenchmark |           15 |  68.02 ns | 1.306 ns | 1.090 ns |  1.41 |    0.02 |      - |         - |          NA |
           TcKsBenchmark |           15 | 156.74 ns | 1.631 ns | 1.362 ns |  3.25 |    0.04 | 0.0060 |     304 B |          NA |
        CbuctokBenchmark |           15 | 160.85 ns | 2.885 ns | 2.699 ns |  3.34 |    0.06 | 0.0086 |     432 B |          NA |
                         |              |           |          |          |       |         |        |           |             |
        FastIdsBenchmark |           63 |  48.45 ns | 0.370 ns | 0.328 ns |  1.00 |    0.01 |      - |         - |          NA |
 FastIdsNoCheckBenchmark |           63 |  47.78 ns | 0.071 ns | 0.066 ns |  0.99 |    0.01 |      - |         - |          NA |
     TypeSafeIdBenchmark |           63 |  67.08 ns | 0.461 ns | 0.431 ns |  1.38 |    0.01 |      - |         - |          NA |
           TcKsBenchmark |           63 | 164.97 ns | 0.306 ns | 0.286 ns |  3.41 |    0.02 | 0.0079 |     400 B |          NA |
        CbuctokBenchmark |           63 | 155.46 ns | 0.748 ns | 0.699 ns |  3.21 |    0.03 | 0.0086 |     432 B |          NA |
```

</details>

### ID parsing from string

Each operation calls `Parse` or `TryParse` on a valid TypeId string prepared during setup. FastIDs validates the string and keeps it in encoded form. Decoding the UUID is a separate operation.

#### .NET 10

```
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
AMD Ryzen 9 7950X3D 4.20GHz, 1 CPU, 32 logical and 16 physical cores
.NET SDK 10.0.204
  [Host]     : .NET 10.0.8 (10.0.8, 10.0.826.23019), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 10.0.8 (10.0.8, 10.0.826.23019), X64 RyuJIT x86-64-v4
```

```
             Method | PrefixLength |       Mean |     Error |    StdDev |     Median | Ratio | RatioSD |   Gen0 | Allocated | Alloc Ratio |
------------------- |------------- |-----------:|----------:|----------:|-----------:|------:|--------:|-------:|----------:|------------:|
       FastIdsParse |            0 |   1.510 ns | 0.0528 ns | 0.0838 ns |   1.509 ns |  1.00 |    0.08 |      - |         - |          NA |
    FastIdsTryParse |            0 |   1.441 ns | 0.0523 ns | 0.0969 ns |   1.437 ns |  0.96 |    0.08 |      - |         - |          NA |
    TypeSafeIdParse |            0 |  23.141 ns | 0.4675 ns | 0.4144 ns |  23.109 ns | 15.37 |    0.89 |      - |         - |          NA |
 TypeSafeIdTryParse |            0 |  23.116 ns | 0.4709 ns | 0.6754 ns |  23.087 ns | 15.36 |    0.96 |      - |         - |          NA |
          TcKsParse |            0 |        N/A |       N/A |       N/A |        N/A |   N/A |     N/A |    N/A |       N/A |         N/A |
       TcKsTryParse |            0 |        N/A |       N/A |       N/A |        N/A |   N/A |     N/A |    N/A |       N/A |         N/A |
       CbuctokParse |            0 |  83.476 ns | 1.1498 ns | 0.9601 ns |  83.983 ns | 55.45 |    3.13 | 0.0063 |     320 B |          NA |
    CbuctokTryParse |            0 | 117.611 ns | 2.9498 ns | 8.6513 ns | 119.686 ns | 78.12 |    7.17 | 0.0063 |     320 B |          NA |
                    |              |            |           |           |            |       |         |        |           |             |
       FastIdsParse |            5 |   3.393 ns | 0.0892 ns | 0.1061 ns |   3.372 ns |  1.00 |    0.04 |      - |         - |          NA |
    FastIdsTryParse |            5 |   3.189 ns | 0.0813 ns | 0.0761 ns |   3.171 ns |  0.94 |    0.04 |      - |         - |          NA |
    TypeSafeIdParse |            5 |  23.813 ns | 0.4931 ns | 0.6236 ns |  23.725 ns |  7.02 |    0.28 |      - |         - |          NA |
 TypeSafeIdTryParse |            5 |  20.977 ns | 0.9418 ns | 2.7768 ns |  19.323 ns |  6.19 |    0.84 |      - |         - |          NA |
          TcKsParse |            5 |  32.609 ns | 0.6693 ns | 0.8464 ns |  32.417 ns |  9.62 |    0.38 |      - |         - |          NA |
       TcKsTryParse |            5 |  31.355 ns | 0.4001 ns | 0.3742 ns |  31.298 ns |  9.25 |    0.30 |      - |         - |          NA |
       CbuctokParse |            5 | 142.090 ns | 2.3897 ns | 2.2353 ns | 141.358 ns | 41.92 |    1.42 | 0.0087 |     440 B |          NA |
    CbuctokTryParse |            5 | 151.581 ns | 1.5594 ns | 1.3022 ns | 151.950 ns | 44.72 |    1.40 | 0.0087 |     440 B |          NA |
                    |              |            |           |           |            |       |         |        |           |             |
       FastIdsParse |           15 |   3.306 ns | 0.0860 ns | 0.2157 ns |   3.310 ns |  1.01 |    0.10 |      - |         - |          NA |
    FastIdsTryParse |           15 |   2.825 ns | 0.0699 ns | 0.0687 ns |   2.821 ns |  0.86 |    0.07 |      - |         - |          NA |
    TypeSafeIdParse |           15 |  23.941 ns | 0.4295 ns | 0.3807 ns |  24.003 ns |  7.28 |    0.60 |      - |         - |          NA |
 TypeSafeIdTryParse |           15 |  23.468 ns | 0.4616 ns | 0.5131 ns |  23.458 ns |  7.14 |    0.60 |      - |         - |          NA |
          TcKsParse |           15 |  36.785 ns | 0.7482 ns | 0.6998 ns |  36.991 ns | 11.18 |    0.93 |      - |         - |          NA |
       TcKsTryParse |           15 |  36.419 ns | 0.7380 ns | 1.0102 ns |  36.358 ns | 11.07 |    0.95 |      - |         - |          NA |
       CbuctokParse |           15 | 138.795 ns | 2.8003 ns | 3.2249 ns | 138.573 ns | 42.20 |    3.56 | 0.0092 |     464 B |          NA |
    CbuctokTryParse |           15 | 160.409 ns | 3.1440 ns | 2.9409 ns | 160.977 ns | 48.77 |    4.06 | 0.0091 |     464 B |          NA |
                    |              |            |           |           |            |       |         |        |           |             |
       FastIdsParse |           63 |   3.215 ns | 0.0872 ns | 0.1165 ns |   3.197 ns |  1.00 |    0.05 |      - |         - |          NA |
    FastIdsTryParse |           63 |   3.235 ns | 0.0864 ns | 0.0808 ns |   3.198 ns |  1.01 |    0.04 |      - |         - |          NA |
    TypeSafeIdParse |           63 |  25.077 ns | 0.5072 ns | 1.4221 ns |  24.379 ns |  7.81 |    0.52 |      - |         - |          NA |
 TypeSafeIdTryParse |           63 |  23.735 ns | 0.4747 ns | 0.5467 ns |  23.817 ns |  7.39 |    0.31 |      - |         - |          NA |
          TcKsParse |           63 |  47.893 ns | 0.9694 ns | 1.1163 ns |  47.726 ns | 14.92 |    0.62 |      - |         - |          NA |
       TcKsTryParse |           63 |  48.813 ns | 0.8489 ns | 0.9083 ns |  48.792 ns | 15.20 |    0.60 |      - |         - |          NA |
       CbuctokParse |           63 | 198.845 ns | 3.6640 ns | 3.4273 ns | 198.745 ns | 61.93 |    2.41 | 0.0110 |     560 B |          NA |
    CbuctokTryParse |           63 | 201.424 ns | 3.9950 ns | 5.8558 ns | 201.217 ns | 62.74 |    2.84 | 0.0110 |     560 B |          NA |
```

<details>
<summary><strong>.NET 8 benchmark results</strong></summary>

```
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
AMD Ryzen 9 7950X3D 4.20GHz, 1 CPU, 32 logical and 16 physical cores
.NET SDK 10.0.204
  [Host]     : .NET 8.0.34 (8.0.34, 8.0.3426.52217), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 8.0.34 (8.0.34, 8.0.3426.52217), X64 RyuJIT x86-64-v4
```

```
             Method | PrefixLength |       Mean |     Error |    StdDev | Ratio | RatioSD |   Gen0 | Allocated | Alloc Ratio |
------------------- |------------- |-----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
       FastIdsParse |            0 |   1.113 ns | 0.0222 ns | 0.0186 ns |  1.00 |    0.02 |      - |         - |          NA |
    FastIdsTryParse |            0 |   1.151 ns | 0.0425 ns | 0.0734 ns |  1.03 |    0.07 |      - |         - |          NA |
    TypeSafeIdParse |            0 |  26.639 ns | 0.2109 ns | 0.1973 ns | 23.95 |    0.42 |      - |         - |          NA |
 TypeSafeIdTryParse |            0 |  24.184 ns | 0.1189 ns | 0.1054 ns | 21.74 |    0.36 |      - |         - |          NA |
          TcKsParse |            0 |        N/A |       N/A |       N/A |   N/A |     N/A |    N/A |       N/A |         N/A |
       TcKsTryParse |            0 |        N/A |       N/A |       N/A |   N/A |     N/A |    N/A |       N/A |         N/A |
       CbuctokParse |            0 |  94.160 ns | 0.6281 ns | 0.5568 ns | 84.64 |    1.44 | 0.0063 |     320 B |          NA |
    CbuctokTryParse |            0 |  97.420 ns | 1.4476 ns | 1.3541 ns | 87.57 |    1.83 | 0.0063 |     320 B |          NA |
                    |              |            |           |           |       |         |        |           |             |
       FastIdsParse |            5 |   2.514 ns | 0.0117 ns | 0.0104 ns |  1.00 |    0.01 |      - |         - |          NA |
    FastIdsTryParse |            5 |   2.250 ns | 0.0267 ns | 0.0250 ns |  0.90 |    0.01 |      - |         - |          NA |
    TypeSafeIdParse |            5 |  27.003 ns | 0.0617 ns | 0.0547 ns | 10.74 |    0.05 |      - |         - |          NA |
 TypeSafeIdTryParse |            5 |  25.782 ns | 0.0891 ns | 0.0833 ns | 10.26 |    0.05 |      - |         - |          NA |
          TcKsParse |            5 |  26.096 ns | 0.1539 ns | 0.1364 ns | 10.38 |    0.07 |      - |         - |          NA |
       TcKsTryParse |            5 |  26.097 ns | 0.1265 ns | 0.1122 ns | 10.38 |    0.06 |      - |         - |          NA |
       CbuctokParse |            5 | 110.679 ns | 0.6707 ns | 0.5945 ns | 44.02 |    0.29 | 0.0087 |     440 B |          NA |
    CbuctokTryParse |            5 | 114.124 ns | 0.4145 ns | 0.3877 ns | 45.39 |    0.23 | 0.0087 |     440 B |          NA |
                    |              |            |           |           |       |         |        |           |             |
       FastIdsParse |           15 |   2.482 ns | 0.0291 ns | 0.0258 ns |  1.00 |    0.01 |      - |         - |          NA |
    FastIdsTryParse |           15 |   2.252 ns | 0.0222 ns | 0.0197 ns |  0.91 |    0.01 |      - |         - |          NA |
    TypeSafeIdParse |           15 |  27.164 ns | 0.0682 ns | 0.0605 ns | 10.95 |    0.11 |      - |         - |          NA |
 TypeSafeIdTryParse |           15 |  26.160 ns | 0.0764 ns | 0.0715 ns | 10.54 |    0.11 |      - |         - |          NA |
          TcKsParse |           15 |  35.617 ns | 0.1761 ns | 0.1647 ns | 14.35 |    0.16 |      - |         - |          NA |
       TcKsTryParse |           15 |  36.635 ns | 0.2193 ns | 0.1944 ns | 14.76 |    0.17 |      - |         - |          NA |
       CbuctokParse |           15 | 120.745 ns | 2.1438 ns | 2.0053 ns | 48.66 |    0.92 | 0.0091 |     464 B |          NA |
    CbuctokTryParse |           15 | 124.632 ns | 1.5091 ns | 1.2602 ns | 50.22 |    0.70 | 0.0091 |     464 B |          NA |
                    |              |            |           |           |       |         |        |           |             |
       FastIdsParse |           63 |   3.450 ns | 0.0310 ns | 0.0275 ns |  1.00 |    0.01 |      - |         - |          NA |
    FastIdsTryParse |           63 |   3.125 ns | 0.0192 ns | 0.0160 ns |  0.91 |    0.01 |      - |         - |          NA |
    TypeSafeIdParse |           63 |  27.610 ns | 0.2912 ns | 0.2724 ns |  8.00 |    0.10 |      - |         - |          NA |
 TypeSafeIdTryParse |           63 |  30.933 ns | 0.1165 ns | 0.0973 ns |  8.97 |    0.07 |      - |         - |          NA |
          TcKsParse |           63 |  52.847 ns | 0.7229 ns | 0.6408 ns | 15.32 |    0.21 |      - |         - |          NA |
       TcKsTryParse |           63 |  53.157 ns | 0.8721 ns | 0.8158 ns | 15.41 |    0.26 |      - |         - |          NA |
       CbuctokParse |           63 | 161.204 ns | 2.8260 ns | 2.6434 ns | 46.73 |    0.82 | 0.0110 |     560 B |          NA |
    CbuctokTryParse |           63 | 160.665 ns | 0.9477 ns | 0.7399 ns | 46.58 |    0.41 | 0.0110 |     560 B |          NA |
```

</details>

### ID serialization to string

Each operation calls `ToString()` on a TypeId prepared during setup. `FastIdsDecoded` formats the prefix and UUID into a new string. `FastIdsEncoded` returns the string it already holds.

#### .NET 10

```
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
AMD Ryzen 9 7950X3D 4.20GHz, 1 CPU, 32 logical and 16 physical cores
.NET SDK 10.0.204
  [Host]     : .NET 10.0.8 (10.0.8, 10.0.826.23019), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 10.0.8 (10.0.8, 10.0.826.23019), X64 RyuJIT x86-64-v4
```

```
         Method | PrefixLength |       Mean |     Error |    StdDev | Ratio | RatioSD |   Gen0 | Allocated | Alloc Ratio |
--------------- |------------- |-----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
 FastIdsDecoded |            0 |  4.4603 ns | 0.0717 ns | 0.0671 ns |  1.00 |    0.02 | 0.0016 |      80 B |        1.00 |
 FastIdsEncoded |            0 |  0.3843 ns | 0.0151 ns | 0.0134 ns |  0.09 |    0.00 |      - |         - |        0.00 |
     TypeSafeId |            0 | 21.1818 ns | 0.1232 ns | 0.1028 ns |  4.75 |    0.07 | 0.0016 |      80 B |        1.00 |
           TcKs |            0 |  0.4018 ns | 0.0165 ns | 0.0146 ns |  0.09 |    0.00 |      - |         - |        0.00 |
        Cbuctok |            0 | 21.3877 ns | 0.1758 ns | 0.1644 ns |  4.80 |    0.08 | 0.0006 |      32 B |        0.40 |
                |              |            |           |           |       |         |        |           |             |
 FastIdsDecoded |            5 |  6.6923 ns | 0.0644 ns | 0.0571 ns |  1.00 |    0.01 | 0.0017 |      88 B |        1.00 |
 FastIdsEncoded |            5 |  0.3872 ns | 0.0144 ns | 0.0134 ns |  0.06 |    0.00 |      - |         - |        0.00 |
     TypeSafeId |            5 | 22.7693 ns | 0.2432 ns | 0.2275 ns |  3.40 |    0.04 | 0.0017 |      88 B |        1.00 |
           TcKs |            5 |  0.3869 ns | 0.0187 ns | 0.0175 ns |  0.06 |    0.00 |      - |         - |        0.00 |
        Cbuctok |            5 | 28.3718 ns | 0.1734 ns | 0.1622 ns |  4.24 |    0.04 | 0.0024 |     120 B |        1.36 |
                |              |            |           |           |       |         |        |           |             |
 FastIdsDecoded |           15 |  7.3359 ns | 0.1045 ns | 0.0872 ns |  1.00 |    0.02 | 0.0022 |     112 B |        1.00 |
 FastIdsEncoded |           15 |  0.4007 ns | 0.0265 ns | 0.0248 ns |  0.05 |    0.00 |      - |         - |        0.00 |
     TypeSafeId |           15 | 27.2875 ns | 0.1630 ns | 0.1525 ns |  3.72 |    0.05 | 0.0022 |     112 B |        1.00 |
           TcKs |           15 |  0.3872 ns | 0.0147 ns | 0.0137 ns |  0.05 |    0.00 |      - |         - |        0.00 |
        Cbuctok |           15 | 33.5747 ns | 0.1024 ns | 0.0958 ns |  4.58 |    0.05 | 0.0029 |     144 B |        1.29 |
                |              |            |           |           |       |         |        |           |             |
 FastIdsDecoded |           63 | 13.8950 ns | 0.3093 ns | 0.5578 ns |  1.00 |    0.06 | 0.0041 |     208 B |        1.00 |
 FastIdsEncoded |           63 |  0.5571 ns | 0.0513 ns | 0.0504 ns |  0.04 |    0.00 |      - |         - |        0.00 |
     TypeSafeId |           63 | 38.8340 ns | 0.7893 ns | 1.9213 ns |  2.80 |    0.18 | 0.0041 |     208 B |        1.00 |
           TcKs |           63 |  0.6166 ns | 0.0547 ns | 0.0585 ns |  0.04 |    0.00 |      - |         - |        0.00 |
        Cbuctok |           63 | 62.4613 ns | 1.2813 ns | 1.6661 ns |  4.50 |    0.21 | 0.0048 |     240 B |        1.15 |
```

<details>
<summary><strong>.NET 8 benchmark results</strong></summary>

```
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
AMD Ryzen 9 7950X3D 4.20GHz, 1 CPU, 32 logical and 16 physical cores
.NET SDK 10.0.204
  [Host]     : .NET 8.0.34 (8.0.34, 8.0.3426.52217), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 8.0.34 (8.0.34, 8.0.3426.52217), X64 RyuJIT x86-64-v4
```

```
         Method | PrefixLength |       Mean |     Error |    StdDev | Ratio | RatioSD |   Gen0 | Allocated | Alloc Ratio |
--------------- |------------- |-----------:|----------:|----------:|------:|--------:|-------:|----------:|------------:|
 FastIdsDecoded |            0 |  5.1528 ns | 0.0465 ns | 0.0412 ns |  1.00 |    0.01 | 0.0016 |      80 B |        1.00 |
 FastIdsEncoded |            0 |  0.3615 ns | 0.0107 ns | 0.0095 ns |  0.07 |    0.00 |      - |         - |        0.00 |
     TypeSafeId |            0 | 24.5692 ns | 0.0920 ns | 0.0768 ns |  4.77 |    0.04 | 0.0016 |      80 B |        1.00 |
           TcKs |            0 |  0.3742 ns | 0.0135 ns | 0.0120 ns |  0.07 |    0.00 |      - |         - |        0.00 |
        Cbuctok |            0 | 16.3913 ns | 0.0815 ns | 0.0722 ns |  3.18 |    0.03 | 0.0006 |      32 B |        0.40 |
                |              |            |           |           |       |         |        |           |             |
 FastIdsDecoded |            5 |  7.9219 ns | 0.0762 ns | 0.0713 ns |  1.00 |    0.01 | 0.0017 |      88 B |        1.00 |
 FastIdsEncoded |            5 |  0.3857 ns | 0.0127 ns | 0.0113 ns |  0.05 |    0.00 |      - |         - |        0.00 |
     TypeSafeId |            5 | 26.7969 ns | 0.1118 ns | 0.0873 ns |  3.38 |    0.03 | 0.0017 |      88 B |        1.00 |
           TcKs |            5 |  0.3697 ns | 0.0128 ns | 0.0113 ns |  0.05 |    0.00 |      - |         - |        0.00 |
        Cbuctok |            5 | 25.6059 ns | 0.1274 ns | 0.1129 ns |  3.23 |    0.03 | 0.0024 |     120 B |        1.36 |
                |              |            |           |           |       |         |        |           |             |
 FastIdsDecoded |           15 |  8.6849 ns | 0.0884 ns | 0.0827 ns |  1.00 |    0.01 | 0.0022 |     112 B |        1.00 |
 FastIdsEncoded |           15 |  0.3465 ns | 0.0098 ns | 0.0087 ns |  0.04 |    0.00 |      - |         - |        0.00 |
     TypeSafeId |           15 | 28.1123 ns | 0.1652 ns | 0.1379 ns |  3.24 |    0.03 | 0.0022 |     112 B |        1.00 |
           TcKs |           15 |  0.3721 ns | 0.0126 ns | 0.0111 ns |  0.04 |    0.00 |      - |         - |        0.00 |
        Cbuctok |           15 | 27.2447 ns | 0.1924 ns | 0.1706 ns |  3.14 |    0.03 | 0.0029 |     144 B |        1.29 |
                |              |            |           |           |       |         |        |           |             |
 FastIdsDecoded |           63 | 12.0645 ns | 0.1243 ns | 0.1163 ns |  1.00 |    0.01 | 0.0041 |     208 B |        1.00 |
 FastIdsEncoded |           63 |  0.3831 ns | 0.0082 ns | 0.0077 ns |  0.03 |    0.00 |      - |         - |        0.00 |
     TypeSafeId |           63 | 32.2911 ns | 0.1553 ns | 0.1296 ns |  2.68 |    0.03 | 0.0041 |     208 B |        1.00 |
           TcKs |           63 |  0.3563 ns | 0.0052 ns | 0.0040 ns |  0.03 |    0.00 |      - |         - |        0.00 |
        Cbuctok |           63 | 42.7362 ns | 0.4173 ns | 0.3904 ns |  3.54 |    0.05 | 0.0048 |     240 B |        1.15 |
```

</details>

### Common web-app query flow

This benchmark measures the TypeId conversions a web app might use when returning a database value in a JSON response.

1. Parse the stored TypeId string.
2. Call `ToString()` to get the value for the response.

`FastIds` reuses the validated string. `FastIdsDecode` also decodes the UUID and formats the ID again. Repeating the same input lets the decoder reuse the last nonempty prefix. The benchmark excludes database access and JSON serialization.

#### .NET 10

```
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
AMD Ryzen 9 7950X3D 4.20GHz, 1 CPU, 32 logical and 16 physical cores
.NET SDK 10.0.204
  [Host]     : .NET 10.0.8 (10.0.8, 10.0.826.23019), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 10.0.8 (10.0.8, 10.0.826.23019), X64 RyuJIT x86-64-v4
```

```
              Method | PrefixLength |       Mean |     Error |     StdDev |     Median | Ratio | RatioSD |   Gen0 | Allocated | Alloc Ratio |
-------------------- |------------- |-----------:|----------:|-----------:|-----------:|------:|--------:|-------:|----------:|------------:|
             FastIds |            0 |   1.417 ns | 0.0718 ns |  0.1119 ns |   1.418 ns |  1.01 |    0.11 |      - |         - |          NA |
       FastIdsDecode |            0 |  11.085 ns | 0.2600 ns |  0.3892 ns |  10.973 ns |  7.87 |    0.67 | 0.0016 |      80 B |          NA |
 TypeSafeIdBenchmark |            0 |  57.157 ns | 1.1388 ns |  1.0652 ns |  57.271 ns | 40.58 |    3.22 | 0.0015 |      80 B |          NA |
       TcKsBenchmark |            0 |        N/A |       N/A |        N/A |        N/A |   N/A |     N/A |    N/A |       N/A |         N/A |
    CbuctokBenchmark |            0 | 129.892 ns | 1.8743 ns |  1.5651 ns | 129.696 ns | 92.21 |    7.22 | 0.0069 |     352 B |          NA |
                     |              |            |           |            |            |       |         |        |           |             |
             FastIds |            5 |   2.183 ns | 0.2181 ns |  0.6431 ns |   1.763 ns |  1.08 |    0.42 |      - |         - |          NA |
       FastIdsDecode |            5 |  13.788 ns | 0.0944 ns |  0.0883 ns |  13.768 ns |  6.80 |    1.69 | 0.0017 |      88 B |          NA |
 TypeSafeIdBenchmark |            5 |  44.900 ns | 0.8091 ns |  0.7173 ns |  44.712 ns | 22.16 |    5.50 | 0.0017 |      88 B |          NA |
       TcKsBenchmark |            5 |  22.539 ns | 0.1279 ns |  0.1068 ns |  22.541 ns | 11.12 |    2.75 |      - |         - |          NA |
    CbuctokBenchmark |            5 | 146.100 ns | 4.4219 ns | 12.8287 ns | 144.284 ns | 72.09 |   18.99 | 0.0110 |     560 B |          NA |
                     |              |            |           |            |            |       |         |        |           |             |
             FastIds |           15 |   2.235 ns | 0.0117 ns |  0.0092 ns |   2.239 ns |  1.00 |    0.01 |      - |         - |          NA |
       FastIdsDecode |           15 |  14.993 ns | 0.2698 ns |  0.2999 ns |  14.970 ns |  6.71 |    0.13 | 0.0022 |     112 B |          NA |
 TypeSafeIdBenchmark |           15 |  46.256 ns | 0.6263 ns |  0.5230 ns |  46.233 ns | 20.70 |    0.24 | 0.0022 |     112 B |          NA |
       TcKsBenchmark |           15 |  28.940 ns | 0.6127 ns |  0.5432 ns |  28.837 ns | 12.95 |    0.24 |      - |         - |          NA |
    CbuctokBenchmark |           15 | 142.655 ns | 2.4244 ns |  2.1492 ns | 141.901 ns | 63.84 |    0.96 | 0.0119 |     608 B |          NA |
                     |              |            |           |            |            |       |         |        |           |             |
             FastIds |           63 |   2.379 ns | 0.0840 ns |  0.0825 ns |   2.347 ns |  1.00 |    0.05 |      - |         - |          NA |
       FastIdsDecode |           63 |  17.976 ns | 0.1535 ns |  0.1436 ns |  18.032 ns |  7.56 |    0.25 | 0.0041 |     208 B |          NA |
 TypeSafeIdBenchmark |           63 |  51.138 ns | 0.4080 ns |  0.3407 ns |  51.030 ns | 21.52 |    0.71 | 0.0041 |     208 B |          NA |
       TcKsBenchmark |           63 |  36.536 ns | 0.3069 ns |  0.2721 ns |  36.520 ns | 15.37 |    0.51 |      - |         - |          NA |
    CbuctokBenchmark |           63 | 202.877 ns | 1.6364 ns |  1.4507 ns | 202.999 ns | 85.37 |    2.84 | 0.0157 |     800 B |          NA |
```

<details>
<summary><strong>.NET 8 benchmark results</strong></summary>

```
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
AMD Ryzen 9 7950X3D 4.20GHz, 1 CPU, 32 logical and 16 physical cores
.NET SDK 10.0.204
  [Host]     : .NET 8.0.34 (8.0.34, 8.0.3426.52217), X64 RyuJIT x86-64-v4
  DefaultJob : .NET 8.0.34 (8.0.34, 8.0.3426.52217), X64 RyuJIT x86-64-v4
```

```
              Method | PrefixLength |       Mean |     Error |    StdDev |  Ratio | RatioSD |   Gen0 | Allocated | Alloc Ratio |
-------------------- |------------- |-----------:|----------:|----------:|-------:|--------:|-------:|----------:|------------:|
             FastIds |            0 |   1.005 ns | 0.0073 ns | 0.0057 ns |   1.00 |    0.01 |      - |         - |          NA |
       FastIdsDecode |            0 |  15.496 ns | 0.0676 ns | 0.0599 ns |  15.43 |    0.10 | 0.0016 |      80 B |          NA |
 TypeSafeIdBenchmark |            0 |  53.403 ns | 0.1497 ns | 0.1169 ns |  53.16 |    0.31 | 0.0015 |      80 B |          NA |
       TcKsBenchmark |            0 |        N/A |       N/A |       N/A |    N/A |     N/A |    N/A |       N/A |         N/A |
    CbuctokBenchmark |            0 | 110.509 ns | 0.6756 ns | 0.5641 ns | 110.01 |    0.81 | 0.0069 |     352 B |          NA |
                     |              |            |           |           |        |         |        |           |             |
             FastIds |            5 |   2.353 ns | 0.0145 ns | 0.0121 ns |   1.00 |    0.01 |      - |         - |          NA |
       FastIdsDecode |            5 |  19.147 ns | 0.1326 ns | 0.1176 ns |   8.14 |    0.06 | 0.0017 |      88 B |          NA |
 TypeSafeIdBenchmark |            5 |  58.949 ns | 0.2905 ns | 0.2575 ns |  25.06 |    0.16 | 0.0017 |      88 B |          NA |
       TcKsBenchmark |            5 |  25.442 ns | 0.1023 ns | 0.0854 ns |  10.81 |    0.06 |      - |         - |          NA |
    CbuctokBenchmark |            5 | 136.049 ns | 1.0236 ns | 0.9575 ns |  57.83 |    0.49 | 0.0110 |     560 B |          NA |
                     |              |            |           |           |        |         |        |           |             |
             FastIds |           15 |   2.399 ns | 0.0297 ns | 0.0278 ns |   1.00 |    0.02 |      - |         - |          NA |
       FastIdsDecode |           15 |  20.155 ns | 0.0939 ns | 0.0879 ns |   8.40 |    0.10 | 0.0022 |     112 B |          NA |
 TypeSafeIdBenchmark |           15 |  57.755 ns | 0.4372 ns | 0.4089 ns |  24.07 |    0.31 | 0.0021 |     112 B |          NA |
       TcKsBenchmark |           15 |  35.338 ns | 0.2352 ns | 0.2085 ns |  14.73 |    0.18 |      - |         - |          NA |
    CbuctokBenchmark |           15 | 147.455 ns | 0.6287 ns | 0.5881 ns |  61.46 |    0.72 | 0.0119 |     608 B |          NA |
                     |              |            |           |           |        |         |        |           |             |
             FastIds |           63 |   2.929 ns | 0.0109 ns | 0.0096 ns |   1.00 |    0.00 |      - |         - |          NA |
       FastIdsDecode |           63 |  24.511 ns | 0.3285 ns | 0.2743 ns |   8.37 |    0.09 | 0.0041 |     208 B |          NA |
 TypeSafeIdBenchmark |           63 |  65.372 ns | 0.1193 ns | 0.0996 ns |  22.32 |    0.08 | 0.0041 |     208 B |          NA |
       TcKsBenchmark |           63 |  52.038 ns | 0.2937 ns | 0.2747 ns |  17.77 |    0.11 |      - |         - |          NA |
    CbuctokBenchmark |           63 | 210.264 ns | 3.9638 ns | 3.8930 ns |  71.79 |    1.31 | 0.0157 |     800 B |          NA |
```

</details>
