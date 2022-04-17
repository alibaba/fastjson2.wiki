# 1. Eishay测试
```
                                   create     ser   deser   total   size  +dfl
jsonb-array/fastjson2/databind         49     374     328     702    228   145
colfer                                 43     320     384     704    238   148
kryo-manual                            54     489     519    1008    211   131
wobly                                  36     705     530    1234    251   151
jsonb/fastjson2/databind               52     552     709    1261    336   232
java-manual                            52     732     593    1325    255   147
json-array/fastjson2/databind          49     584     747    1331    276   160
json/fastjson2/databind                49     636     985    1621    451   238
msgpack/databind                       53     782    1111    1894    233   146
protobuf                              114    1204     722    1926    239   149
hessian                                53    3085    4772    7857    501   313
json/gson/databind                     57    4603    4383    8986    486   259
bson/jackson/databind                  56    4259    4977    9236    506   286
bson/mongodb/manual                    54    2784    7026    9810    495   278
java-built-in-serializer               52    4964   26468   31431    889   514
java-built-in                          55    5009   26920   31929    889   514
json/json-lib/databind                 53   22759   68061   90820    485   263
```

# 2. 直接JMH性能测试比较
## 2.1 测试环境
* MacBook Pro (16-inch, 2021) MacApple M1 Max, 64GB Memory
* ZuluJDK

## 2.1.1 比较的版本
* Fastjson 2.0.0-preview_87
* Fastjson 1.2.79
* Jackson 2.12.4

## 2.1.2 JDK版本
* JDK 8 zulu8.60.0.21-ca-jdk8.0.322-macosx_aarch64
* JDK 11 zulu11.54.25-ca-jdk11.0.14.1-macosx_aarch64
* JDK 17 zulu17.32.13-ca-jdk17.0.2-macosx_aarch64

## 2.2 Parse性能比较
* 测试代码 https://github.com/alibaba/fastjson2/blob/2.0.0/core/src/test/java/com/alibaba/fastjson_perf/eishay/EishayParse.java


### 2.2.1 场景介绍及结论
* EishayParseTreeString场景，将String解析成JSONObject/JSONArray或者HashMap/ArrayList。在这个场景，fastjson2表现出了两倍于fastjson1的性能
* EishayParseString场景，将String反序列化为JavaBean对象，在这个场景fastjson2相对于fastjson1性能提升了30%的性能。
* EishayParseStringPretty，将格式化带空格和换行符缩进的String反序列化为JavaBean对象，fastjson2在3.44倍于fastjson1。这个场景在fastjson1中是弱项，在fastjson2中采用新解析的算法，性能有了非常大提升。
* EishayParseUTF8Bytes，将UTF8格式的byte[]反序列化为JavaBean对象，

### 2.2.2 MacOS_M1Max_ARM_Zulu_JDK8

```
Benchmark                                  Mode  Cnt     Score     Error   Units
EishayParseTreeString.fastjson2           thrpt    5  1297.637 ±  14.343  ops/ms
EishayParseTreeString.fastjson1           thrpt    5   649.525 ±   2.845  ops/ms
EishayParseTreeString.jackson             thrpt    5   701.278 ±  17.552  ops/ms

EishayParseTreeUTF8Bytes.fastjson2        thrpt    5  1059.120 ±  17.679  ops/ms
EishayParseTreeUTF8Bytes.fastjson1        thrpt    5   654.592 ±   3.706  ops/ms
EishayParseTreeUTF8Bytes.jackson          thrpt    5   825.801 ±   3.161  ops/ms

EishayParseString.fastjson2               thrpt    5  2057.589 ±   9.382  ops/ms
EishayParseString.fastjson1               thrpt    5  1588.114 ±   4.540  ops/ms
EishayParseString.jackson                 thrpt    5   718.630 ±  14.570  ops/ms

EishayParseStringPretty.fastjson2         thrpt    5  1519.731 ± 108.501  ops/ms
EishayParseStringPretty.fastjson1         thrpt    5   441.860 ±  12.675  ops/ms
EishayParseStringPretty.jackson           thrpt    5   659.436 ±  14.518  ops/ms

EishayParseUTF8Bytes.fastjson2            thrpt    5  1580.093 ±  11.714  ops/ms
EishayParseUTF8Bytes.fastjson1            thrpt    5  1488.098 ±   7.587  ops/ms
EishayParseUTF8Bytes.jackson              thrpt    5   973.172 ±   4.252  ops/ms

EishayParseUTF8BytesPretty.fastjson2      thrpt    5  1623.723 ±   5.420  ops/ms
EishayParseUTF8BytesPretty.fastjson1      thrpt    5   434.529 ±   1.160  ops/ms
EishayParseUTF8BytesPretty.jackson        thrpt    5   861.123 ±   2.946  ops/ms
```

### 2.2.3 MacOS_M1Max_ARM_Zulu_JDK11

```
Benchmark                                  Mode  Cnt     Score     Error   Units
EishayParseTreeString.fastjson2           thrpt    5  1113.560 ±   2.853  ops/ms
EishayParseTreeString.fastjson1           thrpt    5   602.356 ±   3.139  ops/ms
EishayParseTreeString.jackson             thrpt    5   771.085 ±  56.116  ops/ms

EishayParseTreeUTF8Bytes.fastjson2        thrpt    5  1076.274 ±   4.028  ops/ms
EishayParseTreeUTF8Bytes.fastjson1        thrpt    5   549.811 ±   1.122  ops/ms
EishayParseTreeUTF8Bytes.jackson          thrpt    5   900.454 ±   4.688  ops/ms

EishayParseString.fastjson2               thrpt    5  2049.978 ±   8.870  ops/ms
EishayParseString.fastjson1               thrpt    5  1498.918 ±  18.825  ops/ms
EishayParseString.jackson                 thrpt    5   684.231 ±  10.414  ops/ms

EishayParseStringPretty.fastjson2         thrpt    5  1753.379 ±   7.210  ops/ms
EishayParseStringPretty.fastjson1         thrpt    5   379.946 ±   5.317  ops/ms
EishayParseStringPretty.jackson           thrpt    5   657.031 ±   7.039  ops/ms

EishayParseUTF8Bytes.fastjson2            thrpt    5  2000.253 ± 134.147  ops/ms
EishayParseUTF8Bytes.fastjson1            thrpt    5  1365.798 ±   6.996  ops/ms
EishayParseUTF8Bytes.jackson              thrpt    5   909.116 ±   2.941  ops/ms

EishayParseUTF8BytesPretty.fastjson2      thrpt    5  1630.228 ± 392.834  ops/ms
EishayParseUTF8BytesPretty.fastjson1      thrpt    5   367.705 ±   0.933  ops/ms
EishayParseUTF8BytesPretty.jackson        thrpt    5   883.384 ±   4.067  ops/ms
```

### 2.2.4 MacOS_M1Max_ARM_Zulu_JDK17

```
Benchmark                                  Mode  Cnt     Score     Error   Units
EishayParseTreeString.fastjson2           thrpt    5  1310.585 ±   4.254  ops/ms
EishayParseTreeString.fastjson1           thrpt    5   843.619 ±   3.138  ops/ms
EishayParseTreeString.jackson             thrpt    5   762.283 ±   2.127  ops/ms

EishayParseTreeUTF8Bytes.fastjson2        thrpt    5  1043.344 ±   6.560  ops/ms
EishayParseTreeUTF8Bytes.fastjson1        thrpt    5   768.128 ±   1.319  ops/ms
EishayParseTreeUTF8Bytes.jackson          thrpt    5   924.336 ±   3.618  ops/ms

EishayParseString.fastjson2               thrpt    5  2157.744 ±   7.418  ops/ms
EishayParseString.fastjson1               thrpt    5  2105.299 ±  11.867  ops/ms
EishayParseString.jackson                 thrpt    5   704.006 ±   6.809  ops/ms

EishayParseStringPretty.fastjson2         thrpt    5  1692.457 ±   7.409  ops/ms
EishayParseStringPretty.fastjson1         thrpt    5   499.127 ±  13.863  ops/ms
EishayParseStringPretty.jackson           thrpt    5   665.835 ±  11.313  ops/ms

EishayParseUTF8Bytes.fastjson2            thrpt    5  1473.672 ± 374.877  ops/ms
EishayParseUTF8Bytes.fastjson1            thrpt    5  1713.926 ±   4.349  ops/ms
EishayParseUTF8Bytes.jackson              thrpt    5   943.198 ±   3.717  ops/ms

EishayParseUTF8BytesPretty.fastjson2      thrpt    5  1297.958 ± 301.814  ops/ms
EishayParseUTF8BytesPretty.fastjson1      thrpt    5   460.399 ±   2.872  ops/ms
EishayParseUTF8BytesPretty.jackson        thrpt    5   832.620 ±   3.739  ops/ms
```

## 2.3 WriteString
* 测试代码 https://github.com/alibaba/fastjson2/blob/2.0.0/core/src/test/java/com/alibaba/fastjson_perf/eishay/EishayWrite.java

### 2.3.1 场景介绍及结论
* EishayWriteString场景，将JavaBean对象序列化为字符串。这个场景中，fastjson2比fastjson1和jackson分别有164%和85%的性能提升
* EishayWriteUTF8Bytes场景，将JavaBean对象序列化为UTF8格式的byte数组。这个场景中，fastjson2比fastjson1和jackson分别有185%和93%的性能提升

### 2.3.2 MacOS_M1Max_ARM_Zulu_JDK8

```
Benchmark                         Mode  Cnt     Score   Error   Units
EishayWriteString.fastjson2      thrpt    5  3076.439 ± 4.692  ops/ms
EishayWriteString.fastjson1      thrpt    5  1162.488 ± 9.076  ops/ms
EishayWriteString.jackson        thrpt    5  1664.961 ± 3.204  ops/ms

EishayWriteUTF8Bytes.fastjson2   thrpt    5  2868.597 ± 5.674  ops/ms
EishayWriteUTF8Bytes.fastjson1   thrpt    5  1005.945 ± 3.602  ops/ms
EishayWriteUTF8Bytes.jackson     thrpt    5  1481.545 ± 5.302  ops/ms
```

### 2.3.3 MacOS_M1Max_ARM_Zulu_JDK11

```
Benchmark                        Mode  Cnt     Score    Error   Units
EishayWriteString.fastjson2     thrpt    5  2816.795 ± 11.322  ops/ms
EishayWriteString.fastjson1     thrpt    5  1063.862 ±  7.016  ops/ms
EishayWriteString.jackson       thrpt    5  1617.422 ±  5.465  ops/ms

EishayWriteUTF8Bytes.fastjson2  thrpt    5  3051.648 ±  8.048  ops/ms
EishayWriteUTF8Bytes.fastjson1  thrpt    5  1033.902 ± 11.964  ops/ms
EishayWriteUTF8Bytes.jackson    thrpt    5  1381.491 ± 12.199  ops/ms
```

### 2.3.4 MacOS_M1Max_ARM_Zulu_JDK17

```
Benchmark                        Mode  Cnt     Score    Error   Units
EishayWriteString.fastjson2     thrpt    5  3064.658 ± 16.216  ops/ms
EishayWriteString.fastjson1     thrpt    5  1250.379 ±  6.057  ops/ms
EishayWriteString.jackson       thrpt    5  1682.306 ±  6.945  ops/ms

EishayWriteUTF8Bytes.fastjson2  thrpt    5  2895.860 ± 78.134  ops/ms
EishayWriteUTF8Bytes.fastjson1  thrpt    5  1015.617 ± 11.698  ops/ms
EishayWriteUTF8Bytes.jackson    thrpt    5  1599.584 ±  3.278  ops/ms
```
