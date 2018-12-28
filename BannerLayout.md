### 布局
````
  <com.dengjinwen.basetool.library.function.banner.BannerLayout
        android:id="@+id/banner_bl"
        android:layout_width="match_parent"
        android:layout_height="180dp">

    </com.dengjinwen.basetool.library.function.banner.BannerLayout>
````
### 用法
**1. 初始化 轮播图数据**
````
   List<IBannerEntity> mList = new ArrayList<>();
   for (int i = 0; i < imgs.length; i++) {
       BannerEntity bannerEntity = new BannerEntity();
       bannerEntity.setAdImg(imgs[i]); //设置网络图片
       mList.add(bannerEntity);
   }
   BannerEntity bannerEntity=new BannerEntity();
   bannerEntity.setAdResId(R.mipmap.image);//设置本地图片
   mList.add(bannerEntity);
````
   BannerEntity类是实现IBannerEntity接口。在使用时可以自己定义一个类实现IBannerEntity即可作为轮播的数据存储类。
   加载图片的方式可以设置加载本地图片和网络图片。如果有设置本地图片有优先加载本地图片，没有设置本地图片才会去加载网络图片。<br/>

**2. 基本设置方法**
````
   banner_bl.setEntities(mList,this); //绑定数据
   banner_bl.setPointColor(Color.BLUE, Color.RED);  //设置圆点的颜色 前面是选中颜色，后面的未选择颜色
   banner_bl.setPointPotision(Gravity.BOTTOM | Gravity.CENTER_HORIZONTAL);//设置圆点的位置
   banner_bl.setPointMargin(10,0,10,90); //这个方法可以移动圆点的位置
   banner_bl.schedule(2000, 3000); //设置轮播图跳转的间隔时间
````

**3. 回调方法**
````
public class BannerLayoutActivity extends BaseActivity implements View.OnClickListener,OnBannerImgShowListener,OnBannerClickListener
````
实现OnBannerImgShowListener OnBannerClickListener方法
````
    @Override
    public void onBannerShow(String url, ImageView imgView) {
        Glide.with(this)
                .load(url)
                .centerCrop()
                .priority(Priority.HIGH)
                .diskCacheStrategy(DiskCacheStrategy.SOURCE)
                .placeholder(R.mipmap.image)
                .error(R.mipmap.image)
                .crossFade()
                .into(imgView);
    }

    @Override
    public void onBannerClick(int position, IBannerEntity bean) {

    }
````
onBannerShow回调方法，如果是加载网络图片则会回调这个方法去加载网络图片，本地图片不会回调。<br/>
onBannerClick回调方法，轮播图的点击事件通过这个回调方法实现.
