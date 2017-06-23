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

## rxUploadWithBody

以Body方式post数据，可以上报文件，图片等。

   String mPath = uploadPath; //"you File path ";
    String url = "http://workflow.tjcclz.com/GWWorkPlatform/NoticeServlet?GWType=wifiUploadFile";

    novate.rxUploadWithBody(url, new File(mPath), new RxStringCallback() {

        @Override
        public void onProgress(Object tag, float progress, long downloaded, long total) {
            super.onProgress(tag, progress, downloaded, total);
            LogWraper.d("uplaod", "tag:" + tag.toString() + "progress:"+ progress);
            updateProgressDialog((int) progress);

        }

        @Override
        public void onStart(Object tag) {
            super.onStart(tag);
            showPressDialog();
        }

        @Override
        public void onNext(Object tag, String response) {
            LogWraper.d("novate", response);
            Toast.makeText(ExempleActivity.this, "成功", Toast.LENGTH_SHORT).show();
        }

        @Override
        public void onError(Object tag, Throwable e) {
            Toast.makeText(ExempleActivity.this, e.getMessage(), Toast.LENGTH_SHORT).show();

        }

        @Override
        public void onCancel(Object tag, Throwable e) {


        }

        @Override
        public void onCompleted(Object tag) {

            dismissProgressDialog();
        }
    });

}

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