一  Java的锁
1 互斥锁/读写锁

互斥锁：
互斥锁是指一次最多只有一个线程可以持有的锁,ReentrantLock是一个可重入的互斥锁,所谓可重入：
可重入锁指的是在一个线程中可以多次获取同一把锁，比如：
一个线程在执行一个带锁的方法，该方法中又调用了另一个需要相同锁的方法，则该线程可以直接执行调用的方法，而无需重新获得锁；

ReentrantReadWriteLock
读写锁在读文件的时候上读锁,在写文件的时候上写锁,读锁和读锁之间不互斥,读锁和写锁之间互斥,写锁和写锁之间互斥
读写锁解决的一个很大的问题就是：
解决了synchronsized的一个性能问题：读和读之间互斥

互斥锁在java中的具体实现是ReentrantLock
读写锁在java中的具体实现是ReadWriteLock



先来说说ReentrantLock
ReentrantLock锁有两种模型：http://blog.csdn.net/yanyan19880509/article/details/52345422
公平锁模型：
非公平锁模型：






3 
锁的效率的对比

