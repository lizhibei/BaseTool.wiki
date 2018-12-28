### 获取对象
````
FileUtil fileUtil=FileUtil.getInstance();
````
### 用法
````
/**
 * 获得某路径下的所有文件
 * @param path 文件夹路径
 * @param filter 文件管理器 可为null
 * @return
 */
 public List<File> getFieListByDirPath(String path, FileFilter filter)
````
    /**
     * 获取当前文件夹的上层目录
     * @param path
     * @return
     */
    public String cutLastSegmentOfPath(String path)
````