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
getRequest.newBuilder().addParam("sid", 48799).build().execute(); // 更改请求参数后再次执行
```
