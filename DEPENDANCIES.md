### 1 [总览](https://github.com/Lora-net/sx1302_hal/tree/master/packet_forwarder#3-dependencies)
> This program uses the Parson library (http://kgabis.github.com/parson/) by Krzysztof Gabis for JSON parsing. Many thanks to him for that very practical and well written library.
> 
> This program is statically linked with the libloragw Lora concentrator library. It was tested with v1.3.0 of the library but should work with any later version provided the API is v1 or a later backward-compatible API. Data structures of the received packets are accessed by name (ie. not at a binary level) so new functionalities can be added to the API without affecting that program at all.
> 
> This program follows the v1.3 version of the gateway-to-server protocol.
> 
> The last dependency is the hardware concentrator (based on FPGA or SX130x chips) that must be matched with the proper version of the HAL.

### 2 c library function
```cpp
#include <stdint.h>         /* C99 types */
#include <stdbool.h>        /* bool type */
#include <stdio.h>          /* printf, fprintf, snprintf, fopen, fputs */
#include <inttypes.h>       /* PRIx64, PRIu64... */

#include <string.h>         /* memset */
#include <signal.h>         /* sigaction */
#include <time.h>           /* time, clock_gettime, strftime, gmtime */
#include <sys/time.h>       /* timeval */
#include <unistd.h>         /* getopt, access */
#include <stdlib.h>         /* atoi, exit */
#include <errno.h>          /* error messages */
#include <math.h>           /* modf */

#include <sys/socket.h>     /* socket specific definitions */
#include <netinet/in.h>     /* INET constants and stuff */
#include <arpa/inet.h>      /* IP address conversion stuff */
#include <netdb.h>          /* gai_strerror */

#include <pthread.h>
```

注意: [```#if...#endif ```](https://blog.csdn.net/dwell548560/article/details/76187095): Source Insight 4.0不能看出哪些代码不能实际运行，而VS code可以通过虚化代码显示
#### 2.1 复杂函数

##### 2.1.1 <signal.h>
1. [SIGINT、SIGQUIT、 SIGTERM、SIGSTOP](https://blog.csdn.net/pmt123456/article/details/53544295)
2. [```system()```](https://blog.csdn.net/joker0910/article/details/6646336)

##### 2.1.2 <unistd.h>
1. https://blog.csdn.net/u014470361/article/details/84110216

##### 2.1.3 <pthread.h>
1. [```pthread_mutex_lock() / pthread_mutex_unlock()```](https://blog.csdn.net/yusiguyuan/article/details/40627775)，注意每次使用时lock的pthread_mutex_t对象都不同
2. [```pthread_create()```](https://blog.csdn.net/liangxanhai/article/details/7767430)
3. [```pthread_join()```](https://ask.csdn.net/questions/267690?utm_medium=distribute.pc_relevant_t0.none-task-ask_topic-BlogCommendFromBaidu-1.control&depth_1-utm_source=distribute.pc_relevant_t0.none-task-ask_topic-BlogCommendFromBaidu-1.control)
4. [```phtread_cancel()```](https://www.cnblogs.com/lijunamneg/archive/2013/01/25/2877211.html)
5. - [```time()```](https://blog.csdn.net/zyex1108/article/details/45154211)
   - [```gtime()```](https://www.runoob.com/cprogramming/c-function-gmtime.html)
   - [```strftime()```](https://blog.csdn.net/SanQi_Abao/article/details/94964665)：获得stat_timestamp：目前的格林威治时间
   - [```clock_gettime```](https://blog.csdn.net/weixin_44880138/article/details/102605681)

##### 2.1.4 <sys/socket.h>: 用于gateway与server通信
1. [```getaddrinfo()```](https://www.jianshu.com/p/df165c54d0b2)
2. [```getaddrinfo()```](https://blog.csdn.net/u011003120/article/details/78277133)
   - for (q=result; q!=NULL; q=q->ai_next)：简单来说就是遍历。因为一个域名可能不止一个IP地址，所以，需要遍历res中的next，如下，是否还有下一个节点(即是否还有下一个IP地址信息)
3. [```socket()```](http://c.biancheng.net/view/2131.html)
4. [```getnameinfo()```](https://blog.csdn.net/ahafg/article/details/52908705)
5. [```connect()```](https://blog.csdn.net/cj83111/article/details/5364138)
6. [```send()```](https://www.cnblogs.com/jianqiang2010/archive/2010/08/20/1804598.htmll)
7. [```recv()```](https://www.cnblogs.com/fnlingnzb-learner/p/8523206.html)
8. [```setsockopt()```](https://allen.blog.csdn.net/article/details/71078044?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-3.control&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-3.control)
9. [字节序](https://www.ruanyifeng.com/blog/2016/11/byte-order.html)
    - [Little Endian to Big Endian](https://www.scadacore.com/tools/programming-calculators/online-hex-converter/)

10. 典型变量
  - sock_up：
     - init：main
     - send：PUSH_DATA 
     - recv：PUSH_ACK 

  - sock_down：
     - init：main
     - send：PULL_DATA 
     - recv：
     - PULL_ACK 
     - PULL_RESP 

##### 2.1.5 <string.h>
1. [```snprintf()```](https://baike.baidu.com/item/snprintf())
2. [```modf()```](https://www.runoob.com/cprogramming/c-function-modf.html)

### 3 [Third party libraries：libtools](https://github.com/Lora-net/sx1302_hal/tree/master/libtools/src)
```cpp
#include "parson.h"  //.. / libtools / src / parson.c
#include "base64.h" //.. / libtools / src / base64.c
```

#### 3.1 复杂函数
1. Json相关: 
   - [Parson library](http://kgabis.github.io/parson/)

2. 解码相关:
   - bin_to_b64: PHYPayload -> data
   - b64_to_bin: data -> PHYPayload

注意：与节点是否入网无关，只要网关接收到data就能根据节点预设的NwkSKey、AppSKey在线解码出正确的PHYPayload 


### 4 [Core library: libloragw](https://github.com/Lora-net/sx1302_hal/tree/master/libloragw)
```cpp
#include "loragw_hal.h" //.. / libloragw / src / loragw_hal.c
#include "loragw_aux.h" //.. / libloragw / src / loragw_aux.c
#include "loragw_reg.h" //.. / libloragw / src / loragw_reg.c
#include "loragw_gps.h" //.. / libloragw / src / loragw_gps.c
```
### 5 jitqueue
```cpp
#include "jitqueue.h" //.. / packet_forwarder / src / jitqueue.c
#include "trace.h" //.. / packet_forwarder / inc / trace.h
```

### 6 tools
lgw_receive接收到的包调用其crc函数校验，与private function: crc16有本质区别

### 7 注意
1. .h文件介绍用法，.c文件介绍实现，都需要看
2. jit_*函数和lgw _*_*函数的用法：
   - a = function(b, &c, ...)
     - a：判断函数是否调用 (执行)成功的返回值
     - b：函数利用的变量
     - c：***函数改变的/得到的变量***