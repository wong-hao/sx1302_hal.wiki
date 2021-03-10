### 1 Global.config
[本人配置好的](https://github.com/wong-hao/sx1302_hal/blob/master/packet_forwarder/global_conf_raspberrypi1.json)

### 2 参数含义
#### 2.1 总览
1. 各种Reference design:
   > 5 JSON file for RF Parameter Tuning
2. [SX1302 packet forwarder](https://github.com/Lora-net/sx1302_hal/tree/master/packet_forwarder#4-usage)
   > "SX130x_conf" that should contain the parameters for the Lora concentrator board (RF channels definition, modem parameters, etc) 
   >
   > JSON object called "gateway_conf" that should contain the gateway parameters (gateway MAC address, IP address of the server, keep-alive time, etc)
3. [AnswerInTheWind](https://www.cnblogs.com/answerinthewind/p/13154904.html)
4. [Rimelink](https://blog.csdn.net/jiangjunjie_2005/article/details/54603122)
#### 2.2 具体内容
1. IF chain: 
   - IF = Intermediate frequency
   - [How many packets can the SX1301 demodulate?](https://lora-developers.semtech.com/knowledge-base/faq/P40)
2. RF chain:
   - RF = Radio frequency
3. antenna gain: 
   - [What is antenna gain offset?](https://lora-developers.semtech.com/knowledge-base/faq/P40)
4. SyncWord: LoRaWAN Regional Parameters得出0x34 (Public)
5. freq:
   - [小七说LoRa](https://mp.weixin.qq.com/s/jtwMUjgYRUyFYekrtfBhJQ)
   - [Rimelink](https://blog.csdn.net/jiangjunjie_2005/article/details/77895737)
   - LoRaWAN频率计划 (CN470_80_87):
     - [TTN](https://www.thethingsnetwork.org/docs/lorawan/frequency-plans.html#cn470-510)
     - [heltech](https://heltec-automation.readthedocs.io/zh_CN/latest/general/lorawan_frequency_plans.html#cn470-510)
6. GPS:
      > [The beacon payload, BCNPayload, consists of three parts: a network common part (that is, this data is sent identically by all gateways), an optional gateway-specific part (this part may be different for each gateway), and a timestamp time in seconds since January 6, 1980 00:00:00 UTC (the start of the GPS epoch).](https://lora-developers.semtech.com/library/tech-papers-and-guides/lorawan-class-b-devices)
      >
      > [In order for a LoRaWAN network to support Class B devices, all the LoRaWAN gateways in this network need to have a built-in GPS timing source, so they all can be synchronized to the exact beacon timing.](https://lora-developers.semtech.com/library/tech-papers-and-guides/lora-and-lorawan/)
      >
      > [Most commercial gateways have either a built-in GPS or have an input to use an external one. The GPS is mandatory for Class B so that the beacons are all synchronized.](https://lora-developers.semtech.com/knowledge-base/faq)
7. fine_timestamp:
- > [Fine Timestamp capability that enables Time Difference of Arrival (TDOA) network-based geolocation.](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1303)
- [Why does Semtech force the encryption of the high resolution time-stamps in the gateway?](https://lora-developers.semtech.com/knowledge-base/faq/P120)
- [Why does Semtech control the high resolution time-stamping?](https://lora-developers.semtech.com/knowledge-base/faq/P120)
- > [The SX1303 offers Fine Timestamp capability, which can be used with Semtech’s differential time of arrival technology.](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/DS_SX1303_W_APP_V1_2.pdf) 
8. rssi_offset:
   - [What is the value of the rssi_offset parameter in the global_conf.json file on a gateway running on SX1301?](https://lora-developers.semtech.com/knowledge-base/faq/P40)
9. chan_multiSF_i:
    - demodulation channels
    - SF: 5-12 / 8
    - 8*8 = 64
    - radio对应radio_i
    - if对应radio_i的freq:
      - 对应[rxpk](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/LoRa%20gateway%20to%20network%20server%20interface%20definition.pdf)的chan、rfch与freq