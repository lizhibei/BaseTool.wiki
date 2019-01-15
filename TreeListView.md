### 布局
````
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <include layout="@layout/head" />

    <ListView
        android:id="@+id/list_lv"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:divider="@color/line_color"
        android:dividerHeight="1px"
        android:listSelector="@android:color/transparent"
        android:scrollbars="none">

    </ListView>
</LinearLayout>
````
### 初始化数据
````
 private void initDatas() {
        data = new ArrayList<OrgBean>();
        OrgBean bean2 = new OrgBean(1, 0, "根目录1");
        data.add(bean2);
        bean2 = new OrgBean(2, 0, "根目录2");
        data.add(bean2);
        bean2 = new OrgBean(3, 0, "根目录3");
        data.add(bean2);
        bean2 = new OrgBean(4, 1, "根目录1-1");
        data.add(bean2);
        bean2 = new OrgBean(5, 1, "根目录1-2");
        data.add(bean2);
        bean2 = new OrgBean(6, 5, "根目录1-2-1");
        data.add(bean2);
        bean2 = new OrgBean(7, 3, "根目录3-1");
        data.add(bean2);
        bean2 = new OrgBean(8, 3, "根目录3-2");
        data.add(bean2);
    }
````
````
public class OrgBean
{
	@TreeNodeId
	private int _id;
	@TreeNodePid
	private int parentId;
	@TreeNodeLabel
	private String name;
	
	
	public OrgBean(int _id, int parentId, String name)
	{
		this._id = _id;
		this.parentId = parentId;
		this.name = name;
	}

	public int get_id()
	{
		return _id;
	}

	public void set_id(int _id)
	{
		this._id = _id;
	}

	public int getParentId()
	{
		return parentId;
	}

	public void setParentId(int parentId)
	{
		this.parentId = parentId;
	}

	public String getName()
	{
		return name;
	}

	public void setName(String name)
	{
		this.name = name;
	}

````
OrgBean中必须加入TreeNodeId、TreeNodePid、TreeNodeLabel注解。
### 设置数据
````
 list_lv=findViewById(R.id.list_lv);
        try {
            mAdapter=new SimpleTreeListViewAdapter<OrgBean>(list_lv,mContext,data,0);
            list_lv.setAdapter(mAdapter);
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        }
````
### 适配器代码
````
public class SimpleTreeListViewAdapter<T> extends TreeListViewAdapter<T> {

    public SimpleTreeListViewAdapter(ListView tree, Context context, List<T> datas, int defaultExpandLevel)
            throws IllegalArgumentException, IllegalAccessException {
        super(tree, context, datas, defaultExpandLevel);
    }

    @Override
    public View getConvertView(Node node, int position, View convertView, ViewGroup parent) {

        ViewHolder holder = null;
        if (convertView == null)
        {
            convertView = mInflater.inflate(R.layout.list_item, parent, false);
            holder = new ViewHolder();
            holder.mIcon = (ImageView) convertView
                    .findViewById(R.id.id_item_icon);
            holder.mText = (TextView) convertView
                    .findViewById(R.id.id_item_text);
            convertView.setTag(holder);
        } else
        {
            holder = (ViewHolder) convertView.getTag();
        }
        if (node.getIcon() == -1)
        {
            holder.mIcon.setVisibility(View.INVISIBLE);
        } else
        {
            holder.mIcon.setVisibility(View.VISIBLE);
            holder.mIcon.setImageResource(node.getIcon());
        }

        holder.mText.setText(node.getName());
        return convertView;
    }

    private class ViewHolder
    {
        ImageView mIcon;
        TextView mText;
    }
}
````
继承TreeListViewAdapter<T>

