### 1 更详细的内容见[代码注释](https://github.com/Lora-net/sx1302_hal/blob/master/packet_forwarder/src/lora_pkt_fwd.c)

### 2 [SX1302 Application Programming Interface](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/DS_SX1302_V1.2.pdf)
> Through SPI interface, the SX1302 is fully controlled by its host, whether it is a MCU (smal-size cell) or a Linux MPU for higher-end gateways.
Semtech fully abstracts the complexity of the SX1302 and its companions chips by delivering two libraries as open-source code:
> SX1302 HAL (Hardware Abstraction layer), incorporating all of the required code to initialize, calibrate, run and exchange radio packets with the gateway board
> 
> SX1302 Packet Forwarder, which is a simple example application of how a gateway can be connected to a host. The host, in a LoRaWAN network, is typically cloud-based, but can also be co-located with the gateway in case of small-scale networks
All of these open-sourced libraries are available from Github on https://github.com/Lora-net/sx1302_hal.


### 3 [SX1250 Host Controller Interface](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/DS_SX1302_V1.2.pdf)
> Semtech has optimized the complete reference design, made of SX1250 and SX1302, and is providing a complete Hardware Abstraction Layer (HAL), self-contained, to operate a gateway. On top of the HAL, an example application using the transceiver is also posted, it is named “Packet Forwarder”.
>
> HAL and Packet Forwarder should be used as they are, and packaged in a larger library including a rich feature set required in an industrial gateway, such as capability to upgrade remotely, or establish a secured link to a server.
>
> Official libraries are released for public use under a revised BSD license, and can be found on our “LoRa-net” Github repository, available at https://github.com/Lora-net

### 4 [SX1302CxxxGW1 Software Overview](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/Corecell_Reference_Design_User_Guide_V1_2.pdf)
> The Corecell reference design software can be split in two main parts: 
> 
> The packet forwarder is a program running on the host of a LoRa® gateway that forwards RF packets received by the concentrator to a server through an IP/UDP link, and emits RF packets that are sent by the server. 
> 
> The sx1302_hal is a host driver/HAL to build a Corecell reference design which communicates through SPI with a concentrator board based on Semtech SX1302 multi-channel modem and SX1250 RF transceivers.

