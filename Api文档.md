# RxAPi

主要处理请求的API,

**包含RxGer, RxPost, RxDelete,RxPut, RxBody,RxFrom, RxUpLoad,RxDownLoad,**

使用之前请阅读[RxCallBack](https://github.com/Tamicer/Novate/wiki/RxCallBack)的介绍。

## RxGet
多种方式供你选择， 返回数据类型 ，参考请看[RxCallBack](https://github.com/Tamicer/Novate/wiki/RxCallBack)的解释。
***



**返回String**



       new Novate.Builder(this)
              .baseUrl("http://ip.taobao.com/")
              .build()
              .rxGet("service/getIpInfo.php", parameters, new RxStringCallback() {

            @Override
            public void onStart(Object tag) {
                super.onStart(tag);
                Toast.makeText(RequstActivity.this, tag.toString() + "开始了", Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onNext(Object tag, String response) {
                Toast.makeText(RequstActivity.this, response, Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onError(Object tag, Throwable e) {
                Toast.makeText(RequstActivity.this, e.getMessage(), Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onCancel(Object tag, Throwable e) {
                Toast.makeText(RequstActivity.this, tag.toString() + "取消了", Toast.LENGTH_SHORT).show();
            }
        });



**返回Bean**

     novate.rxGet("path or url", parameters, new RxResultCallback<ResultModel>() {


           
        });



**返回List**


      //简单数组
        new Novate.Builder(this)
                .baseUrl("http://xxx.com/")
                .build()
                .rxGet("service/getList", parameters, new RxListCallback<List<MusicBookCategory>>() {
                    @Override
                    public void onNext(Object tag, int code, String message, List<MusicBookCategory> response) {
                        Toast.makeText(RequstActivity.this, response.size() + "" + ":" + response.get(0).toString(), Toast.LENGTH_SHORT).show();
                    }


                    @Override
                    public void onError(Object tag, Throwable e) {
                        Toast.makeText(RequstActivity.this, e.getMessage(), Toast.LENGTH_SHORT).show();
                    }

                    @Override
                    public void onCancel(Object tag, Throwable e) {

                    }
                });

**返回File**


     novate.rxGet("path or url", null, new RxFileCallBack(filePath, "name.jpg") {



        });


## RxPost：



**返回String**



       novate.rxPost("path or url", parameters, new RxStringCallback() {

          
        });



**返回Bean**

     novate.rxPost("path or url", parameters, new RxResultCallback<ResultModel>() {


           
        });



**返回List**


     novate.rxPost("path or url", parameters, new RxListCallback<List<ResultModel>>() {


           ....

        });


**返回File**


     novate.rxPost("path or url", null, new RxFileCallBack(filePath, "name.jpg") {



        });

## RxUpLoad



以Body方式post数据，可以上报载文件，图片，多媒体文件等。
请查看：[怎么用Novate上传文件](https://github.com/Tamicer/Novate/wiki/%E4%B8%8A%E4%BC%A0%E6%96%87%E4%BB%B6)

## RxDownLoad
以get方式下载数据，可以下载文件，图片，多媒体文件。
请查看：[怎么用Novate下载文件](https://github.com/Tamicer/Novate/wiki/%E4%B8%8A%E4%BC%A0%E6%96%87%E4%BB%B6)  

# 普通API， 以不建议使用

## GET

```
        
        novate.executeGet("pathUrl", parameters（k-v）, new Novate.ResponseCallBack<NovateResponse<MyModel>>() {
        
            .....
        
        });
        
 ```       
## POST        
        
  ```     
        novate.executePost("pathUrl", parameters（k-v）, new Novate.ResponseCallBack<NovateResponse<MyModel>>() {
        
           .............
        
        });
        
```
        
## BODY


```
     novate.body(url, Object, new BaseSubscriber<ResponseBody>() {
            @Override
            public void onError(Throwable e) {

            }

            @Override
            public void onNext(ResponseBody responseBody) {

            }
        });
```

## FORM

```

        novate.form(url, new HashMap<K-V>(), new BaseSubscriber<ResponseBody>() {
            @Override
            public void onError(Throwable e) {

            }

            @Override
            public void onNext(ResponseBody responseBody) {

            }
        });
        
 ```       

## JSON
        
        
          novate.json(url, jsonString, new BaseSubscriber<ResponseBody>() {
            @Override
            public void onError(Throwable e) {
                
            }

            @Override
            public void onNext(ResponseBody responseBody) {

            }
        });        