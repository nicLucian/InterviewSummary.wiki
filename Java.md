# Java


### 1.Java中==和equals和hashCode的区别
① == 是用来判断两个对象的内存地址是否一样，而后者是用来判断两者在逻辑上是否相等  
②因为String内部有一个字符串常量池，所以当对两个字面一样的字符串判断==时的结果会是true

### 2.int,char,long各占多少字节
Java的八个基本数据类型，以及所占的字节数  
boolean java虚拟机没有规定boolean占多少个字节，在实现时一般用int实现  
byte 占1个字节  
short 占2个字节  
char 占2个字节  
int 占4个字节  
long 占8个字节  
float 占4个字节  
double 占8个字节  

### 3.int和integer的区别
int是java的八个基本数据类型之一  
integer是int的装箱类型  

### 4.对java多态的理解
方法重载和方法的复写（overload和override）

### 5.String,StringBuilder,StringBuffer的区别  
String是不可变的类，不能继承，String对象无法修改，是线程安全的类  
StringBuilder和StringBuffer则是可以修改的，相当于可修改的String版本  
StringBuilder的方法是没有加同步的，所以是线程不安全的，不能在多线程环境使用  
StringBuffer的方法是同步的，是线程安全的  

### 6.什么是内部类？内部类的作用
内部类就是声明在类里面的类  
作用：可以很好的实现隐藏，拥有外围类的所有元素的访问权限  

### 7.抽象类和接口的区别
抽象类属于类，可以定义抽象方法，抽象方法没有方法体，继承抽象类的类如果没有实现父类的所有抽象方法呢，则该类也必须申明为抽象，抽象类可以申明有方法体的方法  
接口的所有方法都是抽象的，接口不能定义有方法体的方法（java7之后可以有默认实现）  
接口申明的方法默认都是public static的，接口不能申明final的方法；接口申明的字段默认都是public static 接口不能申明final的方法
接口可以多继承，抽象类不能

### 8.父类的静态方法能否被子类重写
不能，重写是多态的一种，是运行时绑定，而静态方法是编译时绑定

### 9.泛型中extends和super有什么区别
&lt;? extends T>限定参数类型的上界：参数类型必须是T或T的子类型  
&lt;? super T> 限定参数类型的下界：参数类型必须是T或T的超类型  
&lt;? extends T> 只能用于方法返回，告诉编译器此返参的类型的最小继承边界为T，T和T的父类都能接收，但是入参类型无法确定，只能接受null的传入  
&lt;? super T>只能用于限定方法入参，告诉编译器入参只能是T或其子类型，而返参只能用Object类接收  
&lt;?> 既不能用于入参也不能用于返参.  

### 10.final,finally,finalize的区别
final是一个修饰符，当修饰变量时，表示修饰的变量不能修改，不能被继承；当修饰类时，表示该类不能被继承，当修饰方法时，表示该方法不能被继承  
finally用于try-catch结构中，无论try代码块中有没有抛出异常，最终都会走到finally中  
finalize是object中的一个方法，可用于逃脱垃圾回收（对于可回收的对象，当垃圾回收时，虚拟机会将这些对象放到finalize队列中，当真正回收时，会调用这些对象的finalize方法，如果在finalize中继续引用gcroot对象，就可以逃脱垃圾回收）  

### 11.序列化的方式
serializable parcelable  
区别serializable是将对象写到外部存储中，如文件中  
    parcelable是Android中特有的序列化方式，将对象写到内存中  
所以parcelable的效率要高于serializable  

### 12.静态内部类的设计意图
非静态内部类会持有外部的引用，可以无限制的访问外部类的方法和属性，容易造成内存泄露  
而静态内部类则不会持有外部类的引用

### 13.谈谈对kotlin的理解
kotlin依然是基于jvm的语言，是kotlin编译器将代码编译成class文件，用于jvm执行，本质上类似于java的语法糖

### 14.哪些情况下的对象会被垃圾回收机制处理掉
在垃圾回收阶段，垃圾回收会将不能引用到gcroot的对象标记为可回收，然后将这些对象处理掉

### 15.静态代理和动态代理的区别，什么场景使用
代理模式：当两个类需要通信是，引入第三方代理类，将两个类的关系解耦  
静态代理：自己写代理类实现被代理类所实现的接口，并在方法中调用被代理类相应的方法，做一些额外的处理  
动态代理：写一个InvocationHandler，重写invoke方法，在invoke方法中做一些额外的处理，retrofit就是利用了动态代理

### 16.Java的异常体系
Throwable Error Excetion RuntimeException

### 17.谈谈对解析与分派的认识
解析是在类加载过程的解析阶段，将符号引用转化为直接引用，使方法在真正运行前就有一个确定的调用版本，在运行期间不会变化
只要能被invokeStatic（静态方法） invokeSpecial（私有，构造，父类方法）指令调用的方法都可以在解析阶段确定调用版本
分派分为静态分派和动态分派  
静态分派：在编译期间就确定方法的调用版本，需要根据调用者的静态类型和参数的静态类型确定，是多分派  
动态分派：在运行期间确定方法的调用版本，如invokeVirtual的调用的过程如下  
①找到操作数栈栈顶的第一个元素所指向的对象的实际类型，记为C  
②如果在类型C中找到与常量中描述符和简单名称都相符的方法，则进行访问权限的校验，如果通过则返回这个方法的直接引用，查找结束；如果不通过，则返回非法访问异常  
③如果在类型C中没有找到，则按照继承关系从下到上依次对C的各个父类进行第2步的搜索和验证过程  
④如果始终没有找到合适的方法，则抛出抽象方法错误的异常  
由于动态分派时方法的参数已经确定，只需要根据方法的调用者的动态类型就可以确定调用方法的版本，所以是单分派  

### 18.说说你对java反射的理解
Java反射机制就是对于任意一个类都可以在运行或获取他的方法和属性，对于任意一个对象都可以调用他的方法和访问他的属性

### 19.说说你对java注解的理解
注解是将任何信息或者元数据和程序元素进行关联

### 20.常用数据结构简介
数组：一组对象在内存中连续排列，通过索引获取  
链表：一组对象在内存中不连续，通过引用指向下一个或者上一个对象  
二叉树：

### 21.并发集合了解哪些？
①阻塞队列:可用于实现生产者消费者模型（Volley，线程池都使用了阻塞队列来实现）  
②ConcurrentHashMap：将锁的粒度细化，提高并发性  
③CopyOnWriteList：写入时使用拷贝的那一份，线程安全，但是写入效率较低，使用于多线程环境下读取较多的情况

### 22.List,Set,Map的区别
List是带有索引的有序数据集合，索引开始值为0，以后的递增1  
Set是没有顺序的数据集合  
Map是一个键值对的数据映射  

### 23.List和Map的实现方式
常见的List有ArrayList和LinkedList  
ArrayList底层使用数据来存储数据  
LinkedList底层使用链表来实现  

### 24.HashMap和HashTable有什么区别
①HashMap的方法是不同步的，而HashTable的方法都是同步的
②HashMap的Key和Value都允许为空，而HashTable的键值都不允许为空

### 25.HashMap和HashSet怎么判断集合元素重复
首先HashSet的内部实现是利用HashMap，所以判断的算法是一样的
对于HashMap，首先对去Key的hash值，取出对应的链表，如果链表为空则不存在重复的元素；如果链表不为空则遍历这个链表，看这个链表中的元素的Key是否和当前的Key相等(== equals)

### 26.ArrayList和LinkedList的区别
ArrayList内部使用数组实现，通过索引查询效率较高，但是插入删除效率较低
LinkedList内部使用链表实现，掺入删除料率较高，通过索引查询效率较低

### 27.手写链表的逆序代码
利用栈来实现，现将链表所有元素入栈，再将所有元素出栈即可

### 28.判断单链表是否成环
龟兔赛跑，一个节点以2的速度遍历链表，一个节点以1的速度遍历链表，如果两个节点相遇则成环，如果速度为2的节点遍历的时候的后继节点为null则不成环

### 29.开启线程的三种方式
①实现Runnable  
②继承Thread  
③使用线程池  

### 30.run()和start()方法的区别
仅仅调用run()方法并不会开启县城，调用start()方法，则会调用native的方法开启线程，并在start()方法中会调用run方法

### 31.如何控制某个方法允许并发访问线程的个数？
在方法前面加上sycnchronized关键字可以控制一个方法在同一时间内只允许一个线程访问

### 32.Java中wait和Sleep方法的不同
①wait是Object的一个方法，sleep是Thread类中的方法  
②wait方法必须在同步代码快中执行，就是说调用wait之前必须先获取锁，调用wait之后就会释放锁，调用Sleep方法则没有这个限制

### 33.线程如何关闭
①线程本身是无法关闭的，能让线程执行完成或者在执行过程中抛出异常，  
②可以利用线程的interrupt的方式，因为wait，join方法会监听线程的interrupt状态，如果线程在wait状态下被interrupt了，就会抛出ThreadInterruptException的异常，我们可以catch住这个异常让线程的run方法提前返回

### 34.Synchronized的用法
synchronized可用在普通方法、静态方法和方法中的代码块中，  
如果用在普通方法上则锁的是当前的对象，用在静态方法上则锁的是当前的类对象，用在代码块中则需要传入一个非空对象作为锁

### 35.synchronized的原理
从锁代码块说起
被synchronized锁住的代码块，在编译的时候会在代码块的前面加上monitorenter的指令，在代码块后面加上monitorexit指令
当有线程进入代码块时，就会获取这个锁，这个锁的计数器变成1，当前线程重复获取锁的时候，锁的线程就加1
当另外的线程进入代码块的时候，就会检测这个计数器，如果计数器不为0就等待，从而达到同一时间只会有一个线程进入同步代码块

### 36.volitale的原理
volitale保证数据一致性的原理：  
这需要从java的内存模型说起，cpu的读写速度要远远高于内存的读写速度，所以每个cpu都已自己的高速缓存，线程读取内存中的对象时需要先将内存中的数据写入到缓存中，然后提供给cpu使用  
而这个过程并不是原子性的，所以当多线程访问时，有可能导致数据不一致的问题，而使用当使用volitale时，会使每次读这个变量时都会读到最近一次写入内存的值，从而保证数据的一致性

### 37.synchronized和volitale的区别
synchronized可以保证原子性，volitale不能

### 38.synchronized和Lock的区别
synchronized锁的粒度比Lock的粒度要大，更耗性能

### 39.Activity之间的通信方式
①Activity可以通过Intent传递数据，但是这个方式是通过binder传输的，而binder传输数据时，数据量不能超过1M，否则会抛异常  
②可以通过EventBus来传输，可以避免上述异常

### 40.横竖屏切换的时候，Activity的生命周期
一般情况下横竖屏切换的时候，Activity会重新创建，Activity的生命周期都会走一遍  
可以在manifest文件配置来改变这一种情况，具体是讲Activity的configChanges配置为orientation|resize|keyboardHidden

### 41.两个Activity之间跳转时必然会执行的是哪几个方法？
当AActivity start 一个BActivity时，Activity会走onPause方法，接着走BActivity的onCreate, onStart, onResume方法，接着走AActivity的onStop方法

### 42.Activity的四种启动模式对比
standard模式：默认的启动模式，无论栈中是否有Activity对象，都会新建一个Activity  
singleTop：栈顶复用模式，当栈顶有当前的Activity时，会复用栈顶的Activity，并回调Activity的onNewIntent方法  
singleTask：栈内复用模式，当栈顶有这个Activity的实例时跟singleTop一致，当这个Activity不在栈顶，在栈中时，会将这个Activity上面的Activity移除，并调用这个Activity的onNewIntent方法  
singleInstance: 每次都会新建一个栈，然后将这个Activity放到这个栈里面，并将这个栈设置为前台栈  
