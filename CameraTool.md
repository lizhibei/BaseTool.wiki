**用法：**
1.  在AndroidManifest中加入camera权限
```
 <uses-feature android:name="android.hardware.camera"
        android:required="true" />
```
```
    /**
     * 录制视频
     * @param activity
     * @param flag requestCode
     * @return
     */
    public static String takeVideo(Activity activity,int flag)

    /**
     * 拍照
     * @param activity
     * @param flag requestCode
     * @return
     */
    public static String takePicture(final Activity activity, final int flag)
```