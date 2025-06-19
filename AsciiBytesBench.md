# Results for AsciiBytesBench

sbt "Jmh/run -i 3 -wi 2 -f1 -t5 .AsciiBytes*"

Java 11.0.27
```
[info] Benchmark                  Mode  Cnt         Score         Error  Units
[info] AsciiBytesBench.getBytes  thrpt    3   5771639.879 ± 3321792.019  ops/s
[info] AsciiBytesBench.unsafe    thrpt    3  11511598.185 ± 3582596.688  ops/s
```

Java 17.0.15
```
[info] Benchmark                  Mode  Cnt        Score         Error  Units
[info] AsciiBytesBench.getBytes  thrpt    3  9604571.971 ± 2902407.072  ops/s
[info] AsciiBytesBench.unsafe    thrpt    3  9709917.195 ±  829947.772  ops/s
```

Java 21.0.7
```
[info] Benchmark                  Mode  Cnt        Score         Error  Units
[info] AsciiBytesBench.getBytes  thrpt    3  9447141.476 ± 4032920.100  ops/s
[info] AsciiBytesBench.unsafe    thrpt    3  9527581.446 ± 5056598.952  ops/s
```

Java 24.0.1
```
[info] Benchmark                  Mode  Cnt        Score         Error  Units
[info] AsciiBytesBench.getBytes  thrpt    3  9558496.280 ± 1724700.172  ops/s
[info] AsciiBytesBench.unsafe    thrpt    3  9677789.246 ± 3770912.160  ops/s
```

