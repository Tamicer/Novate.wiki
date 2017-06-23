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