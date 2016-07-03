##取消单个请求
若要取消请求, 只需调用 `OkHttpRequest` 对象的 `cancel()` 方法即可.
```java
GetRequest getRequest = OkHttpUtils.get()
        .url("http://www.solidot.org/story") // 设置 URL
        .addParam("sid", 48793) // 添加请求参数, 作为 URL 的一部分
        .callback(new StringCallback() { // 设置 callback
            @Override
            public void onError(Call call, Exception e) {
                // do something
            }

            @Override
            public void onResponse(String s) {
                // do something
            }
        })
        .build();
getRequest.execute(); // 执行异步请求
getRequest.cancel(); // 取消此次请求
```

##根据 tag 取消请求
调用 `OkHttpBuilder` 的 `.tag(tag)` 方法设置 tag 后, 支持通过 `OkHttpUtils.getInstance().cancelTag(tag)` 方法取消.  
例如在 Activity 中, 当 Activity 销毁取消请求:
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    GetRequest getRequest = OkHttpUtils.get()
            .url("http://www.solidot.org/story") // 设置 URL
            .tag(this) // 设置一个 tag
            .addParam("sid", 48793) // 添加请求参数, 作为 URL 的一部分
            .callback(new StringCallback() { // 设置 callback
                @Override
                public void onError(Call call, Exception e) {
                    // do something
                }

                @Override
                public void onResponse(String s) {
                    // do something
                }
            })
            .build();
    getRequest.execute(); // 执行异步请求
}

@Override
protected void onDestroy() {
    super.onDestroy();
    // 可以取消同一个 tag 的所有请求
    OkHttpUtils.getInstance().cancelTag(this);
}
```
