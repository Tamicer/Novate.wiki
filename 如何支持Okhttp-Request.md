# OkHTTP姿势

喜欢okhtp姿势的朋友可以继续使用姿势：

      Request request =
                new Request.Builder()
                        .get()
                        .url("you url")
                        .build();

        OkHttpClient client = new OkHttpClient();
        final Call call = client.newCall(request);
        call.enqueue(new RxStringCallback() {

            @Override
            public void onError(Object tag, Throwable e) {
            }

            @Override
            public void onCancel(Object tag, Throwable e) {

            }

            @Override
            public void onNext(Object tag, String response) {

            }
        });