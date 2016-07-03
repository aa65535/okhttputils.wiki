若要创建 OkHttpRequest, 需要使用对应的 OkHttpBuilder

OkHttpBuilder 的继承关系
 - OkHttpBuilder `XxxBuilder 的基类, 调用 build() 方法后生成对应的 XxxRequest 实例`
   - ParamsBuilder `带参数的 RequestBuilder 的基类`
     - GetBuilder `GetRequest 的 Builder`
       - HeadBuilder `HeadRequest 的 Builder`
     - PostFormBuilder `PostFormRequest 的 Builder`
   - PostFileBuilder `PostFileRequest 的 Builder`
   - PostStringBuilder `PostStringRequest 的 Builder`
   - OtherBuilder `OtherRequest 的 Builder`

OkHttpRequest 的继承关系
 - OkHttpRequest `XxxRequest 的基类, 调用 newBuilder() 方法后可以创建新的 XxxBuilder 实例`
   - GetRequest `对应于 GET 请求`
     - HeadRequest `对应于 HEAD 请求`
   - PostFormRequest `对应于 POST 请求`
   - PostFileRequest `对应于 POST File 请求`
   - PostStringRequest `对应于 POST String 请求`
   - OtherRequest `对应于 PUT / DELETE / PATCH 请求`

`XxxRequest` 实例创建后可以调用 `response()` 方法发起同步请求, 或者调用 `execute()` 方法发起异步请求.
