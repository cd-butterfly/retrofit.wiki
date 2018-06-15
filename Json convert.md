retrfoit 内置了FastJson作为json转换器,但需要将JsonBeanRequest作为请求request的javaBean的基类，将JsonBeanResponse作为返回Response基类。可以拆分使用。如果使用[Gson](https://github.com/google/gson)的[GsonConvert](https://github.com/square/retrofit/tree/master/retrofit-converters/gson)，可以忽略。阅读过Retrofit源码可以发新，retrofit在有多个convert时，会遍历添加过的convert(遍历顺序为从末尾开始,即addConverterFactory的最后一个开始)，GsonConvert并没有对类型做判断,代表将所有的类型都使用其作为转换器,如果没有注意添加convert的顺序，会有一些问题。

```
public class BaseResponse extends JsonBeanResponse {
    public String errorCode;
    public String message;
}
```

```
public class BaseRequest extends JsonBeanRequest {
    public String platform;
}
```