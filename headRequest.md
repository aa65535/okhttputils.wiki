```java
OkHttpUtils.head()
        .url(url)
        .addParam(name, value) // 请求参数, 作为 URL 的一部分
        .callback(new MyCallback())
        .build()
        .execute();
```
