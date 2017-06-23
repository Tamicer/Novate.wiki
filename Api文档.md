# RxAPi

## RxGet
多种方式供你选择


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


     novate.rxGet("path or url", parameters, new RxListCallback<List<ResultModel>>() {


           ....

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
