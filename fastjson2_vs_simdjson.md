# aliyun c8a
```
Benchmark                                                                              Mode  Cnt  Score   Error   Units
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_fastjson        thrpt    5  5.156 ? 0.170  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_jackson         thrpt    5  1.168 ? 0.018  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_simdjson        thrpt    5  3.721 ? 0.071  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_simdjsonPadded  thrpt    5  3.850 ? 0.056  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_wast            thrpt    5  5.313 ? 0.076  ops/ms
```

# aliyun c8i
```
Benchmark                                                                              Mode  Cnt  Score   Error   Units
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_fastjson        thrpt    5  4.632 ? 0.009  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_jackson         thrpt    5  1.056 ? 0.003  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_simdjson        thrpt    5  3.863 ? 0.032  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_simdjsonPadded  thrpt    5  4.121 ? 0.012  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_wast            thrpt    5  4.887 ? 0.014  ops/ms
```