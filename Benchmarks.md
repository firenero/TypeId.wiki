[BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) is used for all benchmarking done for this library. It's used extensively to make comparisons to competitors, as well as for benchmarking different approaches used in this library. 

All benchmarks are reproducible and can be found in [TypeId.Benchmarks](https://github.com/firenero/TypeId/tree/main/src/FastIDs.TypeId/TypeId.Benchmarks) project.

## Comparison with competitor libraries

At the moment of writing, there are 2 more implementations of TypeId in .NET:
1. [TenCoKaciStromy/typeid-dotnet](https://github.com/TenCoKaciStromy/typeid-dotnet)
2. [cbuctok/typeId](https://github.com/cbuctok/typeId)

Benchmarks code can be found in [TypeId.Benchmarks/LibraryComparison](https://github.com/firenero/TypeId/tree/main/src/FastIDs.TypeId/TypeId.Benchmarks/LibraryComparison).

### ID generation
In this benchmark, the TypeId is generated `N` times in a loop. 

```
BenchmarkDotNet v0.13.6, Windows 11 (10.0.22621.1992/22H2/2022Update/SunValley2)
AMD Ryzen 9 7950X3D, 1 CPU, 32 logical and 16 physical cores
.NET SDK 6.0.412
  [Host]     : .NET 6.0.20 (6.0.2023.32017), X64 RyuJIT AVX2
  DefaultJob : .NET 6.0.20 (6.0.2023.32017), X64 RyuJIT AVX2
```
```
                             Method | Iterations |       Mean |   Error |  StdDev | Ratio |       Gen0 |     Allocated |  Alloc Ratio |
----------------------------------- |----------- |-----------:|--------:|--------:|------:|-----------:|--------------:|-------------:|
                   FastIdsBenchmark |   10000000 |   849.8 ms | 3.06 ms | 2.86 ms |  1.00 |          - |        1.3 KB |         1.00 |
 FastIdsWithoutValidationBenchmark2 |   10000000 |   832.4 ms | 3.94 ms | 3.68 ms |  0.98 |          - |       1.51 KB |         1.16 |
                      TcKsBenchmark |   10000000 |   830.7 ms | 2.68 ms | 2.51 ms |  0.98 |          - |       1.37 KB |         1.05 |
                    EvgregBenchmark |   10000000 | 1,715.7 ms | 4.40 ms | 4.12 ms |  2.02 | 86000.0000 | 4218755.12 KB | 3,233,536.86 |
```

### ID parsing from string
In this benchmark, the TypeId is parsed from the string representation `N` times in a loop.

```
BenchmarkDotNet v0.13.6, Windows 11 (10.0.22621.1992/22H2/2022Update/SunValley2)
AMD Ryzen 9 7950X3D, 1 CPU, 32 logical and 16 physical cores
.NET SDK 6.0.412
  [Host]     : .NET 6.0.20 (6.0.2023.32017), X64 RyuJIT AVX2
  DefaultJob : .NET 6.0.20 (6.0.2023.32017), X64 RyuJIT AVX2
```
```
          Method | Iterations |       Mean |    Error |  StdDev | Ratio | RatioSD |       Gen0 |  Allocated | Alloc Ratio |
---------------- |----------- |-----------:|---------:|--------:|------:|--------:|-----------:|-----------:|------------:|
    FastIdsParse |   10000000 |   447.7 ms |  2.43 ms | 2.15 ms |  1.00 |    0.00 |  7000.0000 |  381.47 MB |        1.00 |
 FastIdsTryParse |   10000000 |   446.7 ms |  0.98 ms | 0.92 ms |  1.00 |    0.00 |  7000.0000 |  381.47 MB |        1.00 |
       TcKsParse |   10000000 |   757.9 ms |  2.15 ms | 1.90 ms |  1.69 |    0.01 | 43000.0000 | 2059.94 MB |        5.40 |
    TcKsTryParse |   10000000 |   749.6 ms |  5.21 ms | 4.87 ms |  1.68 |    0.01 | 43000.0000 | 2059.94 MB |        5.40 |
     EvgregParse |   10000000 | 1,923.6 ms |  8.63 ms | 8.07 ms |  4.30 |    0.03 | 89000.0000 | 4272.46 MB |       11.20 |
  EvgregTryParse |   10000000 | 2,006.8 ms | 11.22 ms | 9.95 ms |  4.48 |    0.03 | 89000.0000 | 4272.47 MB |       11.20 |
```

### ID serialization to string
In this benchmark, the TypeId is serialized to string `N` times in a loop.

```
BenchmarkDotNet v0.13.6, Windows 11 (10.0.22621.1992/22H2/2022Update/SunValley2)
AMD Ryzen 9 7950X3D, 1 CPU, 32 logical and 16 physical cores
.NET SDK 6.0.412
  [Host]     : .NET 6.0.20 (6.0.2023.32017), X64 RyuJIT AVX2
  DefaultJob : .NET 6.0.20 (6.0.2023.32017), X64 RyuJIT AVX2
```
```
           Method | Iterations |     Mean |   Error |  StdDev | Ratio | RatioSD |       Gen0 | Allocated | Alloc Ratio |
----------------- |----------- |---------:|--------:|--------:|------:|--------:|-----------:|----------:|------------:|
 FastIdsBenchmark |   10000000 | 376.7 ms | 1.27 ms | 1.18 ms |  1.00 |    0.00 | 33000.0000 |   1.56 GB |        1.00 |
    TcKsBenchmark |   10000000 | 697.2 ms | 2.03 ms | 1.90 ms |  1.85 |    0.01 | 73000.0000 |   3.43 GB |        2.19 |
  EvgregBenchmark |   10000000 | 389.9 ms | 7.68 ms | 8.54 ms |  1.04 |    0.02 | 23000.0000 |   1.12 GB |        0.71 |
```

### Common web-app query flow
This benchmark aims to simulate a common web-app query flow when data is retrieved from the database and returned in a JSON response. 
This flow involves:
* Parsing the string representation of TypeId (retrieving from DB and mapping to .NET entity)
* Serializing the TypeId instance to string (for JSON response).

```
BenchmarkDotNet v0.13.6, Windows 11 (10.0.22621.1992/22H2/2022Update/SunValley2)
AMD Ryzen 9 7950X3D, 1 CPU, 32 logical and 16 physical cores
.NET SDK 6.0.412
  [Host]     : .NET 6.0.20 (6.0.2023.32017), X64 RyuJIT AVX2
  DefaultJob : .NET 6.0.20 (6.0.2023.32017), X64 RyuJIT AVX2
```
```
                 Method | Iterations | PrefixLength |     Mean |    Error |   StdDev | Ratio | RatioSD |         Gen0 |         Gen1 | Allocated | Alloc Ratio |
----------------------- |----------- |------------- |---------:|---------:|---------:|------:|--------:|-------------:|-------------:|----------:|------------:|
       FastIdsBenchmark |  100000000 |            0 |  6.782 s | 0.0139 s | 0.0130 s |  1.00 |    0.00 |  159000.0000 |            - |   7.45 GB |        1.00 |
 FastIdsUnsafeBenchmark |  100000000 |            0 |  6.729 s | 0.0177 s | 0.0165 s |  0.99 |    0.00 |  159000.0000 |            - |   7.45 GB |        1.00 |
          TcKsBenchmark |  100000000 |            0 |       NA |       NA |       NA |     ? |       ? |           NA |           NA |        NA |           ? |
        EvgregBenchmark |  100000000 |            0 | 19.793 s | 0.1363 s | 0.1275 s |  2.92 |    0.02 |  701000.0000 |    1000.0000 |  32.78 GB |        4.40 |
                        |            |              |          |          |          |       |         |              |              |           |             |
       FastIdsBenchmark |  100000000 |            5 |  7.981 s | 0.0066 s | 0.0058 s |  1.00 |    0.00 |  398000.0000 |            - |  18.63 GB |        1.00 |
 FastIdsUnsafeBenchmark |  100000000 |            5 |  8.037 s | 0.0120 s | 0.0112 s |  1.01 |    0.00 |  398000.0000 |            - |  18.63 GB |        1.00 |
          TcKsBenchmark |  100000000 |            5 | 13.583 s | 0.0283 s | 0.0251 s |  1.70 |    0.00 | 1131000.0000 |    1000.0000 |   52.9 GB |        2.84 |
        EvgregBenchmark |  100000000 |            5 | 23.561 s | 0.1401 s | 0.1311 s |  2.95 |    0.02 | 1115000.0000 |    2000.0000 |  52.15 GB |        2.80 |
                        |            |              |          |          |          |       |         |              |              |           |             |
       FastIdsBenchmark |  100000000 |           10 |  8.212 s | 0.0090 s | 0.0075 s |  1.00 |    0.00 |  446000.0000 |            - |  20.86 GB |        1.00 |
 FastIdsUnsafeBenchmark |  100000000 |           10 |  8.188 s | 0.0094 s | 0.0088 s |  1.00 |    0.00 |  446000.0000 |            - |  20.86 GB |        1.00 |
          TcKsBenchmark |  100000000 |           10 | 15.293 s | 0.1429 s | 0.1337 s |  1.86 |    0.02 | 1211000.0000 |    1000.0000 |  56.62 GB |        2.71 |
        EvgregBenchmark |  100000000 |           10 | 23.089 s | 0.1177 s | 0.1101 s |  2.81 |    0.01 | 1163000.0000 |    2000.0000 |  54.39 GB |        2.61 |
                        |            |              |          |          |          |       |         |              |              |           |             |
       FastIdsBenchmark |  100000000 |           30 |  9.167 s | 0.0136 s | 0.0114 s |  1.00 |    0.00 |  605000.0000 |  605000.0000 |  28.31 GB |        1.00 |
 FastIdsUnsafeBenchmark |  100000000 |           30 |  9.369 s | 0.1116 s | 0.1044 s |  1.02 |    0.01 |  605000.0000 |    1000.0000 |  28.31 GB |        1.00 |
          TcKsBenchmark |  100000000 |           30 | 23.576 s | 0.2428 s | 0.2271 s |  2.57 |    0.03 | 1450000.0000 |    2000.0000 |   67.8 GB |        2.39 |
        EvgregBenchmark |  100000000 |           30 | 25.432 s | 0.0705 s | 0.0660 s |  2.77 |    0.01 | 1323000.0000 |    2000.0000 |  61.84 GB |        2.18 |
                        |            |              |          |          |          |       |         |              |              |           |             |
       FastIdsBenchmark |  100000000 |           63 | 11.335 s | 0.0207 s | 0.0194 s |  1.00 |    0.00 |  876000.0000 |  876000.0000 |  40.98 GB |        1.00 |
 FastIdsUnsafeBenchmark |  100000000 |           63 | 11.164 s | 0.0251 s | 0.0222 s |  0.98 |    0.00 |  876000.0000 |    1000.0000 |  40.98 GB |        1.00 |
          TcKsBenchmark |  100000000 |           63 | 34.433 s | 0.4952 s | 0.4632 s |  3.04 |    0.04 | 1849000.0000 |    3000.0000 |  86.43 GB |        2.11 |
        EvgregBenchmark |  100000000 |           63 | 33.599 s | 0.3935 s | 0.3681 s |  2.96 |    0.03 | 1594000.0000 | 1594000.0000 |  74.51 GB |        1.82 |
```

