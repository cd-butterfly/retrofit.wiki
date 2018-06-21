retrofit是基于Retrofit2的封装

在自定义的Application中初始化配置。
```
RetrofitManager.Config.Builder builder = new RetrofitManager.Config.Builder();

HashMap<String, String> hashMap = new HashMap<>();
hashMap.put("pt", "android");
hashMap.put("timestamp", String.valueOf(System.currentTimeMillis()));

builder.setBaseUrl(BuildConfig.BASE_URL).
        setSignFactory(new Sign.Factory() {
            @Override
            public Sign get() {
                return new Sign() {
                    @Override
                    public Map<String, Object> sign(Map<String, Object> map, String signKey) {
                        return SignUtil.sign(map, signKey);
                    }

                    @Override
                    public String sign(String source, String signKey) {
                        return SignUtil.sign(source, signKey);
                    }

                    @Override
                    public String getSignKey() {
                        return BuildConfig.SECRET_KEY;
                    }
                };
            }
        }).
        setLog(true).
        setHeaders(hashMap);

RetrofitManager.init(builder.build());
```

定义Service,使用@Service注解，将会自动生成一个叫Api的类，自动生成 getTestApi的方法，返回TestApi的实例。alias 值可以自定义方法名称，此例子生成名称为getTestApiName方法,baseUrl为单独设置此Api使用的baseUrl
使用@POST注解请求为post请求，地址为baseUrl + "api/test",可以使用完整Url，retrofit会忽略配置中的baseUrl
使用@Body注解参数。
```
@Service(alias = "TestApiName",baseUrl = "http://www.baidu.com")
public interface TestApi {

    /**
     */
    @POST("api/test")
    Call<JsonBeanResponse> getTest(@Body BaseBean bean);

}
```
请求参数，使用javabean方式,定义字段。如
```
public class LoginBean extends BaseRequest {
    public String Name;
    public String Password;
}
```

请求Callback可以自定义。如果需要根据生命周期取消请求，自定义callback，并继承LifeCallback。并根据业务code来做处理返回。

文件下载，定义Api
设置文件名称，下载地址,保存路径，以及请求回调，用户进度监听。
此可以作为一些小文件下载方法。如IM中的图片，音频，视频等。
```
@POST
Call<File> download(@Url String url, @Body FileDownloadRequest fileDownloadRequest);

FileDownloadRequest fileDownloadRequest = new FileDownloadRequest();
fileDownloadRequest.setFileName("pic.jpg");
fileDownloadRequest.setSavPath(mainActivity.getExternalCacheDir().getPath());
fileDownloadRequest.setProgressResponseListener(new ProgressResponseBody.ProgressResponseListener() {
    @Override
    public void onResponseProgress(long bytesRead, long contentLength, boolean done) {
        Log.i("Retrofit","bytesRead "  + bytesRead + " contentLength " + contentLength);
    }
});
Api.getTestApiName().download(url,fileDownloadRequest).enqueue(new LifeCallAdapterFactory.LifeCallback<JsonBeanResponse>(mainActivity) {
    @Override
    public void onResponse(Call call, Response response) {

    }

    @Override
    public void onFailure(Call call, Throwable t) {

    }
});
``` 
