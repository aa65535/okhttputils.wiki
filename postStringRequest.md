```java
OkHttpUtils.postString()
        .url(url)
        .content(content) // 待 POST 的字符串内容
        .callback(new StringCallback() {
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
        .execute();
```
