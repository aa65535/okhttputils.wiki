默认情况下，将使用如下的 OkhttpClient 对象
```java
okHttpClient = new OkHttpClient.Builder()
        .cookieJar(new CookieJarImpl(new MemoryCookieStore())) // 启用内存 Cookie
        .build();
```
如果你有任何配置，可以使用 `OkHttpUtils.initClient(okHttpClient)` 方法进行设置.  
注意: `initClient()` 方法只能在 `OkHttpUtils.getInstance()` 方法调用之前执行, 切只能调用一次.  

例如在 Android 的 Application 中初始化:
```java
public class App extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        OkHttpClient okHttpClient = new OkHttpClient.Builder()
                .cookieJar(new CookieJarImpl(new MemoryCookieStore()))
                .connectTimeout(30, TimeUnit.SECONDS)
                .build();
        OkHttpUtils.initClient(okHttpClient);
    }
}
```
