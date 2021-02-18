### 1 [总览](https://github.com/Lora-net/sx1302_hal/tree/master/libloragw/tst)
1. 各种reference design:
   > 4.3 Starting Raspberry Pi

2. [Rejee](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/M-GW1302S%20%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C(2)(1)(1).pdf)



#### 1.1 接收测试：
1. 官方建议[M-HL9-EV连金黄天线](https://www.bilibili.com/video/BV1Yt411N7MV)，但实测用直黑天线也行，且发包间隔要长，避免丢包接收不到

2. 接收到的数据就是原始的**PHYPayload**，而不是data

```cpp
pi@raspberrypi:~/sx1302_hal/bin $ ./test_loragw_hal_rx -r 1250 -a 475.5 -b 476.5
===== sx1302 HAL RX test =====
INFO: rxpkt buffer size is set to 16
INFO: Select channel mode 0
CoreCell reset through GPIO7...
Opening SPI communication interface
Note: chip version is 0x10 (v1.0)
INFO: using legacy timestamp
ARB: dual demodulation disabled for all SF
Waiting for packets...

----- LoRa packet -----
    count_us: 11242393
    size:     18
    chan:     7
    status:   0x10
    datr:     12
    codr:     1
    rf_chain  0
    freq_hz   475900000
    snr_avg:  -10.2
    rssi_chan:128.0
    rssi_sig :118.0
    crc:      0xD228
81 0C 20 50 13 00 00 00 00 00 31 32 33 34 35 36 0D 0A 
Received 1 packets (total:1)

----- LoRa packet -----
    count_us: 21244909
    size:     18
    chan:     2
    status:   0x11
    datr:     12
    codr:     1
    rf_chain  1
    freq_hz   476500000
    snr_avg:  -6.5
    rssi_chan:142.0
    rssi_sig :136.0
    crc:      0x7ABE
81 0C 20 50 13 00 01 00 01 10 31 32 33 34 35 06 09 0A 

----- LoRa packet -----
    count_us: 21244961
    size:     18
    chan:     7
    status:   0x10
    datr:     12
    codr:     1
    rf_chain  0
    freq_hz   475900000
    snr_avg:  -10.0
    rssi_chan:128.0
    rssi_sig :119.0
    crc:      0xFABE
81 0C 20 50 13 00 01 00 01 00 31 32 33 34 35 36 0D 0A 
Received 2 packets (total:2)
^C
Nb valid packets received: 2 CRC OK (1)
Closing SPI communication interface
CoreCell reset through GPIO7...
=========== Test End ===========
```

#### 1.2 发送测试
```cpp
pi@raspberrypi:~/sx1302_hal/bin $ ./test_loragw_hal_tx -r 1250 -f 475.5 -s 12 -n 10 --pwid 22
```

[默认发送nocrc、C4/5](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_tx.c#L520)，与下行链路相同

发送测试的size即PHYPayload.size:
- [-z参数](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_tx.c#L81)
- [不用参数则随机](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_tx.c#L572)

[PHYPayload具体内容](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/tst/test_loragw_hal_tx.c#L528)

