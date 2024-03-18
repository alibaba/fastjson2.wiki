# 如何编写运行最快的代码
fastjson2目标是高性能的JSON工具库，这篇文档介绍fastjson2用到的一些编程技巧，用于帮助贡献者和研究了解fastjson.

# 根据不同的JVM版本使用不同的实现。
* String在JDK 8和JDK 9及之后的版本有很大不同，fastjson2对此有不同的实现。