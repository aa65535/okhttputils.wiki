```java
OkHttpUtils.postFile()
        .url(url)
        .file(new File(filePath)) // 待提交的文件
        .mediaType(MediaType.parse("image/png"))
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
