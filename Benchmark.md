

BenchmarkDotNet=v0.12.0, OS=Windows 10.0.18362
Intel Core i5-6600K CPU 3.50GHz (Skylake), 1 CPU, 4 logical and 4 physical cores
  [Host]     : .NET Framework 4.8 (4.8.4121.0), X64 RyuJIT
  Job-AQUCUT : .NET Framework 4.8 (4.8.4121.0), X64 RyuJIT

EvaluateOverhead=True

|                                        Method | JobCounts | CpuOperationsPerJob |      Mean |     Error |    StdDev |       Min |       Max | Rank |     Gen 0 |    Gen 1 |    Gen 2 | Allocated |
|---------------------------------------------- |---------- |-------------------- |----------:|----------:|----------:|----------:|----------:|-----:|----------:|---------:|---------:|----------:|
|                                  ChannelQueue |    100000 |                   1 |  8.227 ms | 0.1620 ms | 0.2374 ms |  7.775 ms |  8.675 ms |    1 | 1781.2500 | 312.5000 |  78.1250 |    6.5 MB |
|                              TPLDataflowQueue |    100000 |                   1 |  8.779 ms | 0.1645 ms | 0.1539 ms |  8.508 ms |  9.086 ms |    2 | 1812.5000 | 453.1250 | 171.8750 |   6.81 MB |
|               SwapChainNoDedicatedThreadQueue |    100000 |                   1 | 10.137 ms | 0.1994 ms | 0.2522 ms |  9.703 ms | 10.605 ms |    3 | 1437.5000 | 625.0000 | 343.7500 |   8.36 MB |
|                       ReactiveExtensionsQueue |    100000 |                   1 | 12.112 ms | 0.1855 ms | 0.1549 ms | 11.818 ms | 12.328 ms |    4 | 1656.2500 | 687.5000 |        - |   7.32 MB |
|                        NoDedicatedThreadQueue |    100000 |                   1 | 16.973 ms | 0.3274 ms | 0.3898 ms | 16.156 ms | 17.789 ms |    5 | 1218.7500 | 718.7500 | 468.7500 |   8.12 MB |
|        BlockingCollectionDedicatedThreadQueue |    100000 |                   1 | 26.393 ms | 0.4731 ms | 0.3951 ms | 26.006 ms | 27.202 ms |    6 | 1281.2500 | 625.0000 |        - |   7.33 MB |
| ReactiveExtensionsWithBlockingCollectionQueue |    100000 |                   1 | 28.398 ms | 0.4278 ms | 0.3340 ms | 27.789 ms | 29.030 ms |    7 | 1250.0000 | 625.0000 |        - |   7.33 MB |