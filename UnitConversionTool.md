````
/**
 * dip  转px
 * @param context
 * @param dpValue
 * @return
 */
 public static float dip2px(Context context,float dpValue)
````
    /**
     * dp 转 px
     * @param context
     * @param dpValue
     * @return
     */
    public static float dp2px(Context context,float dpValue)
````
/**
 * px  转  dip
 * @param context
 * @param pxValue
 * @return
 */
public static float px2dip(Context context, float pxValue)
````
    /**
     * px 转 dp
     * @param context
     * @param pxValue
     * @return
     */
    public static float px2dp(Context context,float pxValue)
````
/**
 * sp  装px
 * @param context
 * @param spValue
 * @return
 */
 public static float sp2px(Context context,float spValue)
````
    /**
     * px 转sp
     * @param context
     * @param pxValue
     * @return
     */
    public static float px2sp(Context context,float pxValue)
````
/**
 * Drawable转化为Bitmap
 * @param drawable
 * @return
 */
 public static Bitmap drawableToBitmap(Drawable drawable)
````
    /**
     * bitmap转drawable
     * @param context
     * @param bitmap
     * @return
     */
    public static Drawable bitmap2Drawable(Context context,Bitmap bitmap)
````
/**
 * 字符串  转  InputStream
 * @param s
 * @return
 */
 public static InputStream convertStringToInputStream(String s)
````
    /**
     *
     * @param is  InputStream  转  String
     * @return
     * @throws IOException
     */
    public static String convertInputStreamToString(InputStream is)
````
/**
 *  InputStream  转  String
 * @param is
 * @return
 */
 public static String convertInputStreamToStringByBR(InputStream is)
````
    /**
     * 本地文件转换为字符数组
     * @param filePath
     * @return
     */
    public static byte[] file2Byte(String filePath)
````
/**
 * 字节数组转换为本地文件
 * @param buf
 * @param filePath
 * @param fileName
 */
 public static void byte2File(byte[] buf,String filePath,String fileName)
````
    /**
     * bitmap 转 ByteArray
     * @param bitmap
     * @param needRecycle
     * @return
     */
    public static byte[] bitmap2ByteArray(Bitmap bitmap,boolean needRecycle)
````
/**
 * 网络url转Bitmap
 * @param url
 * @return
 */
 public static Bitmap url2Bitmap(Context context, String url)
````