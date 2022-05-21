## 1. 去掉graal不支持的代码
* 去掉com.alibaba.fastjson2.util#GB18030
* 去掉JDKUtils中和MethodHandles.Lookup
* 去掉ASM相关内容
* 去掉ObjectReaderInterface中Proxy相关的代码


## 2. 验证
* 执行命令
```
jbang --verbose --native Hello.java
```

```java
///usr/bin/env jbang "$0" "$@" ; exit $?
//JAVA 17
//DEPS io.goodforgod:graalvm-hint-processor:0.18.1
//DEPS io.goodforgod:graalvm-hint-annotations:0.18.1
//DEPS com.alibaba.fastjson2:fastjson2:2.0.4.graal

import com.alibaba.fastjson2.JSON;
import com.alibaba.fastjson2.TypeReference;
import com.alibaba.fastjson2.JSONReader;
import com.alibaba.fastjson2.util.UnsafeUtils;
import com.alibaba.fastjson2.util.JDKUtils;

import io.goodforgod.graalvm.hint.annotation.ReflectionHint;

import java.util.List;
import java.util.function.Function;
import java.nio.charset.StandardCharsets;

public class Hello {
    public static void main(String... args) throws Exception {
        User user = new User(1, "雷卷");
        // fastjson 2.0
        String jsonText = JSON.toJSONString(List.of(user));
        List<User> user2 = JSON.parseArray(jsonText, User.class);
        System.out.println(jsonText);
        System.out.println("Fastjson: " + user2.get(0).getNick());

        System.out.println(JSONReader.of("{}").getClass().getName());

        System.out.println("coder : " + UnsafeUtils.getStringCoder("aa"));
        System.out.println("coder : " + UnsafeUtils.getStringCoder(jsonText));
    }
}

@ReflectionHint
class User {
    private Integer id;
    private String nick;

    public User() {
    }

    public User(Integer id, String nick) {
        this.id = id;
        this.nick = nick;
    }

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public String getNick() {
        return nick;
    }

    public void setNick(String nick) {
        this.nick = nick;
    }
}
```