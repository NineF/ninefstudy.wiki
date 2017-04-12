# RecyclerView 重用机制
由于recyclerview中的holder会被回收，并且二次利用。这样会导致在加载图片等延时操作的时候，出现图片混乱的情况。

解决办法1
在holder复用的时候（onViewRecycled），将加载图片的线程取消

解决办法2

对加载的控件设置Tag,每次加载的时候比较Tag是否正确