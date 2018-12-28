```
     /**
     * 获取屏幕宽度
     * @param context
     * @return
     */
    public static int getScreenWidth(Context context)

    /**
     * 得到屏幕高度
     * @param context
     * @return
     */
    public static int getScreenHeight(Context context)

    /**
     * 获得状态栏高度
     * @param context
     * @return
     */
    public int getStatusBarHeight(Context context)

    /**
     * 获取虚拟导航键的高度
     * @param context
     * @return
     */
    public static int getVirtualBarHeight(Context context)
```
    /**
     * 设置头部状态栏
     * 根布局需要是FrameLayout,并且要在FrameLayout下加入header_empty布局。
     * @param context
     * @param view FrameLayout下的header_empty
     * @param color 状态栏背景颜色
     * @param style tag为1时头部是正常的白色标题栏头部；tag为2时头部是图片
     */
    public void setHead(Activity context, View view, int color, StatusBarStyle style)
````
