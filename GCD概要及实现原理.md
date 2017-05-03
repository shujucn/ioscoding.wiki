
***
## GCD
Grand Central Dispatch（GCD）是Apple开发的一个多核编程的解决方法。该方法在MacOSX10.6雪豹中首次推出，并随后被引入到了iOS4.0中。GCD是一个替代诸如NSThread, NSOperationQueue等技术的很高效和强大的技术。GCD能够帮助我们使用非常简洁高效的方法实现复杂繁琐的多线程编程。

下面的例子列举了简单的异步线程处理，在后台处理完耗时的程序之后，在主线程更新UI。

```
 dispatch_async(queue, ^{
       /*
        * ...
        * 长时间处理的Code
        */
        
        //处理结束，主线程更新UI
        // 使用dispatch_get_main_queue() 获得主线程
        dispatch_async(dispatch_get_main_queue(), ^{
            // ... code
            // 执行需要在主线程执行的更新UI代码
        });
    });
```
## GCD的实现原理







### 参考文档
- 《Objective-C 高级编程iOS 与OS X多线程和内存管理》
- 《Effective Objective-C 2.0》
- 《[使用GCD编程 - 唐巧](http://blog.devtang.com/2012/02/22/use-gcd/)》
- 《[ConcurrencyProgrammingGuide](https://developer.apple.com/library/content/documentation/General/Conceptual/ConcurrencyProgrammingGuide/OperationQueues/OperationQueues.html#//apple_ref/doc/uid/TP40008091-CH102-SW1)》

***

***
