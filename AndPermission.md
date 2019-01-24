````
 private void checkPermission(){
        AndPermission.with(this)
                .permission(android.Manifest.permission.READ_EXTERNAL_STORAGE,
                        Manifest.permission.WRITE_EXTERNAL_STORAGE)
                .onDenied(new Action() {  //获取权限失败
                    @Override
                    public void onAction(List<String> permissions) {
                        AndPermission.defaultSettingDialog(SelectImageActivity.this,SET_PERMISSION_BACK)
                                .setNegativeButton(new PermissionHintDialog.ButtonClickListener() {
                                    @Override
                                    public void onClick() {
                                        finish();
                                    }
                                }).show();
                    }
                })
                .onGranted(new Action() {  //获取权限成功
                    @Override
                    public void onAction(List<String> permissions) {
                        getImage();
                    }
                })
                .rationale(new Rationale() {  //有被拒绝的权限
                    @Override
                    public void showRationale(Context context, List<String> permissions, RequestExecutor executor) {
                        AndPermission.rationaleDialog(mContext,executor)
                                .setNegativeButton( new PermissionHintDialog.ButtonClickListener() {
                                    @Override
                                    public void onClick() {
                                        finish();
                                    }
                                }).show();
                    }
                })
                .start();
````
[此功能来自](https://github.com/yanzhenjie/AndPermission/tree/master)