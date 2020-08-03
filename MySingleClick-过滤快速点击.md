````
        findViewById(R.id.button).setOnClickListener(new View.OnClickListener() {
            //方法的参数必须要有View v参数，否则无效
            @MySingleClick
            @Override
            public void onClick(View v) {
                log.e("11111执行了");
            }
        });
````