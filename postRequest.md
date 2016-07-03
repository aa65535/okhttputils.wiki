```java
OkHttpUtils.post()
    .url("http://www.solidot.org/dologin") // 请求的 URL
    .addParam("username", username) // 请求参数
    .addParam("passwd", passwd)
    .addFile("name", file.getName(), file) // Form表单形式上传文件
    .callback(new StringCallback() { // 回调
        @Override
        public void onError(Call call, Exception e) {
            // do something
        }

        @Override
        public void onResponse(String s) {
            // do something
        }
    })
    .build()
    .execute(); // 异步执行
```
