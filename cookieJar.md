默认 OkhttpClient 是支持在内存保存 Cookie/Session 的
```java
okHttpClient = new OkHttpClient.Builder()
        .cookieJar(new CookieJarImpl(new MemoryCookieStore())) // 将 Cookie 保存在内存
        .build();
```
如果需要以其他形式保存 Cookie/Session ，可以创建 CookieStore 的实现类，并按照上面代码中的方式创建 `okHttpClient` 并调用 `OkHttpUtils.initClient(okHttpClient)` 配置 okHttpClient。