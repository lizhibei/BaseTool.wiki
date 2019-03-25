设置
````
       // 监听拖拽和侧滑删除，更新UI和数据源。
        list_smrv.setOnItemMoveListener(onItemMoveListener);
        //Item的拖拽/侧滑删除时，手指状态发生变化监听。
        list_smrv.setOnItemStateChangedListener(mOnItemStateChangedListener);

        //设置长按拖拽  默认关闭
        list_smrv.setLongPressDragEnabled(true);
        //滑动删除，默认关闭。
        list_smrv.setItemViewSwipeEnabled(false);
````
listview拖拽和侧滑删除监听
````
    /**
     * 监听拖拽和侧滑删除，更新UI和数据源。
     */
    private OnItemMoveListener onItemMoveListener=new OnItemMoveListener() {
        //拖拽移动
        @Override
        public boolean onItemMove(RecyclerView.ViewHolder srcHolder, RecyclerView.ViewHolder targetHolder) {
            // 不同的ViewType不能拖拽换位置。
            if(srcHolder.getItemViewType()!=targetHolder.getItemViewType()){
                return false;
            }
            // 真实的Position：通过ViewHolder拿到的position都需要减掉HeadView的数量。
            int fromPosition=srcHolder.getAdapterPosition()-list_smrv.getHeaderItemCount();
            int toPosition=targetHolder.getAdapterPosition()-list_smrv.getHeaderItemCount();
            Collections.swap(data,fromPosition,toPosition);
            adapter.notifyItemMoved(fromPosition,toPosition);
            // 返回true表示处理了并可以换位置，返回false表示你没有处理并不能换位置。
            return true;
        }

        //侧滑删除
        @Override
        public void onItemDismiss(RecyclerView.ViewHolder srcHolder) {
            int adapterPosition=srcHolder.getAdapterPosition();
            int position=adapterPosition-list_smrv.getHeaderItemCount();

            if(list_smrv.getHeaderItemCount()>0&&adapterPosition==0){
//                list_smrv.removeHeaderView(mHeaderView);
                Toast.makeText(mContext, "HeaderView被删除。", Toast.LENGTH_SHORT).show();
            }else {
                data.remove(position);
                adapter.notifyDataSetChanged();
                Toast.makeText(mContext, "现在的第" + position + "条被删除。", Toast.LENGTH_SHORT).show();
            }
        }
    };
````
gridview拖拽和侧滑删除监听
````
   @Override
    protected OnItemMoveListener getItemMoveListener() {
        // 监听拖拽和侧滑删除，更新UI和数据源。
        return new OnItemMoveListener() {
            @Override
            public boolean onItemMove(RecyclerView.ViewHolder srcHolder, RecyclerView.ViewHolder targetHolder) {
                // 不同的ViewType不能拖拽换位置。
                if (srcHolder.getItemViewType() != targetHolder.getItemViewType()) return false;

                // 真实的Position：通过ViewHolder拿到的position都需要减掉HeadView的数量。
                int fromPosition = srcHolder.getAdapterPosition() - mRecyclerView.getHeaderItemCount();
                int toPosition = targetHolder.getAdapterPosition() - mRecyclerView.getHeaderItemCount();

                if (fromPosition < toPosition) {
                    for (int i = fromPosition; i < toPosition; i++)
                        Collections.swap(mDataList, i, i + 1);
                } else {
                    for (int i = fromPosition; i > toPosition; i--)
                        Collections.swap(mDataList, i, i - 1);
                }

                mAdapter.notifyItemMoved(fromPosition, toPosition);
                return true;// 返回true表示处理了，返回false表示你没有处理。
            }

            @Override
            public void onItemDismiss(RecyclerView.ViewHolder srcHolder) {
                int adapterPosition = srcHolder.getAdapterPosition();
                int position = adapterPosition - mRecyclerView.getHeaderItemCount();

                if (mRecyclerView.getHeaderItemCount() > 0 && adapterPosition == 0) { // HeaderView。
                    mRecyclerView.removeHeaderView(mHeaderView);
                    Toast.makeText(DragGridActivity.this, "HeaderView被删除。", Toast.LENGTH_SHORT).show();
                } else { // 普通Item。
                    mDataList.remove(position);
                    mAdapter.notifyItemRemoved(position);
                    Toast.makeText(DragGridActivity.this, "现在的第" + position + "条被删除。", Toast.LENGTH_SHORT).show();
                }
            }
        };
    }
````
如果需要设置某个按钮触摸就开始拖拽
````
  //设置触摸监听
  itemView.findViewById(R.id.iv_touch).setOnTouchListener(this);
 @Override
        public boolean onTouch(View v, MotionEvent event) {
            int action = event.getAction();
            switch (action) {
                case MotionEvent.ACTION_DOWN: {
                    //触摸监听中调用开始拖拽
                    mMenuRecyclerView.startDrag(this);
                    break;
                }
            }
            return false;
        }
````
手指状态发生变化监听
````
    /**
     * Item的拖拽/侧滑删除时，手指状态发生变化监听。
     */
    private OnItemStateChangedListener mOnItemStateChangedListener=new OnItemStateChangedListener() {
        @Override
        public void onSelectedChanged(RecyclerView.ViewHolder viewHolder, int actionState) {
            if(actionState==OnItemStateChangedListener.ACTION_STATE_DRAG){
                // 拖拽的时候背景就透明了，这里我们可以添加一个特殊背景。
                viewHolder.itemView.setBackgroundColor(ContextCompat.getColor(mContext,R.color.white_pressed));
            }else if(actionState==OnItemStateChangedListener.ACTION_STATE_SWIPE){
                //侧滑删除
            }else if(actionState==OnItemStateChangedListener.ACTION_STATE_IDLE){
                //在手松开的时候还原背景。
                ViewCompat.setBackground(viewHolder.itemView,ContextCompat.getDrawable(mContext,R.drawable.select_white));
            }
        }
    };
````