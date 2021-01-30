# 5 硬件
## 5.1 组成
1. multi-channel SX1302 baseband IC
2. two SX1250 RF transceivers
   
这与global.config中的"SX130x_conf"紧密相关：["SX130x_conf" that should contain the parameters for the Lora concentrator board (RF channels definition, modem parameters, etc) ](https://github.com/Lora-net/sx1302_hal/tree/master/packet_forwarder)

## 5.2 Concentrator reference design
- [SX1302CxxxGW1](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1302cxxxgw1): v1.0.5
- [SX1303CTSXXXGW1](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1303ctsxxxgw1)，可从[Added support for SX1303 chip, for further Fine Timestamping support.](https://github.com/Lora-net/sx1302_hal/releases/tag/V2.0.0)看出
- [SX1302CSSXXXGW1](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1302cssxxxgw1)，可从[Added support for Listen-Before-Talk for AS923 region / Added support for Spectral Scan with additional sx1261 radio](https://github.com/Lora-net/sx1302_hal/releases/tag/V2.0.0)看出
- [SX1302CFDXXXGW1](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1302cfdxxxgw1)：可从[Merged the master-fdd-cn490 branch to bring support for CN490 Full-Duplex reference design](https://github.com/Lora-net/sx1302_hal/releases/tag/V2.0.0)看出
- The SX1302 digital baseband chip is a highly innovative digital signal processing engine 
  equipped with 16 modulators, capable of demodulating 64 combinations of LoRa packets, 
  and 2 separate modulators
- The SX1250 is a highly integrated RF to IQ transceiver capable of supporting multiple 
  modulation schemes over the 150-960 MHz ISM frequency bands.  
- One SX1302 and two SX1250 transceivers are used to complete an eight channel LoRa concentrator. 

## 5.3 与程序的关系
thread_jit入队出队的队列正是两个SX1250对应的radio_0、radio_1