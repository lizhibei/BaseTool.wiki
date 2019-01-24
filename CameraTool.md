**基本配置：**
1.  在AndroidManifest中加入camera权限
```
 <uses-feature android:name="android.hardware.camera"
        android:required="true" />
```
2. 在res目录下新建xml文件夹并在该文件夹下创建provider_paths.xml文件，代码如下
```
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <external-path name="external_files" path="."/>
</paths>
```
3. 在AndroidManifest.xml配置 provider
```
  <provider
       android:name="android.support.v4.content.FileProvider"
       android:authorities="${applicationId}.fileprovider"
       android:exported="false"
       android:grantUriPermissions="true">
       <meta-data
            android:name="android.support.FILE_PROVIDER_PATHS"
            android:resource="@xml/provider_paths"/>
 </provider>
```
**用法：**
```
    /**
     * 录制视频
     * @param activity
     * @param flag requestCode
     * @return
     */
   public  String takeVideo(Activity activity,int flag,PermissionFailListener listener)

    /**
     * 拍照
     * @param activity
     * @param flag requestCode
     * @return
     */
    public  String takePicture(final Activity activity, final int flag,PermissionFailListener listener)
```