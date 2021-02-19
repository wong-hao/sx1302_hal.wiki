### 1 [总览](https://github.com/Lora-net/sx1302_hal/tree/master/libloragw/tst)
1. 各种reference design:
   > 4.3 Starting Raspberry Pi

2. [Rejee](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/M-GW1302S%20%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C(2)(1)(1).pdf)



#### 1.1 接收测试：
```cpp
pi@raspberrypi:~/sx1302_hal/bin $ ./test_loragw_hal_rx -r 1250 -a 486.6 -b 487.4
```
1. 官方建议[M-HL9-EV连金黄天线](https://www.bilibili.com/video/BV1Yt411N7MV)，但实测用直黑天线也行，且发包间隔要长，避免丢包接收不到

2. - 接收测试的[size](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_rx.c#L406)即PHYPayload.size
   - [接收几个数据包 -z参数](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_rx.c#L353)
   
3. 接收到的数据就是原始的[**PHYPayload**](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_rx.c#L407)，而不是**data**



#### 1.2 发送测试
```cpp
pi@raspberrypi:~/sx1302_hal/bin $ ./test_loragw_hal_tx -r 1250 -f 487.0 -s 12 -n 10 --pwid 22
```

[默认发送nocrc、C4/5](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_tx.c#L520)，与下行链路相同

发送测试的size即PHYPayload.size:
- [-z参数](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_tx.c#L81)
- [不用参数则随机](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_tx.c#L572)

[PHYPayload具体内容](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_tx.c#L528)

