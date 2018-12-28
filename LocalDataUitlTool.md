###  获取LocalDataUitlTool对象
````
LocalDataUitlTool localDataUitlTool=LocalDataUitlTool.getInstance(context);

````
### 用法

````
/**
 * 获取本地的视频列表 并且会获取视频存储的文件夹列表
 * @return
 */
 public  List<ItemEntity> getVideotList()
````
````
/**
 * 获取本地所有图片链接 并且会获取图片存储的文件夹列表
 * @return
 */
 public  List<ItemEntity> getImageList()
````
````
/**
 * 获取视频或者图片文件夹列表
 * 在调用此方法前必须先调用getVideotList或者getImageList
 * @return
 */
 public List<Floder> getImageFloders()
````
````
/**
 * 获得指定文件夹下的照片
 * @param floder
 * @return
 */
 public List<ItemEntity> getFolderImages(Floder floder)
````
````
/**
 * 获得指定文件夹下的所有图片
 * @param parentPath
 * @return
 */
 public String[] getImagesArray(String parentPath)
````
    /**
     * 读取Assets文件夹下面的文件
     * @param context
     * @param fileName
     * @return
     */
    public String readAssets(Context context,String fileName)
````