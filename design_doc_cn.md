# 1. 使用场景
## 1.1 服务器应用
1. 高性能
2. 定制化序列化/反序列化
3. 支持模块化，按需装载
4. 针对JDK 8/JDK 9不同的字符串实现优化
5. 静态化加速
6. 安全，不能有反序列化安全问题
7. 同一套API支持JSON/JSONB两种协议

## 1.2 大数据
1. 部分解析
2. JSONPath是一等公民

## 1.3 Android客户端
1. 首次执行性能要足够好
2. 静态化加速
3. 同一套API支持JSON/JSONB两种协议



# 2. 类图
## 1.1 Reader类结构
![image](https://user-images.githubusercontent.com/1166785/164445653-58b1ac82-312a-4a5d-b754-c6d24c538d7d.png)

## 2.2 Writer类结构
![image](https://user-images.githubusercontent.com/1166785/164445709-f689b3fd-babc-4a64-bb35-b21c883ba12e.png)

# 3. 解析关键算法
![image](https://user-images.githubusercontent.com/1166785/164445758-599cbc59-6f97-4dde-947a-c2fe8892da49.png)

![image](https://user-images.githubusercontent.com/1166785/164445784-d35cf89c-a081-4db3-9abf-079e38610582.png)
