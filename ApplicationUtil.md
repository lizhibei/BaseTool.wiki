````
 /**
  * 获得版本号
  * @param context
  * @return
  */
  public static int getLocalVersionCode(Context context)
````
    /**
     * 获得版本名称
     * @param context
     * @return
     */
    public static String getLocalVersionName(Context context)
````
/**
 * 获得包名
 * @param context
 * @return
 */
 public static String getPackageName(Context context)
````
    /**
     * 获取当前应用语言
     */
    public static Locale getCurrentLanguage()
````
/**
 * 安装apk
 * @param fileName
 */
 public static void installAPK(Context context,String fileName)
````
安装apk为了适配7.0以上版本还需要一些配置
1. 在res目录上创建xml文件夹，并创建provider_paths.xml文件，文件内容如下：
````
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <external-path name="external_files" path="."/>
</paths>
````
2. 在AndroidManifes.xml配置如下
````
        <provider
            android:name="android.support.v4.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/provider_paths"/>
        </provider>
````
