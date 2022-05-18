# FASTJSON v2 JSONSchema的支持

在fastjson 2.0.4版本之后，提供了JSONSchema的支持，具体JSON Schema的规范，参考 https://json-schema.org/

## 1. 通过构造JSONSchema对象直接校验

```java
JSONSchema jsonSchema = JSON.parseObject("{\n" +
        "  \"properties\": {\n" +
        "    \"country\": {\n" +
        "      \"const\": \"United States of America\"\n" +
        "    }\n" +
        "  }\n" +
        "}").to(JSONSchema::of);

assertTrue(JSON.parseObject("{ \"country\": \"United States of America\" }")
        .isValid(jsonSchema));

assertFalse(JSON.parseObject("{ \"country\": \"Canada\" }")
                .isValid(jsonSchema)
);
```

## 2. 在JSONField上配置schema
2.0.4版本后，可以在Annotation JSONField上配置schema校验输入的json数据

```java
@Test
public void test25() {
    JSON.parseObject("{\"value\":{}}", Bean25.class);
    JSON.parseObject("{\"value\":{\"id\":123}}", Bean25.class);
    JSON.parseObject("{\"value\":{\"name\":\"xxx\"}}", Bean25.class);

    assertThrows(JSONSchemaValidException.class,
            () -> JSON.parseObject("{\"value\":{\"id\":\"123\", \"name\":\"xx\"}}", Bean25.class)
    );
}

public static class Bean25 {
    @JSONField(schema = "{'maxProperties':1}")
    public Item value;
}

public static class Item {
    public Integer id;
    public String name;
}
```

## 3. 在JSONType上配置schema
2.0.4版本后，可以在Annotation JSONType上配置schema校验输入的json数据

```java
@Test
public void test26() {
    JSON.parseObject("{}", Bean26.class);
    JSON.parseObject("{\"id\":123}", Bean26.class);
    JSON.parseObject("{\"name\":\"xxx\"}", Bean26.class);

    assertThrows(JSONSchemaValidException.class,
            () -> JSON.parseObject("{\"id\":\"123\", \"name\":\"xx\"}", Bean26.class)
    );
}

@JSONType(schema = "{'maxProperties':1}")
public static class Bean26 {
    public Integer id;
    public String name;
}
```