```java
OkHttpUtils.put() // also can use delete(), patch()
        .url(url)
        .requestBody(requestBody)
        .callback(new MyCallback())
        .build()
        .execute();
```
