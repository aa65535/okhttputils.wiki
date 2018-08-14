调用 `OkHttpBuilder` 实例的 `callback(callback)` 方法传入一个 [Callback][0] 对象,  
在不传入 `Callback` 对象时, 默认使用 `Callback.CALLBACK_DEFAULT` 对象.  
目前内部包含 [StringCallBack][1], [FileCallBack][1], 可以根据自己的需求去自定义 Callback.  

例如希望回调User对象:
```java
public abstract class UserCallback extends Callback<User> {
    @Override
    public User parseNetworkResponse(Response response) throws Exception {
        return new Gson().fromJson(response.body().charStream(), User.class);
    }
}

OkHttpUtils.post()
        .url(url)
        .addParam("username", username)
        .addParam("password", password)
        .callback(new UserCallback() {
            @Override
            public void onError(Call call, Exception e) {
                // do something
            }

            @Override
            public void onResponse(User user) {
                // do something
            }
        })
        .build()
        .execute();
```

当然，可以写一个更通用的:
```java
public abstract class GsonCallback<T> extends Callback<T> {
    private volatile Type mType;
    private static volatile Gson mGson;

    /**
     * 获取泛型 <T> 的类型
     * 子类可用选择重写
     */
    protected Type getType() {
        return getSuperclassTypeParameter(getClass());
    }

    private Type typeOfT() {
        if (null == mType)
            mType = getType();
        return mType;
    }

    public static synchronized Gson getGson() {
        if (null == mGson)
            mGson = new Gson();
        return mGson;
    }

    public static Type getSuperclassTypeParameter(Class<?> subclass) {
        Type superclass = subclass.getGenericSuperclass();
        if (superclass instanceof Class) {
            throw new RuntimeException("Missing type parameter.");
        }
        ParameterizedType parameterized = (ParameterizedType) superclass;
        return $Gson$Types.canonicalize(parameterized.getActualTypeArguments()[0]);
    }

    @Override
    public T parseNetworkResponse(Response response) throws Exception {
        return getGson().fromJson(response.body().charStream(), typeOfT());
    }

    @Override
    public void onError(Call call, Exception e) {
        Toast.makeText(Utils.getApplication(), Html.fromHtml(e.getMessage()), Toast.LENGTH_LONG).show();
    }
}

// 使用 GsonCallback
OkHttpUtils.post()
        .url(url)
        .addParam("username", username)
        .addParam("password", password)
        .callback(new GsonCallback<User>() {
            @Override
            public void onResponse(User user) {
                // do something
            }
        })
        .build()
        .execute();

OkHttpUtils.get()
        .url(url)
        .callback(new GsonCallback<List<City>>() {
            @Override
            public void onResponse(List<City> cities) {
                // do something
            }
        })
        .build()
        .execute();
```

上面使用 `GsonCallback` 的方式都是匿名类的形式, 如果要使用 `GsonCallback` 的子类, 需要子类重写 `getType()` 方法:
```java
// 对于所有请求都统一返回如下形式的项目来说, 写一个 ResultCallback 可以简化处理
public class Result<T> {
    private int success;
    private int status;
    private String message;
    private T data;
    // getter setter 方法省略
}

public abstract class ResultCallback<T> extends GsonCallback<Result<T>> {
    @Override
    protected Type getType() {
        // 如果是 extends GsonCallback<Result<User>> 这种形式,
        // 则写成 return $Gson$Types.newParameterizedTypeWithOwner(null, Result.class, User.class);
        return $Gson$Types.newParameterizedTypeWithOwner(null, Result.class, getSuperclassTypeParameter(getClass()));
    }

    @Override
    public void onResponse(Result<T> result) {
        if (1 == result.getStatus())
            onRequestFinish(result.getData());
        else
            onFailure(result.getStatus(), result.getMessage());
    }

    public void onFailure(int status, String message) {
    }

    public abstract void onRequestFinish(T t);
}

// 使用 ResultCallback
OkHttpUtils.post()
        .url(url)
        .addParam("username", username)
        .addParam("password", password)
        .callback(new ResultCallback<User>() {
            @Override
            public void onRequestFinish(User user) {
                // do something
            }
        })
        .build()
        .execute();

OkHttpUtils.get()
        .url(url)
        .callback(new ResultCallback<List<City>>() {
            @Override
            public void onRequestFinish(List<City> cities) {
                // do something
            }
        })
        .build()
        .execute();
```

 [0]: https://github.com/aa65535/okhttputils/blob/master/src/main/java/utils/okhttp/callback/Callback.java
 [1]: https://github.com/aa65535/okhttputils/blob/master/src/main/java/utils/okhttp/callback/StringCallback.java
 [2]: https://github.com/aa65535/okhttputils/blob/master/src/main/java/utils/okhttp/callback/FileCallBack.java
