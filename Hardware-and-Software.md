### 1 硬件组成

#### 1.1 [SX1302 LoRa Gateway Baseband Processor](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/DS_SX1302_V1.2.pdf)
> The SX1302 can accommodate any of the following RF front-end devices: SX1250, SX1255 and SX1257, all of which are Semtech products. For any other device, hardware logic could be used on the interface for translation purposes. 
>
> The roles of these devices is to down-convert the RF signal to baseband (direct conversion or low-IF), and digitize it to feed the IQ samples to the SX1302 baseband chip.
>
> [The SX1301 device is the baseband signal processor for LoRa gateways. It takes 32 MHz, 1-bit I/Q digital baseband samples as an input. It is generally paired with two SX1257 front end digitizers, though it can be used with other forms of digital RF. This is often done with the 8 x SX1301 gateway architecture Senet uses in its network deployment.](https://lora-developers.semtech.com/knowledge-base/faq/P100)
#### 1.2 [SX1250 Multi-band Sub-GHz RF Front End](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/DS_SX1250_V1.2.pdf)
1. > The SX1250 is a half-duplex RF to IQ transceiver capable of low power operation in the 150-960 MHz ISM frequency bands. The radio comprises four main blocks:
    > - Analog Front End: the transmit and receive chains, as well as the data converter interface to ensuing digital blocks. The SX1250 transceiver is capable of delivering up to +22 dBm under the battery supply. Details on both the transmit and receive parts of the chips are given in Section 4. "Analog Circuit Description" on page 14 
    >
    > - Baseband Interface: after down-conversion and digitization, I/Q samples are made available to the companion baseband chip, over a 32 MHz digital interface, described in Section 5. "Baseband Interface" on page 18 
    >
    > - Control interface: the SX1250 transceiver is typically controlled by its companion baseband chip, through a UART or SPI interface. Details are found in Section 6. "Control Interface" on page 19

2. > [SX1257 can not demodulate LoRa or FSK modulations. It just downconverts a 2 MHz spectrum in the 800 MHz frequency band in raw I and Q signals.](https://lora-developers.semtech.com/knowledge-base/faq/P20)

3. analog-to-digital converter (ADC): analog signal -> digital signal

4. thread_jit入队出队的队列rf正是两个SX1250对应的radio_0、radio_1

#### 1.3 [SX1308](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/DS_SX1308_V1_2_W.pdf)
### 2 Concentrator reference design
#### 2.1 [SX1302CxxxGW1](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/Corecell_Reference_Design_User_Guide_V1_2.pdf)
1. multi-channel SX1302 baseband IC
2. two SX1250 RF transceivers

  > The SX1302 digital baseband chip is a highly innovative digital signal processing engine equipped with 16 modulators, capable of demodulating 64 combinations of LoRa packets, and 2 separate modulators.
  >
  > The SX1250 is a highly integrated RF to IQ transceiver capable of supporting multiple 
  modulation schemes over the 150-960 MHz ISM frequency bands.  
  >
  > One SX1302 and two SX1250 transceivers are used to complete an eight channel LoRa concentrator. 

3. 对应[Semtech udp packet forwarder v1.0.5](https://github.com/wong-hao/sx1302_hal/tree/backup)

#### 2.2 [SX1303CTSXXXGW1](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1303ctsxxxgw1)

可从[Added support for SX1303 chip, for further Fine Timestamping support.](https://github.com/Lora-net/sx1302_hal#v200)看出

#### 2.3 [SX1302CSSXXXGW1](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/Corecell_for_LBT_Spectral_Scan_gateway_USB_version_User_Guide_V1_0.pdf)

可从[Added support for Listen-Before-Talk for AS923 region / Added support for Spectral Scan with additional sx1261 radio](https://github.com/Lora-net/sx1302_hal#v200)看出; [Listen-Before-Talk (LBT) and Spectral Scan features need an additional sx1261 radio to be configured.](https://github.com/Lora-net/sx1302_hal/tree/master/libloragw)


#### 2.4 [SX1302CFDXXXGW1](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1302cfdxxxgw1)

可从[Merged the master-fdd-cn490 branch to bring support for CN490 Full-Duplex reference design](https://github.com/Lora-net/sx1302_hal#v200)看出

#### 2.5 [LoRa PicoCell Gateway](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/PicoCell_Gateway_V1_0_User_Guide_V1_1.pdf)
1. windows GUI:
   - [介绍](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/PicoCell_Gateway_V1_0_GUI_User_Guide_V1_1.pdf)
   - [下载](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1308p868gw)

### 3 [Semtech UDP packet forwarder (Gitee)](https://gitee.com/rejeee/gw1302s)

1. Reference design: 
- [SX1302CxxxGW1](https://www.semtech.com/products/wireless-rf/lora-gateways/sx1302cxxxgw1)
1. 与GitHub的[区别](https://gitee.com/rejeee/gw1302s/commit/b06b85a7c87fce9f7d462f55b5913a3dc0c47df9)：
- 使用``#if USE_I2C_SENSOR ... #endif``注释了 温度temperature相关I2C相关代码 
   - [I2C作用1](https://github.com/Lora-net/sx1302_hal/issues/28#issuecomment-755148306) 
   - [I2C作用2](https://github.com/Lora-net/sx1302_hal/blob/05416800cd3f3681db49201fe4335835ef91c1a2/libloragw/src/loragw_hal.c#L1283)
- 测试程序中默认的**boardconf.lorawan_public = true**改成了**boardconf.lorawan_public = false**
 ，但这与**global.config**默认SyncWord同步字设置不同，是毫无道理的
- **SX1302_RESET_PIN=23**改成了**SX1302_RESET_PIN=7**且去掉了其他GPIO引脚代码 (必须用GPOI7，其他没啥影响)

### 4 [Semtech UDP packet forwarder (Github clone)](https://github.com/wong-hao/sx1302_hal)
1. 与Github的[区别](https://github.com/Lora-net/sx1302_hal/compare/master...wong-hao:master)
### 5 [LoRa Basics Station](https://lora-developers.semtech.com/library/tech-papers-and-guides/how-to-use-lora-basics-station)
1. LoRa Basics Station = Semtech UDP packet forwarder + ChirpStack Gateway Bridge
2. [源码](https://github.com/lorabasics/basicstation)
3. [docs](https://doc.sm.tc/station/index.html)
4. [multitech](https://www.multitech.net/developer/software/lora/running-basic-station-on-conduit/)