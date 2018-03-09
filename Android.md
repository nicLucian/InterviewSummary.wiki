# Android
### 1.四大组件是什么
Activity,Service,ContentProvider,BroadcastReceiver

### 2.Activity之间的通信方式
①Activity可以通过Intent传递数据，但是这个方式是通过binder传输的，而binder传输数据时，数据量不能超过1M，否则会抛异常  
②可以通过EventBus来传输，可以避免上述异常

### 3.横竖屏切换的时候，Activity的生命周期
一般情况下横竖屏切换的时候，Activity会重新创建，Activity的生命周期都会走一遍  
可以在manifest文件配置来改变这一种情况，具体是讲Activity的configChanges配置为orientation|resize|keyboardHidden

### 4.两个Activity之间跳转时必然会执行的是哪几个方法？
当AActivity start 一个BActivity时，Activity会走onPause方法，接着走BActivity的onCreate, onStart, onResume方法，接着走AActivity的onStop方法

### 5.Activity的四种启动模式对比
standard模式：默认的启动模式，无论栈中是否有Activity对象，都会新建一个Activity  
singleTop：栈顶复用模式，当栈顶有当前的Activity时，会复用栈顶的Activity，并回调Activity的onNewIntent方法  
singleTask：栈内复用模式，当栈顶有这个Activity的实例时跟singleTop一致，当这个Activity不在栈顶，在栈中时，会将这个Activity上面的Activity移除，并调用这个Activity的onNewIntent方法  
singleInstance: 每次都会新建一个栈，然后将这个Activity放到这个栈里面，并将这个栈设置为前台栈  