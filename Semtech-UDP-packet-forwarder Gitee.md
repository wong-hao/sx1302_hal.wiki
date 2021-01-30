### 1 Gitee
1. [repo](https://gitee.com/rejeee/gw1302s)

2. Reference design: 
   - [SX1302CxxxGW1](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1302cxxxgw1)
   - 与GitHub的[区别](https://gitee.com/rejeee/gw1302s/commit/b06b85a7c87fce9f7d462f55b5913a3dc0c47df9)：
     - 使用``#if USE_I2C_SENSOR ... #endif``注释了 温度temperature相关I2C相关代码 
       - [I2C作用1](https://github.com/Lora-net/sx1302_hal/issues/28#issuecomment-755148306) 
       - [I2C作用2](https://github.com/Lora-net/sx1302_hal/blob/05416800cd3f3681db49201fe4335835ef91c1a2/libloragw/src/loragw_hal.c#L1283)
       - Source Insight 4.0不能看出哪些代码不能实际运行，而VS code可以通过虚化代码显示
     - 测试程序中默认的**boardconf.lorawan_public = true**改成了**boardconf.lorawan_public = false**
       ，但这与**global.config**默认SyncWord同步字设置不同，故实际收发与测试时，终端同步字设置相反
       - SyncWord: LoRaWAN Regional Parameters得出0x34 (Public)
     - **SX1302_RESET_PIN=23**改成了**SX1302_RESET_PIN=7**且去掉了其他GPIO引脚代码 (必须用GPOI7，其他没啥用)


# 1 JSON configuration file: global.config
[本人配置好的](https://github.com/wong-hao/sx1302_hal/blob/master/packet_forwarder/global_conf.json)

## 1.1 参数含义
1. [AnswerInTheWind](https://www.cnblogs.com/answerinthewind/p/13154904.html)
2. [Rimelink](https://blog.csdn.net/jiangjunjie_2005/article/details/54603122)
3. IF chain: [Semetech](https://lora-developers.semtech.com/knowledge-base/faq/P40)
4. antenna gain: [Semetech](https://lora-developers.semtech.com/knowledge-base/faq/P40)