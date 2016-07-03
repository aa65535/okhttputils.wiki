初始化 `OkhttpClient` 时, 可通过设置拦截器实现.
```java
public class LoggerInterceptor implements Interceptor {
    private boolean loged;

    public LoggerInterceptor(boolean loged) {
        this.loged = loged;
    }

    @Override
    public Response intercept(Chain chain) throws IOException {
        Request request = chain.request();
        Response response = chain.proceed(request);
        return logForResponse(response);
    }

    private Response logForResponse(Response response) {
        if (!loged)
            return response;
        try {
            StringBuilder sb = new StringBuilder("\n");
            sb.append("url: ").append(response.request().url()).append('\n')
                    .append("code: ").append(response.code());
            if (!TextUtils.isEmpty(response.message()))
                sb.append('\n').append("message: ").append(response.message()).append('\n');
            ResponseBody body = response.body();
            MediaType mediaType = body.contentType();
            String resp = body.string();
            body.close();
            sb.append("response: ").append(resp);
            LOG.v(sb.toString());
            return response.newBuilder().body(ResponseBody.create(mediaType, resp)).build();
        } catch (Exception e) {
            e.printStackTrace();
        }
        return response;
    }
}

// 设置拦截器
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .addInterceptor(new LoggerInterceptor(BuildConfig.DEBUG))
        .connectTimeout(30, TimeUnit.SECONDS)
        .build();
OkHttpUtils.initClient(okHttpClient);
```
学习关于 `OkHttp Interceptor` 的知识，请到 [OkHttp Interceptors](https://github.com/square/okhttp/wiki/Interceptors).
