 # Custom Api 

novate默认的`BaseApiService`无法满足你的需求时，novate同样支持你自己的`ApiService`。

## 定义APi 同Retrofit的APi
 **MyApi**
    
       
     public interface MyApi {

      @GET("url")
      Observable<MyBean> getdata(@QueryMap Map<String, String> maps);
   
     }
     
 ## Execute
    
调用`Call()`

     MyApi myApi = novate.create(MyApi.class);

     novate.call(myApi.getdata(parameters),
                new BaseSubscriber<MyBean>{
                '''''''
                });

    }
 