# RxAPi

## RxGet
多种方式供你选择


**返回String**



       novate.rxGet("path or url", parameters, new RxStringCallback() {

          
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
