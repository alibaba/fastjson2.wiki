# aliyun c8a
```
Benchmark                                                                              Mode  Cnt  Score   Error   Units
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_fastjson        thrpt    5  4.925 ? 0.002  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_jackson         thrpt    5  1.178 ? 0.001  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_simdjson        thrpt    5  3.651 ? 0.011  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_simdjsonPadded  thrpt    5  3.781 ? 0.014  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_wast            thrpt    5  5.364 ? 0.005  ops/ms
```

# aliyun c8i
```
Benchmark                                                                              Mode  Cnt  Score   Error   Units
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_fastjson        thrpt    5  2.686 ? 0.006  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_jackson         thrpt    5  0.928 ? 0.004  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_simdjson        thrpt    5  3.666 ? 0.020  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_simdjsonPadded  thrpt    5  3.933 ? 0.015  ops/ms
SchemaBasedParseAndSelectBenchmark.countUniqueUsersWithDefaultProfile_wast            thrpt    5  3.327 ? 0.006  ops/ms
```