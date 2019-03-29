### 用法
````
 //保留8位小数
 number_et.setFilters(new InputFilter[]{new DecimalNumberInputFilter(8)});
````
### 过滤器列表
全大写过滤器 <br/>
CapitalInputFilter  filter=new CapitalInputFilter();<br/>
小数点位数过滤器 <br/>
DecimalNumberInputFilter filter=new DecimalNumberInputFilter(8);<br/>
限制输入长度过滤器<br/>
 LengthFilter filter=new LengthFilter(5);<br/>
限制最大最小值过滤器
````
    /**
     *
     * @param context
     * @param min  最小值
     * @param max  最大值
     */
NumberLimitInputFilter filter=new NumberLimitInputFilter(context,0,100);
````