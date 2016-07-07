默认 OkhttpClient 是不保存 Cookie/Session 的, 可以做如下配置
```java
okHttpClient = new OkHttpClient.Builder()
        .cookieJar(new CookieJarImpl(new MemoryCookieStore())) // 将 Cookie 保存在内存
        //其他配置
        .build();
OkHttpUtils.initClient(okHttpClient);
```
如果需要以其他形式保存 Cookie/Session , 可以创建 CookieStore 的实现类，并按照上面代码中的方式传入对应的实例.
