Welcome to the Mesa/drm wiki!


直接渲染管理器编辑

***

直接渲染管理器(Direct Rendering Manager)是给予DRI客户端直接访问硬件的内核模块。
　　该模块处理DMA,AGP内存管理，资源锁和安全硬件访问。为了支持多个并发的3D应用，3D画图硬件必须以共享形式来看待。提供锁来保持互斥。DMA传输和AGP结构用来发送buffer和图像命令给硬件。最后，必须有安全保证，防止客户端使用图像硬件进行权限提升
DRM的位置

因为Linux内核内部接口和数据结构随时可能改变，因此DRI内核模块对于特殊内核版本必须特别编译。DRI【Direct Rendering Infrastructure 可翻译为：直接着色基础结构（基层直接渲染）；DRI是一个安全且有效率的直接对显示硬件存取的方法。它包含对X server,一些client函数库、以及对内核的变更；DRI的一个主要目的就是提供高效能的OpenGL支持】内核模块防止目录为/lib/modules/.../kernel/drivers/gpu/drm,一般情况下，不管DRI模是否需要，X服务都自动加载.[1] 
DRI：Direct Rendering Infrastructure 可翻译为：直接着色基础结构（基层直接渲染）；DRI是一个安全且有效率的直接对显示硬件存取的方法。它包含对X server,一些client函数库、以及对内核的变更；DRI的一个主要目的就是提供高效能的OpenGL支持。
DRM如何支持DRI

DRM以如下三种主要方式支持DRI
(1)DRM提供图形硬件的同步访问。直接渲染系统由多个实体（如xserver，多重直接渲染客户端以及内核）对图形硬件的直接访问产生竞争。当前对于PC级机器的硬件会被上锁，当超过一个实体访问这个硬件的时候。
(2)DRM强制使用DRI安全规则访问图形硬件
(3)DRM提供通用的DMA引擎

***

AGP(Accerlate Graphic Port)[AGP 百度百科](http://baike.baidu.com/subview/4204/5143266.htm)

***

DMA(Direct memory access,直接内存访问)


Direct Memory Access（存储器直接访问）。这是指一种高速的数据传输操作，允许在外部设备和存储器之间直接读写数据，既不通过CPU，也不需要CPU干预。整个数据传输操作在一个称为"DMA控制器"的控制下进行的。CPU除了在数据传输开始和结束时做一点处理外，在传输过程中CPU可以进行其他的工作。这样，在大部分时间里，CPU和输入输出都处于并行操作。因此，使整个计算机系统的效率大大提高[1]  。
DMA的概念:DMA是在专门的硬件（ DMA）控制下，实现高速外设和主存储器之间自动成批交换数据尽量减少CPU干预的输入/输出操作方式。


DMA技术的弊端：
因为DMA允许外设直接访问内存，从而形成对总线的独占。
这在实时性强的硬实时系统的嵌入式开发中将会造成中断延时过长。这在军事等系统中是不允许的。


DRM is intended to support the needs of complex graphics devices,usually containing programmable pipelines well suited to 3D graphics acceleration. it deals with:
 

1.A DMA queue for graphic buffers transfers.
2. It provides locks for graphics hardware,treating it as shared resource for simultaneous 3D applications
3. And it provides secure hardware access, preventing clients for escalating privileges

with KMS( kernel Mode Setting), the user can ask kernel to enable native resolution in the frame buffer, setting certaiin display resolution and color depth mode. One of the benefits of doing it in kernel is that, since the kernel is in complete control of the hardware. it can switch back in the case of failure.


In order to allocate command buffers, cursor memory, scanout buffers,etc. the device-specific driver should support a memory manager, and GEM(Graphics Execution Manager) is the manager with more acceptance these days, because of its simplicity. It ensures conflict-free sharing of data between applications by managing the memory synchronization. This is important because modern graphics hardware are essentially NUMA environments.


What is the deal with KMS?


It relies GEM and DRM to allocate frame buffers and to configure the display. And it is important to us because almost all of the ioctls called by the GStreamer elements are part of the KMS subset.



A good simple introduction for linux graphics stack  [Linux graphics Stack](http://blog.mecheye.net/2012/06/the-linux-graphics-stack/#rendering-stack)
