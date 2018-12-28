### 布局
````
  <com.dengjinwen.basetool.library.function.bottomnavigation.BottomNavigationBar
        android:id="@+id/bottom_bnv"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

    </com.dengjinwen.basetool.library.function.bottomnavigation.BottomNavigationBar>
````
### 用法
**1. 初始化**
````
        //item的右上角文字
       TextBadgeItem textBadgeItem=new TextBadgeItem();
       textBadgeItem.setBackgroundColor(Color.RED);
       textBadgeItem.setTextColor(Color.WHITE);
       textBadgeItem.setText("99");

        bottom_bnv=findViewById(R.id.bottom_bnv);
        bottom_bnv.setMode(BottomNavigationBar.MODE_FIXED);
        bottom_bnv.setBackgroundStyle(BottomNavigationBar.BACKGROUND_STYLE_STATIC);
        bottom_bnv.setBarBackgroundColor(android.R.color.white);
        bottom_bnv.addItem(new BottomNavigationItem(R.mipmap.gb_sy_h,"主页")
                               .setInactiveIcon(getResources().getDrawable(R.mipmap.gb_sy))
                               .setActiveColorResource(R.color.tab_color).setBadgeItem(textBadgeItem))
                  .addItem(new BottomNavigationItem(R.mipmap.gb_gwc_h,"购物车")
                               .setInactiveIcon(getResources().getDrawable(R.mipmap.gb_gwc))
                               .setActiveColorResource(R.color.tab_color))
                  .addItem(new BottomNavigationItem(R.mipmap.gb_nav_kf_h,"客服")
                               .setInactiveIcon(getResources().getDrawable(R.mipmap.gb_kf))
                               .setActiveColorResource(R.color.tab_color))
                  .addItem(new BottomNavigationItem(R.mipmap.gb_nav_wd_h,"我的")
                               .setInactiveIcon(getResources().getDrawable(R.mipmap.gb_wd))
                               .setActiveColorResource(R.color.tab_color))
                  .setFirstSelectedPosition(0)
                  .setActiveColor(R.color.tab_color)
                  .setInActiveColor(R.color.tab_text_unselect)
                  .initialise();//初始化
````
**2.回调**
````
public class MainActivity extends BaseActivity implements BottomNavigationBar.OnTabSelectedListener
````
实现OnTabSelectedListener接口
````
   //item被选中的回调方法
  @Override
    public void onTabSelected(int i) {
    }
   //item取消选择的回调方法
   @Override
    public void onTabUnselected(int i) {
    }
````
