依然是通过配置 OkhttpClient，框架中提供了一个 [HttpsUtils][0] 类

 - 设置可访问所有 https 站点
```java
HttpsUtils.SSLParams sslParams = HttpsUtils.getSSLParams(null, null, null);
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .sslSocketFactory(sslParams.sslSocketFactory, sslParams.trustManager)
        .hostnameVerifier(new UnSafeHostnameVerifier())
        //其他配置
        .build();
OkHttpUtils.initClient(okHttpClient);
```
 - 设置具体的证书
```java
InputStream[] certificates = new InputStream[]{new FileInputStream("filePath")};
HttpsUtils.SSLParams sslParams = HttpsUtils.getSSLParams(certificates, null, null);
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .sslSocketFactory(sslParams.sslSocketFactory, sslParams.trustManager)
        .hostnameVerifier(new UnSafeHostnameVerifier())
        //其他配置
        .build();
OkHttpUtils.initClient(okHttpClient);
```
 - 双向认证
```java
InputStream[] certificates = new InputStream[]{new FileInputStream(certificateFilePath)};
InputStream bksFile = new FileInputStream(bksFilePath);
HttpsUtils.SSLParams sslParams = HttpsUtils.getSSLParams(certificates, bksFile, bksPassword);
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .sslSocketFactory(sslParams.sslSocketFactory, sslParams.trustManager)
        .hostnameVerifier(new UnSafeHostnameVerifier())
        //其他配置
        .build();
OkHttpUtils.initClient(okHttpClient);
```

 [0]: https://github.com/aa65535/okhttputils/blob/master/src/main/java/utils/okhttp/https/HttpsUtils.java