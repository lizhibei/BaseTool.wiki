``````
adapter=new UniversalAdapter<SwipeCardBean>(mContext,R.layout.item_swipe_card,mDatas) {
            @Override
            public void convert(ViewHolder ViewHolder, SwipeCardBean swipeCardBean) {
                ViewHolder.setText(R.id.tvName, swipeCardBean.getName());
                ViewHolder.setText(R.id.tvPrecent, swipeCardBean.getPosition() +
                        "/" + mDatas.size());
                Glide.with(mContext)
                        .load(swipeCardBean.getUrl())
                        .into((ImageView) ViewHolder.getView(R.id.iv));
            }
        };

        rv.setAdapter(adapter);
``````