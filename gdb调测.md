# 1.gdb工具介绍

## 1.1 gdb简介

GNU发布的Unix、Linux平台下的程序调试工具(GNU Project debugger)。

gdb通过系统调用ptrace()来观察和控制另一个程序(被追踪者)的执行，并检查和改变被追踪者的内存及寄存器。主要用于实现断点调试和追踪系统调用。

## 1.2 gdb三种调试方法

1.直接gdb启动程序并调试(#gdb [program])

一般是设置好so加载路径后，逐步跟踪程序运行到问题点。

先启动gdb，然后用gdb启动进程，一般自测demo问题都可以用这类方式调测。

2.调试core文件

可以直接看到core文件产生时的信息，如使用bt查看调用栈，以及寄存器现场信息。

现网、实验室等环境上，难以attach进程来调试，通过gdb core文件的方式反推代码问题。

如使用bt查看调用栈，以及寄存器现场信息等。

3.调试已在运行的文件(通过pid) #gdb [program] [pid]

当程序已经在运行时，使用gdb的attach功能调试目标进程。

gdb [program] [pid] 会自动识别第二个参数为pid(若为十进制数字)。

运行gdb后，在gdb中使用指令(gdb) attach [pid]，该方式最常见。

如果使用源文件调试，可以直接#gdb -p [pid]来指定pid进入attach状态。

## 1.3 gdb常见通用命令介绍

### 1.3.1 常见gdb命令

断点命令 break(b)。打上断点之后使得函数单步执行。

删除断点命令 delete <break_point>，缩写d

查看堆栈命令 backtrace，缩写bt（打印最内层：bt n，最外n层： bt -n）。可以用于检查函数调用逻辑，检查代码执行逻辑是否异常。

查看所有线程堆栈 thread apply all bt。常用于检查死锁问题。

查看变量命令p，p <para_name> 变量名

查看所有局部变量 info local

转到线程命令 thread <thread_number>。用于转到进程中某一线程，之后可继续查看此线程的寄存器、堆栈等信息。

转到帧命令 frame <frame_number>。frame可理解为调用栈的层，通过frame命令可转到调用栈具体某一层。

执行下一步命令 next(n)

继续运行直到达到下一个断点命令 continue(c)

进入子函数命令 step(s)

结束子函数返回到调用函数命令 finish(f)

结束循环命令 until(u)

查看内存地址 examine(x) : x/<n/f/u> <addr> 其中x/代表执行examine命令，n、f、u是命令执行参数(格式化参数)。

查看数据 print ：print /f exp exp是表达式，/f指定打印时的格式。

信号 signals ：x/<n/f/u><addr>    info signals打印信号种类表及GDB对他们相应的处理。    handle signal keyword改变GDB对signal信号的处理。    stop/nostop    print/noprint    pass/nopass

watch内存：    watch expr：GDB在expr被程序写及其值改变时停止。    rwatch expr：GDB在expr被程序读时停止。    awatch expr：GDB在expr被程序读和写时停止。    例如可使用 watch*(int*)addr命令，检查内存地址是否有变化。

info register：查看寄存器    ir查看当前栈的所有寄存器信息

### 1.3.2 gdb不阻塞进程运行

一般业务进程都会有心跳机制，使用gdb调试时一般需要先关闭心跳功能，避免长时间断住进程而导致复位。

可以通过形如 gdb -batch -ex "command" -p pid 命令不阻塞进程运行。

也可使用GDB的command命令，自定义操作，该使用用在问题复现场景较多。

# 2.gdb跟踪调试

操作系统上有若干进程，每个进程中又有若干线程。GDB调试实际就是attach到进程上，对线程进行调试。

## 2.1 gdb简单跟踪调试

### 2.1.1 gdb带调试信息文件跟踪

加-g选项之后，可以在gdb调试界面看到被调试文件的函数名和行号，即可在此基础上进行单步跟踪操作。

### 2.1.2 gdb不带调试文件跟踪(带-g的obj反汇编)

但是对大部分release版本，其中往往没有调试信息，因此需要其它一些方法来辅助调试。最好用的就是相同版本的代码编译一份带-g选项的obj(objdump -d -S -l demo_step.o)，反汇编出带文件名和行号的汇编代码。之后找到gdb在汇编代码上的对应调试位置，进行调试。

### 2.1.3 gdb不带调试文件跟踪(无-g的obj反汇编)

若运行时未加-g选项，即没有-g选项的obj文件。此时在没有文件名和行号的场景下，需要一定的汇编能力基础，来解读gdb调试信息。

快速查看汇编方式：

1.使用objdump -dr demo_step.o方式，查看重定位项，可以看到函数调用关系，可以帮助看整个汇编。

2.查看寻址偏移，可以帮助查看操作是否为结构体成员赋值。例如发现汇编中规律性的地址变化即可快捷找到对应的汇编语句位置。

3.查看代码中涉及的常量，一般0、1、-1或者是特殊magic值。

对复杂度不高、调用点比较明显的汇编，可以快速定位到问题发生点。实际定位过程中，可能会遇到较复杂汇编，可能需要较长时间才能处理完，因此要求编码时函数尽量简洁。

## 2.2 gdb多线程调试跟踪

GDB常用的多线程调试命令如下：

info thread : 显示所有thread线程(*号代表gdb的当前线程)

thread thread_num ：gdb现场切换到对应thread

thread apply ID1 ID2 command : 让所有被调试线程执行GDB命令command

b xxxx thread thread_num : 只给thread_num这个线程的xxxx函数打断点。

set scheduler-locking off|on|step : off不锁定任何线程，即所有线程都执行，是默认值。on只有当前被调试程序会执行。step当用"step"命令调试线程时，其它线程不会执行，但是用其它命令(如"next")调试线程时，其它线程也许会执行。

thread apply all bt : 查看所有线程调用栈(常用)。

## 2.3 gdb打印调用栈技巧

GDB多线程调试-打印所有线程调用栈进阶 ： 可以使用thread apply all bt命令，但有一些产品进程不适用这个命令：
eg
1.attach到进程上，打印全量调用栈时间过长，导致进程复位；2.如单板环境解析core文件，经常打一半时就断了，需要切换到线程上手动一个个打。

对1，只获取指定任务的调用栈：使用 find /proc/pid/task/ -name "sched" | xargs grep threads 获得对应任务tid。
使用 gdb -batch -ex "bt" -p 82087 获取对应线程调用栈。知道 thread id 时也可以使用以下方式：gdb -batch -ex "thread2" -ex "bt" -p pid。

对2，可以依次打印所有任务调用栈：使用 gdb -c /var/core/core_taskid a.out    (gdb) info thread 命令来查看线程，在gdb中define循环打印线程调用栈命令。

# 3.gdb内存监控

c/c++可以灵活使用指针，因此经常要处理内存破坏类型的问题。

主要包括3种内存监控方式：

1.gdb的watch内存功能   使用方便，但是有部分产品不使用gdb，arm单板存在断点watch功能不完善，导致无法使用。 

2.使用系统的mprotect接口进行内存保护    优点是属于系统库自带的内存保护函数，可以通过维测版本或补丁方式进行设置。缺点是只能按内存页大小进行保护(4K页的倍数)，无法单独保护一个int场景，同事需要手动去保护。

3.使用系统调用perf_event能力，使用数据断点功能    优点是从Linux 2.6.33版本之后就支持该数据断点功能，将该功能封装为API后，gdb下或者命令行调用都可以。缺点是需要将代码编译到进程、动态库中以及补丁中使用。DOPRA当前版本已经对该断点封装对外接口，上层组件可直接使用。

上述3种内存监控功能只能解决知道某块内存有问题后，断点设置，以复现的手段来定位问题。

## 3.1 gdb watch断点功能进行内存监控

gdb watch功能，在开发代码自验证过程中是用的比较多，此阶段问题一般复现概率高或者必现，使用该方法能帮助快速的定位问题。

当watch全局变量的时候watch g_pstModInfo这种方式即可，一般都是watch某个内存地址，使用方式为watch/rwatch/awatch *(int*) <addr>

## 3.2 mprotect接口进行内存监控

该方式使用场景一般为，申请一大块内存(大于4K)，该内存数据不修改或很少修改。例如有一些配置数据，升级或命令下发的时候才会改写，若发现这块数据被踩且地址不确定，可以使用该方式将整个范围保护起来(写完保护起来，需要写的时候再去保护)。

函数 int mprotect(void *addr, size_t len, int prot); addr需要页对齐，len需要为页大小的倍数，prot的取值：PROT_NONE=0代表不能访问，PROT_READ=1代表可读，PROT_WRITE=2代表可写，PROT_EXEC=4代表可执行。

## 3.3 使用perf_event数据断点进行内存监控

perf_event是内核对用户态提供软硬件性能数据的一个统一的接口，用户提供过perf_event的句柄操作能获取到各式各样的性能数据。

用户态接口：int perf_event_open(struct perf_event_attr *attr, pid_t pid, int cpu, int group_fd, unsigned long flags);

用于打开特定的perf事件，参数attr指定事件类型及参数，参数pid指定被监控的进程或者cgroup，参数cpu指定cpu id，参数group_fd指定perf事件组，参数flags可以在linux下man perf_event_open，看到具体说明。

从linux 2.6.33之后提供了PERF_TYPE_BREAKPOINT硬件断点功能。断点类型可设置：
BREAKPOINT_EMPTY 无断点，BREAKPOINT_R 读被计数，BREAKPOINT_W 写被计数，BREAKPOINT_RW 读写被计数，BREAKPOINT_X 执行被计数。

# 4.gdb异常问题定位

## 4.1 常用寄存器介绍

### 4.1.1 x86_32

### 4.1.2 x86_64

### 4.1.3 arm_32

### 4.1.4 arm_64

## 4.2 任务栈原理介绍

### 4.2.1 x86_32

### 4.2.2 arm_32

## 4.3 异常问题定位

### 4.3.1 x86_32

### 4.3.2 arm_32

### 4.3.3 arm64_ilp32
