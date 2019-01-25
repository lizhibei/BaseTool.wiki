````
 <com.dengjinwen.basetool.library.view.CountDownButton
        android:id="@+id/cd_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="获取验证码"
        android:textSize="@dimen/middle_small"
        cus:cdFinishText="获取验证码"   //倒计时结束后显示内网
        cus:countDown="60000"  //倒计时时间长度
        android:layout_marginTop="30dp"
        android:layout_gravity="center_horizontal"
        cus:countDownFormat="%ds"   //倒计时中 按钮显示格式
        cus:countDownInterval="1000" />  //倒计时的时间间隔
````
 cd_button.setOnClickListener(this);  设置按钮的点击事件  <br/>
 cd_button.removeCountDown();移除倒计时