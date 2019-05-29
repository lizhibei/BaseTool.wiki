**1. 调用**
````
 new AndSelectImage().withActivity(this)
                        .withNumber(1) //选择图片或者视频的数量
                        .withRequestCode(SELECT_VIDEO) //requestCode
                        //选择类型 AndSelectImage.TYPE_IMAGE选择图片 AndSelectImage.TYPE_VIDEO选择视频
                        .withType(AndSelectImage.TYPE_IMAGE) 
                        //如果是选择视频可以设置选中视频的最大容量 如35最大值为35M
                        .withVideoMax(35)
                        .withTitle("页面标题")
                        //列数
                        .withColumnNumber(4)
                        //是否显示拍摄照片或者拍摄视频
                        .withTakePhoto(false)
                        .start();
````
1. 回调
````
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent intent) {
        if(resultCode==RESULT_OK){
            Bundle bundle=intent.getExtras();
            switch (requestCode){
                //选择图片
                case SELECT_IMAGE:
                    ArrayList<ItemEntity> list=bundle.getParcelableArrayList(AndSelectImage.SELECT_IMAGE);
                    data.clear();
                    if(list!=null&&list.size()>0){
                        for(int i=0;i<list.size();i++){
                            ItemEntity itemEntity=list.get(i);
                            data.add(itemEntity.getPath());
                        }
                    }
                    adapter.notifyDataSetChanged();
                    break;
                    //选择视频返回
                case SELECT_VIDEO:
                    ArrayList<ItemEntity> l=bundle.getParcelableArrayList(AndSelectImage.SELECT_VIDEO);
                    data.clear();
                    if(l!=null&&l.size()>0){
                        for(int i=0;i<l.size();i++){
                            ItemEntity itemEntity=l.get(i);
                            data.add(itemEntity.getPath());
                        }
                    }
                    adapter.notifyDataSetChanged();
                    break;
            }
        }
    }
````