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
