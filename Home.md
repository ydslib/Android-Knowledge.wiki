# 消息

## 1. 消息机制

答：消息机制一般可以分为四个阶段，分别是准备阶段，消息发送阶段，取出消息阶段和阻塞阶段。准备阶段是通过Looper.prepare或者Looper.prepareMainLooper方法创建一个Looper对象和MessageQueue对象。Looper对象被存放在当前线程的ThreadLocal中。消息发送阶段是Handler在其它线程调用handler.sendMessage将消息发送到MessageQueue，最终调用MessageQueue的enqueueMessage方法将消息存储在消息队列中，并唤醒loop阻塞。取出消息阶段，是通过Looper.loop方法无限循环从MessageQueue的next方法中取出消息，然后通过msg.target.dispatchMessage方法将消息发送到指定到Handler中去执行。阻塞阶段是当消息队列中的消息执行完后，loop循环会阻塞，它将阻塞在MessageQueue的next方法中。

## 2. sendMessage和post(Runnable)的区别？

答：sendMessage需要传递一个Message，如果没有设置回调，最终被分发到handleMessage里面进行处理。而post(Runnable)会在使用消息池中的消息，并将Runnable设置给msg的callback，最终会调用handler的handleCallback，然后调用msg.callback.run方法，即最终处理消息是在Runnable里的run方法中执行。

## 3. 子线程中维护的looper，消息队列无消息时候的处理节省性能的处理方案

答：调用Looper的quitSafely方法推出消息循环。

## 4. Handler中的loop方法为什么不会导致线程卡死？

答：loop中会通过一个死循环来不停地从消息队列中取出消息，然后分发给对应的handler进行处理。这里只是一个取出消息并分发的一个过程，并不会很耗时，且没有消息的时候，它会阻塞在MessageQueue的next方法里，也就是native层，有消息时又会唤醒。所以它这个循环并不会造成线程卡死。



# 渲染

## 1. 渲染机制

答：Ui布局对象会被CPU绘制成多边形和纹理，然后会交给OpenGL ES 进行处理，之后会交给GPU进行栅格化，最后交给显示设备显示到屏幕上。Android中引入了垂直同步Vsync，三级缓存和Choreographer。垂直同步保证了每个垂直同步时钟到来时，显示设备开始将画面渲染到屏幕上，CPU/GPU开始准备下一帧画面，而且保证了如果CPU/GPU没有绘制完成时，不会加载未绘制完成的画面。它解决了画面撕裂的问题。三级缓存减少了丢帧的概率。两个Vsync之间的时间间隔时16.6ms，在这个时间内，显示设备要显示完一帧画面，CPU和GPU也要完成下一帧画面的绘制。如果下一个Vsync到来时，CPU和GPU未完成下一帧画面的绘制，则显示设备会继续加载上一帧的画面，这就导致了卡顿。一般是CUP完成计算后交给GPU进行处理，此时CPU是空闲的，而下一个Vsync到来时，可能GPU还没有完成，那么在下一帧的时间，CPU就会无事可做，所以android中引入了三级缓存的机制，可以让CPU在下一个Vsync到来时，GPU又没有完成工作，而CPU空闲时，就可以让CPU在第三块缓存中继续下一帧画面的准备工作。

## 2. 屏幕刷新

### 16.6ms刷新一次屏幕是什么意思？是指没隔16.6ms调用一次onDraw么？

答：16.6ms刷新一次屏幕指的是底层以这个固定的频率来切换下一帧画面。

### 如果界面一直保持不变的话，那么还会没隔16.6ms刷新一次屏幕么？

答：会。当我们app界面不需要刷新时，即用户无操作，界面无动画，app就接收不到屏幕刷新信号，也就不会让CPU再去绘制视图树计算画面数据工作，但底层还是会以16.6ms每帧画面的固定频率来切换每一帧画面，只是画面都是相同的而已。

### 界面的显示其实就是一个Activity的View树里所有的View都进行测量、布局、绘制操作之后的结果呈现，那么如果这部分工作都完成后，屏幕会马上就刷新么？

答：屏幕不会马上刷新，因为屏幕画面都切换是底层以固定频率来切换的，所以需要等待下一个Vsync信号来后才会进行刷新。

### 主线程耗时的操作会导致丢帧，那么耗时操作为什么会导致丢帧？它是如果导致丢帧的？

### DecorView与ViewRootImpl什么时候关联在一起的？

答：Activity的启动是在ActivityThread里完成的，handleLaunchActivity会依次间接的执行到Activity到onCreate，onStart，onResume，在执行完这些后，ActivityThread会调用WindowManager到addView，而这个addView最终会调用WindowManagerGlobal到addView方法，在这个方法里，会创建一个ViewRootImpl对象，然后会将DecorView和ViewRootImpl绑定起来，将DecorView到parent设置为ViewRootImpl对象。

### 为什么在Activity到onCreate，onStart，onResume里获取不到View到宽高？

答：因为此时DecorView还没有和ViewRootImpl关联起来，也就是说界面还没有绘制完成，所以获取不到View到宽高。

### View的刷新过程是怎么样的？
答：View的刷新最终都会走到ViewRootImpl的scheduleTraversals里安排一次View树的遍历绘制任务。scheduleTraversals首先会过滤掉同一帧内的相同调用，同一帧内只需要安排一次遍历View树的任务就可以了。这个任务会在下一个屏幕刷新信号到来时调用performTraversal来遍历View树，遍历过程中会将需要刷新的View重新绘制。接着scheduleTraversals会向主线程发送一个消息屏障，该屏障会拦截该时刻之后的所有的同步消息的执行，但不会拦截异步消息。目的是为了能让主线程尽可能第一时间去执行遍历View树但操作。发送完同步屏障后，scheduleTraversals才会安排一个遍历View树的任务。具体做法是将performTraversal封装到Runnable里，然后调用Choreographer的postCallback将Runnable以当前时间戳放进一个待执行的任务队列里。然后判断当前是否是在主线程中，如果在则直接调用一个native方法，如果不在，则会发送一个最高优先级的消息到消息队列里，让主线程第一时间去执行这个native方法。该native方法主要是用来向底层注册监听下一个屏幕刷新信号的，当下一个屏幕刷新信号发出时，会回调Choreographer的onVsync方法来通知上层app，onVsync回调时，会向主线程的消息队列发送一个执行doFrame方法的消息，这个消息是异步消息，所以不会被同步屏障拦截。doFrame方法会取出之前放入待执行队列里的任务来执行，取出的是ViewRootImpl的doTraversal方法。doTraversal会先移除主线程的同步屏障，然后调用performTraversal开始根据当前状态来判断是否需要执行performMeasure、performLayout、performDraw方法，这几个方法都会去遍历View树来刷新需要更新的View。


# 优化

## 1. 卡顿原理

答：卡顿造成对根本原因是在垂直同步中断到来时，CPU和GPU未完成下一帧画面对绘制，导致显示设备继续加载上一帧画面。而造成卡顿的现象有很多，如内存抖动，内存抖动会导致频繁的GC，而GC会暂停所有线程，等待回收结束后再恢复所有线程。这会消耗一部分16.6ms的时间，导致CPU和GPU可能无法及时完成下一帧的绘制。内存抖动的原因有，在onDraw里创建对象，在循环里创建对象等。

## 2. GC

### 1. GC原理

答：堆内存一般会分为新生代和老年代。新生代又分为Eden空间和from Servivor（s0）空间和to Servivor（s1）空间。我们new出来的对象一般会存放在Eden空间中，当Eden空间满了后，会触发一次minor GC,它会对Eden空间对对象进行一次回收，还存活的对象会移到s0空间，并且设置这些对象的年龄为1。当s0空间也满了时，会再次触发minor GC。会将s0空间进行一次清理。还存活的对象会被移到s1区，然后给这些对象的年龄加1。当这些对象的年龄达到一定的值后，会被移到老年代。当老年代空间满了后，会进行一次Major GC,当空间无法满足需求时，就会报内存溢出错误。

### 2. 对象存活判断

答：（1）引用计数：每个对象有一个引用计数属性，新增一个引用，则计数加1，引用释放，则计数减1，当引用计数为0时，可以回收对象。无法解决循环引用的问题。（2）可达性分析：从GC root开始往下搜索，搜索所走过的路径为引用链。当一个对象到GC root之间没有可达路径时，则证明此对象不可用。

### 3. GC root包括哪些？

答：（1）虚拟机栈中引用的对象；（2）类静态属性引用的对象；（3）常量引用的对象；（4）本地方法栈中JNI引用的对象

### 4. 垃圾回收算法有哪些？

答：垃圾回收算法一共有四种：（1）标记-清除算法：标记需要被清理的对象，标记完后一次性清除。（2）复制算法：它将可用内存划分为大小相等的两块，每次只使用其中的一块，垃圾回收后，将还存活复制到另外一块。然后将这一块内存空间一次性清理。（3）标记整理算法：标记需要清理的对象，然后将可存活对象向内存的一端移动，然后清理掉边界外的对象。（4）分代收集算法，将内存分成年轻代和老年代，然后根据年代特点使用不同的收集算法。

## 3. OOM

答：内存溢出但根本原因是申请内存时无法获取到足够的内存空间从而报OutOfMemoryError的错误。从虚拟机的角度可以有以下这么几种情况。第一个是堆内存溢出，堆上主要存放的是对象的实例，当堆扩展时无法申请到足够的内存空间，就会报OOM的错误。所以内存泄漏会导致内存溢出。第二个是方法区内存溢出，在java1.7及之前，方法区位于永久代，其在物理上与堆是一整块连续的空间，在逻辑上是分开的。当方法区无法满足内存需求时就会报OOM的错误。java1.8及以后，方法区位于元空间中，元空间位于直接内存，所以只要内存足够，一般不会再报OOM的错误了。第三个是虚拟机栈和本地方法栈内存溢出。当申请的栈深度无法满足内存需求时就会抛出这个错误。一般情况下是在递归调用的时候可能出现。在实际开发过程中，加载大图，Bitmap导致内存溢出，资源未关闭，如流对象，数据库对象，广播接收者未解注册，内存泄漏导致内存溢出，onDraw或循环里创建对象等。

## 4. 内存泄漏

答：内存泄漏根本原因是长生命周期的对象持有短生命周期的对象，导致短生命周期的对象无法及时释放。内存泄漏的场景有：单利造成的内存泄漏，Handler/Runable造成的内存泄漏，非静态的内部类实例化成了一个静态的对象，资源未关闭如数据库对象未关闭，广播接收者未解注册等。

## 5. ANR

### ANR有哪些？
答：ANR主要分为四类，一是在5秒内未响应屏幕点击事件和键盘输入事件，二是前台广播10秒，后台广播60秒内onRecieve方法未执行完。三是前台服务20秒，后台服务200秒未执行完。四是contentProvider的publish在10秒内未执行完。

### ANR如何快速定位，可以用什么工具来定位？
答：ANR产生后，会在data/anr目录下生成一个trace.txt的文件，可以通过logcat日志和trace日志结合来定位ANR的位置。可以通过Android自带的profiler工具来查看main线程中的耗时方法。

# View的绘制

## 1. View的绘制从哪里开始的，以及过程？

答：View的绘制流程是从ViewRootImpl里的performTraversals方法开始的，它经过了measure、layout、draw三个过程最终完成绘制。其中measure是用来测量View的宽高，layout用来确定view在父布局中的位置，draw方法将View树绘制到屏幕上。其中performTraversals大致流程是，performTraversals会依次调用performMeasure，performLayout，performDraw方法。这三个方法分别完成顶级的View的measure，layout,draw三大流程。其中performMeasure会调用measure方法，measure方法会调用onMeasure方法，在onMeasure中会对所有对子视图进行measure过程，这时候measure就从父View传递到了子View，这就完成了一次绘制过程，然后子View又重复父View的过程，最终完成View树的测量。同理，performLayout和performDraw的流程也与performMeasure的流程大致相似。

View的测量是先测量子View的大小，然后再根据子View的大小来测量父View的布局大小。测量时，父View会根据自己的MeasureSpec和子View的LayoutParams来确定子View的MeasureSpec，然后子View会根据自身View的MeasureSpec来确定自身大小。View测量完成后，就可以通过getMeasuredWidth和getMeasuredHeight来获取View测量后的宽高了。一般情况下这就是View的实际宽高了，但在极端情况下，可能需要多次调用measure才能完成View的绘制，这时候得到的宽高可能不准确，所以比较好的习惯是在onMeasure方法中获取宽高。

View的layout过程是用来确定子布局在父布局中的位置的。ViewGroup确定后，它会在onLayout方法中遍历所有子View，并调用其layout方法来确定子元素的位置。主要是通过调用setFrames方法来确定子View的四个顶点的位置，位置一旦确定，那么它在ViewGroup中的位置也就确定了。View的draw方法就是将View绘制到屏幕上，绘制步骤主要分为以下几步：1.绘制背景；2.如有必要，保存画布图层，用于绘制View滑动时的渐变效果；3.绘制自身；4.绘制子视图 5.绘制View滑动时的渐变效果并储存图层；6.绘制View的装饰。

## 2. 自定义控件有哪几种方式？

答：自定义控件一般可以有以下几种方式：1是通过继承View，自己重写onDraw，onLayout，onMeasure方法。2. 组合原生控件，通过组合原生已有的控件使其成为一个整体达到完成一个功能的目的。3. 继承原生控件，通过继承原生的控件，然后实现独特的效果。



# 事件

## 1. 事件分发

### 有三个控件，ViewGroupA包含ViewGroupB，ViewGroupB包含ViewC，当点击事件产生时，事件传递是怎么样的？
答：当Down事件产生后，首先会调用A的dispatchTouchEvent，然后调用A的onInterceptTouchEvent，该方法会返回false。接着调用B的dispatchTouchEvent，然后调用B的onInterceptTouchEvent，该方法会返回false，接着调用C的dispatchTouchEvent，然后调用C的onTouchEvent，该方法返回false。接着会返回到C的dispatchTouchEvent，该方法返回false，接着调用B的onTouchEvent，该方法返回false，接着返回B的dispatchTouchEvent，该方法返回false，接着调用A的onTouchEvent，该方法返回false，接着会返回到A的dispatchTouchEvent，该方法会返回false.最终这个事件会继续网上传递，知道被消费或者丢弃。因为Down事件没有被消费，所以接下来的up事件也不会往下传递。


# Binder

## 1. Binder跨进程通信原理

答：Binder跨进程通信原理可以分为三步。分别是注册服务，获取服务和使用服务。注册服务是服务端向Binder驱动发起注册服务请求，然后binder驱动响应后通知ServiceManager进程，并将服务端的服务地址以及binder实体注册到ServiceManager的注册表中。获取服务是客户端向Binder驱动发起获取服务请求，Binder驱动通过客户端传递过来的服务名称去ServiceManager进程的注册表中去查找，找到对应的服务实体后并将服务的实体返回给客户端。这样客户端就能和服务端进行通信了。最后使用服务，客户端向服务端发送数据时，首先会将数据保存在自己的用户空间中，然后binder驱动通过copy from user将数据从用户空间复制到内核空间，因为服务端通过mmap函数将自己的用户空间内存直接映射到了内核空间，而binder驱动从客户端用户空间复制的数据会直接放到服务端的映射地址里，这样服务端取数据时直接就可以取出了。

## 2. AIDL生成的java类的类结构是怎么样的？

答：假设有一个Student的aidl文件，通过android的make后，就会在build的目录下生成一个Student的java类，它是一个Student的接口，继承自IInterface接口，它内部有一个静态的Default类，实现了Student接口，还有一个Stub类，该类是一个静态的抽象类，继承自Binder，实现了Student接口，里面有一个onTransaction方法，一个asInterface方法，在该类中还有一个静态的Proxy类，该类实现了Student接口。

## 3. Binder的优势是什么？

答：Binder通信只需要一次复制，它是基于C/S模型，它的安全性很高，使用简单。

# 并发

## 1. 线程池有哪些？

答：在Android中的Executors中为我们定义了5种线程池，分别是newFixedThreadPool,它是一个线程池内线程数量固定的线程池，其线程数量固定，不会销毁也不会再创建。当有任务来时，如果有空闲线程，则会立即执行，如果没有，则会放在任务队列中，等有线程空闲后再执行。newCachedThreadPool，它是一个线程数量可以根据需求改变的线程池。当有新的任务时，如果没有空闲线程，则会立即创建一个线程区执行任务。当任务执行完成后，非核心线程会存活60秒，之后会销毁。newSingleThreadExecutor，它是只有一个线程数量的线程池，每次只执行一个任务，适合多任务按顺序执行的场景。newScheduledThreadPool，它是一个可以周期性或定时执行某任务的线程池。newSingleThreadScheduledExecutor，它是只有一个线程数量，能周期性或定时执行某任务的线程池。

# 设计模式

## 1. 设计模式有哪些？

答：设计模式分为建造型5种：（原工建单抽）原型模式，工厂模式，建造者模式，单利模式，抽象工厂模式。结构型7种：（桥装享代适外组）桥接模式，装饰器模式，享元模式，代理模式，适配器模式，外观模式，组合模式。行为型11种：（备责令策观模解访迭中态）备忘录模式，责任链模式，命令模式，策略模式，观察者模式，模版模式，解释器模式，访问者模式，迭代器模式，中介模式，状态模式。

# VM

## 1. java虚拟机运行时数据区在规范上是怎么划分？

答：在规范上，jvm划分为5大区域：堆，方法区，程序计数器，虚拟机栈，本地方法栈。其中堆和方法区是线程共享，程序计数器、虚拟机栈和本地方法栈是线程私有。

## 2. 堆上主要存放的是什么？

答：堆上存放的是对象

## 3. 虚拟机栈上存放的是什么？

答：虚拟机栈上存放的是栈帧，栈帧里存放的是局部变量表，操作数栈，动态链接，方法返回地址。

## 4. 方法区存放的是什么？

答：方法区存放的是JVM加载的类信息，常量，静态变量，即时编译后的代码数据。

# Java



# 并发

## 1. 线程

### 1.1 线程的状态有哪些？

答：线程状态分为：新建（NEW），运行(RUNNABLE)，阻塞(BLOCKED)，等待(WAITING)，超时等待(TIMED_WAITING)，终止(TERMINATED)。新建状态是指通过new 方法创建一个线程对象，运行状态可细分两个状态，分别是就绪状态(READY)和运行中(RUNNING)状态。就绪状态是指调用了线程的start方法，但未获得CPU的使用权，该线程将进入到可运行线程池中，等待获取CPU的使用权。运行中状态表示线程获取到了CPU使用权，正在执行任务。阻塞状态表示线程竞争同步锁时被阻塞，该线程将进入到锁池，等待获取锁。等待表示调用了wait方法释放了锁，该线程将进入到等待池中，需要另外一个线程调用notify或者notifyAll方法才能唤醒，唤醒后会进入锁池。超时等待表示调用了sleep或者wait(time)方法，当等待时间到了后会进入到锁池。终止状态表示线程的run方法调用结束。

### 1.2 线程调用run方法结束后，还能调用start么？

答：线程的run方法结束后，就进入了终止状态，无法再调用start来执行。

### 1.3 线程的创建方式有哪些？

答：线程可以有四种方式启动：（1）传入Runnable，（2）重写Thread的run方法，（3）创建一个Callable对象并将该对象传入到FutureTask，然后将FutureTask传入到Thread中，（4）通过线程池创建线程

## 2 多线程

### 2.1 Android中多线程有哪些？

答：Android中多线程有newFixedThreadPool，newCachedThreadPool，newSingleThreadExecutor，newScheduleThreadPool，newSingleScheduleThreadExecutor。newFixedThreadPool返回一个线程数量固定的线程池，线程池里的线程不会销毁也不会再创建。newCachedThreadPool返回一个线程数量不固定的线程池，线程数量根据实际情况来增加。当任务到来时，如果没有线程空闲，且未达到最大线程数量，则线程池会创建新的线程去执行任务。当非核心线程空闲时，如果在存活时间内没有任务到来，则会销毁。newSingleThreadExecutor返回一个只有一个线程的线程池，适合多个任务按顺序执行。newScheduleThreadPool返回一个固定线程数量，且能执行周期性或定时任务的线程池。newSingleScheduleThreadExecutor返回只有一个线程数量的线程池，该线程池可以执行周期性任务或定时任务。

### 2.2 线程池的拒绝策略有哪些？

答：有四种，分别是AbortPolicy，DiscardPolicy，DiscardOldestPolicy和CallerRunsPolicy。AbortPolicy会丢弃任务并抛出RejectedExecutionException异常；DiscardPolicy会丢弃任务，但不会抛出异常；DiscardOldestPolicy丢弃队头的任务，并在队尾插入任务。CallerRunsPolicy会将任务交由正在执行的线程去执行。

### 2.3 线程池的执行过程？

答：一个任务到来时，首先判断线程池中核心线程数是否已达到corePoolSize值，如果没有达到，则创建核心线程并执行任务。如果达到了，则判断任务队列是否已满，如果没有满，则加入到队列中，如果满了，则判断线程数量是否已达到maximumPoolSize，如果没有达到，则创建线程去执行任务，如果达到了，则调用拒绝策略来处理任务。

### 2.4 线程池的几个重要参数？

答：corePoolSize表示核心线程数量，maximumPoolSize表示最大线程数量，keepAliveTime表示非核心线程在空闲状态下的最大存活时间。workQueue表示任务队列。threadFactory表示创建线程的线程工厂。

### 2.5 线程池线程数量选择？

答：如果是IO密集型任务，则线程数量应该为CPU数量*2，如果是CPU密集型任务，则线程数来给你应该为CPU+1比较合适。

### 2.6 线程池如何复用线程？

答：调用线程池的execute方法时，会传入一个Runnable对象，该对象最终会被封装到Work对象中，该对象是一个Runnable类型。当线程池创建线程时，会将Work传入到线程中，而Work的run方法里，会有一个while循环，它会从任务队列中循环取出任务调用其run方法进行执行，这就达到了线程复用的效果。

### 2.7 线程池的好处？

答：线程池可以对线程进行复用，减少了线程的创建和销毁，提高了性能。

# Activity

## 1. Activity的生命周期有哪些？

答：Activity的生命周期有onCreate, onRestart, onStart, onResume, onPause, onStop, onDestroy.

## 2. onSaveInstanceState调用时机？

答：在android P之后，在onStop之后调用，在P之前，在onStop之前调用。在以下情况下可能调用：（1）旋转屏幕，（2）按home键进入后台；（3）跳转到其它Activity；

## 3. onRestoreInstanceState调用时机？

答：该方法的调用在onStart到onPostCreate之间，在Activity重建时调用，比如屏幕旋转Activity重建时调用。

## 4. Activity的启动模式

答：Activity的启动模式分为4种：standard，activity的默认模式，每次都会重新创建activity加入到任务栈中；singleTop，任务栈的栈顶如果有该模式的activity，则复用，否则重新创建activity并加入到任务栈中；singleTask，任务栈中如果有该模式的activity，则将其上的activity出栈，然后复用该activity。如果没有，则重新创建activity并入栈。singleInstance，该模式下会重新创建一个任务栈来存放activity。

## 5. taskAffinity的作用及用法？

答：taskAffinity翻译为亲和力，它给任务栈指定一个名称，单独使用taskAffinity是没有效果的，它需要配合FLAG_ACTIVITY_NEW_TASK或者launchMode = "singleTask"使用，当指定模式为FLAG_ACTIVITY_NEW_TASK或者launchMode = "singleTask"时，相同taskAffinity的Activity会被分配到同一个任务栈中。

## 6. allowTaskReparenting的作用及用法

答：allowTaskReparenting允许Activity运行时重新选择自己的任务栈。





# 动画

## 1. Android中动画分为几种？

答：分为帧动画，补间动画和属性动画。帧动画就是播放一组图片达到动画的效果，补间动画就是通过移动、变换、伸缩、旋转来达到动画的效果，属性动画是通过改变View的属性来达到动画效果的。

## 属性动画的原理


# 网络

## TCP和UDP的区别？

答：（1）TCP的头结构与UDP的头结构是不同的。TCP的头结构包括来源端口、目的端口、SYN/ACK状态位，序号，确认序号，窗口大小，校验和。而UDP的头结构包括来源端口，目的端口，长度域，校验和。（2）TCP的特点与UDP的特点不同，TCP可靠，有序，面向字节流，速度慢，较重量，UDP不可靠，无序，面向报文，速度快，轻量。（3）TCP有拥塞控制和流量控制，它是通过滑动窗口来实现的，UDP没有。（4）TCP连接时需要三次握手，断开连接时需要四次挥手，但UDP不用。（5）UDP用于实时性要求比较高，且对传输数据的安全性和可靠性不是特别大的时候，允许丢包。TCP用于实时性要求不高，安全性和可靠性比较高。

## TCP的三次握手

答：客户端向服务端发送建立连接请求，发送的TCP头部为SYN=1表示同步，ACK=0，表示请求，seq=x表示当前发送的数据包的序号为x。客户端发送后就进入里同步已发送阶段。服务端接收到请求后，会发送一个确认数据包，头部结构为SYN=1，表示同步，ACK=1表示应答，seq=y表示当前数据包的序号为y，ack=x+1，表示客户端下一个发送的数据的序号应该为x+1;发送确认数据包后，服务端就进入到里同步已响应阶段。客户端收到消息后，会发送一个确认包，ACK=1，seq=x+1,ack=y+1。之后客户端和服务端就建立了连接。





