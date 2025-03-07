# SchemaBasedParseAndSelectBenchmark
## aliyun c8a
```
Benchmark                                           Mode  Cnt  Score   Error   Units
countUniqueUsersWithDefaultProfile_fastjson        thrpt    5  5.156 ? 0.170  ops/ms
countUniqueUsersWithDefaultProfile_jackson         thrpt    5  1.168 ? 0.018  ops/ms
countUniqueUsersWithDefaultProfile_simdjson        thrpt    5  3.721 ? 0.071  ops/ms
countUniqueUsersWithDefaultProfile_simdjsonPadded  thrpt    5  3.850 ? 0.056  ops/ms
countUniqueUsersWithDefaultProfile_wast            thrpt    5  5.313 ? 0.076  ops/ms
```

## aliyun c8i
```
Benchmark                                           Mode  Cnt  Score   Error   Units
countUniqueUsersWithDefaultProfile_fastjson        thrpt    5  4.632 ? 0.009  ops/ms
countUniqueUsersWithDefaultProfile_jackson         thrpt    5  1.056 ? 0.003  ops/ms
countUniqueUsersWithDefaultProfile_simdjson        thrpt    5  3.863 ? 0.032  ops/ms
countUniqueUsersWithDefaultProfile_simdjsonPadded  thrpt    5  4.121 ? 0.012  ops/ms
countUniqueUsersWithDefaultProfile_wast            thrpt    5  4.887 ? 0.014  ops/ms
```

## aws c5.xlarge
```
Benchmark                                           Mode  Cnt  Score   Error   Units
countUniqueUsersWithDefaultProfile_fastjson        thrpt    5  3.414 ? 0.007  ops/ms
countUniqueUsersWithDefaultProfile_jackson         thrpt    5  0.697 ? 0.001  ops/ms
countUniqueUsersWithDefaultProfile_simdjson        thrpt    5  2.146 ? 0.004  ops/ms
countUniqueUsersWithDefaultProfile_simdjsonPadded  thrpt    5  2.235 ? 0.082  ops/ms
countUniqueUsersWithDefaultProfile_wast            thrpt    5  3.740 ? 0.007  ops/ms
```