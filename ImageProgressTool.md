````
    /**
     * 图片按比例大小压缩方法（根据路径获取图片并压缩）
     * @param srcPath
     * @return
     */
   public static Bitmap getImage(String srcPath)
````
    /**
     * 图片按比例大小压缩方法（根据Bitmap图片压缩）
     * @param image
     * @return
     */
    public static Bitmap comp(Bitmap image)
````
    /**
     * 质量压缩Bitmap返回字节数组
     * @param bitmap
     * @param maxOptions 图片大小缩放到小于maxOptions
     * @return
     */
    public static byte[] compressImage2byte(Bitmap bitmap,int maxOptions)
````
    /**
     * 对Bitmap质量压缩
     * @param image
     * @return
     */
    public static Bitmap compressImage2Bitmap(Bitmap image)
````