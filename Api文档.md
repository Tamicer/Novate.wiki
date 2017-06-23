# RxAPi

RxGet为例子：多种方式供你选择


**String**



       novate.rxGet("path or url", parameters, new RxStringCallback() {

          
        });



**Bean**

     novate.rxGet("path or url", parameters, new RxResultCallback<ResultModel>() {


           
        });



**List**


     novate.rxGet("path or url", parameters, new RxListCallback<List<ResultModel>>() {


           ....

        });


**File**


     novate.rxGet("path or url", null, new RxFileCallBack(filePath, "name.jpg") {



        });