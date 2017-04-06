# Android屏幕适配
## 屏幕尺寸

屏幕尺寸指屏幕的对角线的长度，单位是英寸，1英寸=2.54厘米

比如常见的屏幕尺寸有2.4、2.8、3.5、3.7、4.2、5.0、5.5、6.0等
## 屏幕分辨率

屏幕分辨率是指在横纵向上的像素点数，单位是px，1px=1个像素点。一般以纵向像素*横向像素，持有手机为1080*1920
## 屏幕像素密度

屏幕像素密度是指每英寸上的像素点数，单位是dpi，即“dot per inch”的缩写。屏幕像素密度与屏幕尺寸和屏幕分辨率有关，在单一变化条件下，屏幕尺寸越小、分辨率越高，像素密度越大，反之越小。     手机DPI计算方式：dpi   = 对角线/4       http://upload-images.jianshu.io/upload_images/1099585-565fc6913aa6202a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240
## dp、dip、dpi、sp、px

px：前面的分辨率就是用的像素为单位，大多数情况下，比如UI设计、Android原生API都会以px作为统一的计量单位，像是获取屏幕宽高等。

dip和dp是一个意思，都是Density Independent Pixels的缩写，即密度无关像素，上面我们说过，dpi是屏幕像素密度，假如一英寸里面有160个像素，这个屏幕的像素密度就是160dpi。在Android中，规定以160dpi为基准，1dip=1px，如果密度是320dpi，则1dip=2px，以此类推。px = dp * (dpi / 160)

假如同样都是画一条320px的线，在480*800分辨率手机上显示为2/3屏幕宽度，在320*480的手机上则占满了全屏，如果使用dp为单位，在这两种分辨率下，160dp都显示为屏幕一半的长度。这也是为什么在Android开发中，写布局的时候要尽量使用dp而不是px的原因。

而sp，即scale-independent pixels，与dp类似，但是可以根据文字大小首选项进行放缩，是设置字体大小的御用单位。

# java引用类型 	 	 
## 强引用（StrongReference）
强引用不会被垃圾回收器回收
## 软引用（SoftReference）
软引用可以和一个引用队列（ReferenceQueue）联合使用，如：

`       ReferenceQueue queue = new ReferenceQueue();
        SoftReference ref=new SoftReference(aMyObject, queue); `

如果软引用所引用的对象被垃圾回收器回收，Java虚拟机就会把这个软引用加入到与之关联的引用队列中。由于软引用也是一个对象，也具有java对象的一些特性，因此可以在ReferenceQueue中将软引用对象给清除，ReferenceQueue为队列，可以调用poll方法返回队列前面的那个Reference对象。非常适合于创建缓存
## 弱引用（WeakReference）
弱引用的作用在于解决强引用所带来的对象之间在存活时间上的耦合关系。弱引用最常见的用处是在集合类中，尤其在哈希表中;弱引用可以和一个引用队列（ReferenceQueue)
## 虚引用（PhantomReference）
在创建虚引用PhantomReference的时候必须要指定一个引用队列。当一个对象的finalize方法已经被调用了之后，这个对象的幽灵引用会被加入到队列中。通过检查该队列里面的内容就知道一个对象是不是已经准备要被回收了。主要用来实现比较精细的内存使用控制,程序可以在确定一个对象要被回收之后，再申请内存创建新的对象。通过这种方式可以使得程序所消耗的内存维持在一个相对较低的数量。 

    public class PhantomBuffer {
	     private byte[] data = new byte[0];
	     private ReferenceQueue<byte[]> queue = new ReferenceQueue<byte[]>();
	     private PhantomReference<byte[]> ref = new PhantomReference<byte[]>(data, queue);

	     public byte[] get(int size) {
		if (size <= 0) {
			throw new IllegalArgumentException("Wrong buffer size");
		}
		if (data.length < size) {
			data = null;
			System.gc(); // 强制运行垃圾回收器
			try {
				queue.remove(); // 该方法会阻塞直到队列非空
				ref.clear(); // 幽灵引用不会自动清空，要手动运行
				ref = null;
				data = new byte[size];
				ref = new PhantomReference<byte[]>(data, queue);
			} catch (InterruptedException e) {
				e.printStackTrace();
			}
		}
		return data;
	}
}



## WeakHashMap&& ReferenceQueue
[详解网址](http://hongjiang.info/java-referencequeue/)
