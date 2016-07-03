默认情况下，将使用如下的配置生成 OkhttpClient
```java
okHttpClient = new OkHttpClient.Builder()
        .cookieJar(new CookieJarImpl(new MemoryCookieStore()))
        .build();
```
如果你有任何配置，可以使用 `OkHttpUtils.initClient(okHttpClient)` 方法进行设置。  
注意：`initClient()` 方法只能在 `OkHttpUtils.getInstance()` 方法调用之前执行。  

在 Android 的 Application 中初始化：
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
