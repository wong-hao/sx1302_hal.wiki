### 1 Theory
#### 1.1 main
   ```main```：
   1. ```usage```：``./lora_pkt_fwd -h``
   2. ```parse_SX130x_configuration```
   3. ```parse_gateway_configuration```
   4. ```parse_debug_configuration```
   5. ```sig_handler```
   6. ```6 threads```


   作用：2~4显示固定内容，thread_up显示UPSTREAM json内容，main显示6 threads得到的统计内容，详见3.2节
   
---
#### 1.2 Five threads
> /* --- THREAD 1: RECEIVING PACKETS AND FORWARDING THEM ---------------------- */

   ```thread_up```：
   1. ```sig_handler```
   2. ```difftimespec```
   
   3. ``lgw_receive``: gateway从node接收rxpkt，并根据其属性构建UPSTREAM的datagram
   4. 只保留thread_up也可使得网络服务器正常接收、解析数据，仅仅是没有任何下行通信
---
> /* --- THREAD 2: POLLING SERVER AND ENQUEUING PACKETS IN JIT QUEUE ---------- */

   ```thread_down```：
   1. ```sig_handler```
   2. ```difftimespec```
   3. ```crc16```：
      - 对txpkt进行crc检验
      - [对rxpkt进行crc校验](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/src/loragw_sx1302.c#L1968): 与crc16有本质区别
          - pkt.payload_crc_error为stat值
          - pkt.rx_crc16_value为正确的crc值
   4. ```get_tx_gain_lut_index``` //jit_enqueue前查tx_gain_lut表
   5. ```send_tx_ack```：
      - send acknoledge datagram to server: jit_enqueue正常或相关错误、警告
      - > [The TX_ACK message is sent by a gateway to the network server as an acknowledgement to a received PULL_RESP message](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/LoRa%20gateway%20to%20network%20server%20interface%20definition.pdf)
      - [TTN](https://www.thethingsnetwork.org/docs/gateways/troubleshooting/semtech-udp.html#downlinks-are-not-transmitted-by-the-gateway)

   6. jit: 
   - ```jit_init```：对应THREAD 2：thread_down

   - ```jit_enqueue```：对应THREAD 2：thread_down
  
---
> /* --- THREAD 3: CHECKING PACKETS TO BE SENT FROM JIT QUEUE AND SEND THEM --- */

大部分的处理都在thread_down: jit_enqueue时判断，发射时需要判断的东西很少，最多看是否lgw发射成功

   [```thread_jit```](https://github.com/Lora-net/sx1302_hal/tree/master/packet_forwarder#5-just-in-time-downlink-scheduling)：
   1. ```sig_handler```
   2. ```print_tx_status```
   
   3. jit: 
   - ```jit_peek```：对应THREAD 3：thread_jit

   - ```jit_dequeue```：对应THREAD 3：thread_jit

   - ```jit_queue_is_full/jit_queue_is_empty```：被上述四个函数调用的private functions
      
   4. ``lgw_send``: gateway向node发送txpkt
---
> /* --- THREAD 4: PARSE GPS MESSAGE AND KEEP GATEWAY IN SYNC ----------------- */ 

   ```thread_gps```：
   1. ```gps_process_sync```：更新GPS时间参考time_reference_gps；作用: GPS <-> timestamp TIME REFERENCE
   2. ```gps_process_coords```

---
> /* --- THREAD 5: CHECK TIME REFERENCE AND CALCULATE XTAL CORRECTION --------- */

   ```thread_valid```：
   1. ```sig_handler```
   2. 变量控制
   - TIME REFERENCE：gps_ref_valid；用于判断是否启用TIME REFERENCE
   - XTAL CORRECTION：
     - xtal_correct_ok
     - xtal_correct
---
/* --- THREAD 6: BACKGROUND SPECTRAL SCAN                           --------- */

```thread_spectral_scan```：略

---

### 2 Empirical experiment

```cpp
pi@raspberrypi:~/sx1302_hal/bin $ ./lora_pkt_fwd
*** Packet Forwarder ***
Version: 2.0.1
*** SX1302 HAL library version info ***
Version: 2.0.1;
***
INFO: Little endian host
INFO: found configuration file global_conf.json, parsing it
INFO: global_conf.json does contain a JSON object named SX130x_conf, parsing SX1302 parameters
INFO: com_type SPI, com_path /dev/spidev0.0, lorawan_public 1, clksrc 0, full_duplex 0
INFO: antenna_gain 0 dBi
INFO: Configuring legacy timestamp
INFO: no configuration for SX1261
INFO: Configuring Tx Gain LUT for rf_chain 0 with 16 indexes for sx1250
INFO: radio 0 enabled (type SX1250), center frequency 486600000, RSSI offset -207.000000, tx enabled 1, single input mode 1
INFO: radio 1 enabled (type SX1250), center frequency 487400000, RSSI offset -207.000000, tx enabled 0, single input mode 1
INFO: Lora multi-SF channel 0>  radio 0, IF -300000 Hz, 125 kHz bw, SF 5 to 12
INFO: Lora multi-SF channel 1>  radio 0, IF -100000 Hz, 125 kHz bw, SF 5 to 12
INFO: Lora multi-SF channel 2>  radio 0, IF 100000 Hz, 125 kHz bw, SF 5 to 12
INFO: Lora multi-SF channel 3>  radio 0, IF 300000 Hz, 125 kHz bw, SF 5 to 12
INFO: Lora multi-SF channel 4>  radio 1, IF -300000 Hz, 125 kHz bw, SF 5 to 12
INFO: Lora multi-SF channel 5>  radio 1, IF -100000 Hz, 125 kHz bw, SF 5 to 12
INFO: Lora multi-SF channel 6>  radio 1, IF 100000 Hz, 125 kHz bw, SF 5 to 12
INFO: Lora multi-SF channel 7>  radio 1, IF 300000 Hz, 125 kHz bw, SF 5 to 12
INFO: Lora std channel> radio 1, IF -200000 Hz, 250000 Hz bw, SF 7, Explicit header
INFO: FSK channel> radio 1, IF 300000 Hz, 125000 Hz bw, 50000 bps datarate
INFO: global_conf.json does contain a JSON object named gateway_conf, parsing gateway parameters
INFO: gateway MAC address is configured to 0016C001FF10D3F6
INFO: server hostname or IP address is configured to "localhost"
INFO: upstream port is configured to "1700"
INFO: downstream port is configured to "1700"
INFO: downstream keep-alive interval is configured to 10 seconds
INFO: statistics display interval is configured to 30 seconds
INFO: upstream PUSH_DATA time-out is configured to 100 ms
INFO: packets received with a valid CRC will be forwarded
INFO: packets received with a CRC error will be forwarded
INFO: packets received with no CRC will be forwarded
INFO: Reference latitude is configured to 31.268575 deg
INFO: Reference longitude is configured to 120.746857 deg
INFO: Reference altitude is configured to 100 meters
INFO: fake GPS is enabled
INFO: Beaconing period is configured to 0 seconds
INFO: Beaconing signal will be emitted at 869525000 Hz
INFO: Beaconing datarate is set to SF9
INFO: Beaconing modulation bandwidth is set to 125000Hz
INFO: Beaconing TX power is set to 14dBm
INFO: Beaconing information descriptor is set to 0
INFO: global_conf.json does contain a JSON object named debug_conf, parsing debug parameters
INFO: got 2 debug reference payload
INFO: reference payload ID 0 is 0xCAFE1234
INFO: reference payload ID 1 is 0xCAFE2345
INFO: setting debug log file name to loragw_hal.log
CoreCell reset through GPIO7...
SX1261 reset through GPIO7...
CoreCell power enable through GPIO18...
CoreCell ADC reset through GPIO13...
Opening SPI communication interface
Note: chip version is 0x10 (v1.0)
INFO: Configuring SX1250_0 in single input mode
INFO: Configuring SX1250_1 in single input mode
INFO: using legacy timestamp
INFO: LoRa Service modem: configuring preamble size to 8 symbols
ARB: dual demodulation disabled for all SF
INFO: [main] concentrator started, packet can now be received
INFO: concentrator EUI: 0x0016c001ff10d3f6
```
---

```cpp
INFO: [down] PULL_ACK received in 0 ms
INFO: [down] PULL_ACK received in 0 ms
INFO: [down] PULL_ACK received in 0 ms

INFO: Received pkt from mote: 000BC476 (fcnt=10)

JSON up: {"rxpk":[{"jver":1,"tmst":1355810945,"time":"2021-02-11T04:16:21.000000000Z","tmms":1297052181000,"chan":6,"rfch":1,"freq":487.500000,"mid": 8,"stat":1,"modu":"LORA","datr":"SF7BW125","codr":"4/5","rssis":-5,"lsnr":13.2,"foff":-280,"rssi":-4,"size":18,"data":"QHbECwCACgACivIuFI0HJHIb"}]}
INFO: [up] PUSH_ACK received in 1 ms
INFO: [down] PULL_RESP received  - token[1:238] :)

JSON down: {"txpk":{"imme":false,"rfch":0,"powe":14,"ant":0,"brd":0,"tmst":1356810945,"freq":507.9,"modu":"LORA","datr":"SF7BW125","codr":"4/5","ipol":true,"size":18,"data":"YHbECwCAFwAKRBQXMrsCOBTW"}}

##### 2021-02-11 04:16:46 GMT #####
### [UPSTREAM] ###
# RF packets received by concentrator: 1
# CRC_OK: 100.00%, CRC_FAIL: 0.00%, NO_CRC: 0.00%
# RF packets forwarded: 1 (18 bytes)
# PUSH_DATA datagrams sent: 2 (468 bytes)
# PUSH_DATA acknowledged: 100.00%
### [DOWNSTREAM] ###
# PULL_DATA sent: 3 (100.00% acknowledged)
# PULL_RESP(onse) datagrams received: 1 (194 bytes)
# RF packets sent to concentrator: 1 (18 bytes)
# TX errors: 0
# TX rejected (collision packet): 0.00% (req:6, rej:0)
# TX rejected (collision beacon): 0.00% (req:6, rej:0)
# TX rejected (too late): 0.00% (req:6, rej:0)
# TX rejected (too early): 0.00% (req:6, rej:0)
### SX1302 Status ###
# SX1302 counter (INST): 1381036615
# SX1302 counter (PPS):  0
# BEACON queued: 0
# BEACON sent so far: 0
# BEACON rejected: 0
### [JIT] ###
src/jitqueue.c:440:jit_print_queue(): INFO: [jit] queue is empty
#--------
src/jitqueue.c:440:jit_print_queue(): INFO: [jit] queue is empty
### [GPS] ###
# GPS *FAKE* coordinates: latitude 31.26857, longitude 120.74686, altitude 100 m
ERROR: invalid I2C file descriptor
### Concentrator temperature unknown ###
##### END #####

JSON up: {"stat":{"time":"2021-02-11 04:16:46 GMT","lati":31.26857,"long":120.74686,"alti":100,"rxnb":1,"rxok":1,"rxfw":1,"ackr":100.0,"dwnb":1,"txnb":1,"temp":0.0}}
INFO: [up] PUSH_ACK received in 0 ms
```

---


```cpp
INFO: End of upstream thread

INFO: End of JIT thread

INFO: End of downstream thread
Closing SPI communication interface
INFO: concentrator stopped successfully
CoreCell reset through GPIO7...
SX1261 reset through GPIO7...
CoreCell power enable through GPIO18...
CoreCell ADC reset through GPIO13...
INFO: Exiting packet forwarder program
```

### 3 [PROTOCOL: Basic communication protocol between LoRa gateway and Network Server](https://github.com/Lora-net/sx1302_hal/blob/master/packet_forwarder/PROTOCOL.md)

1. [What is LoRaWAN Specification](https://lora-alliance.org/about-lorawan/):
[[/images/LA_System_0.svg|SSB setup]]

2. **LoRa重传:** / Automatic Repeat Request (ARQ)
   > There is no authentication of the gateway or the server, and the acknowledges are only used for network quality assessment, not to correct UDP datagrams losses (no retries).


#### 3.1 UPstream protocol
1. PUSH_DATA packet：thread_up
2. PUSH_ACK packet：thread_up
   - 发送上行链路不重要的一步：已经注释掉也没有任何问题，不会影响上下行通信

#### 3.2 Downstream protocol
1. PULL_DATA packet：thread_down
   - 接收下行通信必须的一步: [It is assumed that the gateway can be behind a NAT or a firewall stopping any incoming connection. It is assumed that the server has an static IP address (or an address solvable through a DNS service) and is able to receive incoming connections on a specific port.](https://github.com/Lora-net/sx1302_hal/blob/master/packet_forwarder/PROTOCOL.md)；已经通过注释代码确定了
2. PULL_ACK packet：thread_down
   - 与Confirmed message没有一点关系，这个是NS自动发送的
3. PULL_RESP packet：thread_down
   
   [TX](https://github.com/Lora-net/sx1302_hal/tree/master/packet_forwarder#51-concentrator-vs-gps-time-synchronization)
   - Class C：imme (immediately)
   - Class A：tmst (timestamp)
   - Class B：tmms (GPS time -> timestamp)，一般不采用：因为global.config中gps_tty_path与beacon_period的设置
  
   - [libloragw](https://github.com/Lora-net/sx1302_hal/tree/master/libloragw): 
   > In 'timestamp' mode, this is transparent: the modem is started lgw_i_tx_start_delay_us microseconds before the user-set timestamp value is reached, the preamble of the packet start right when the internal timestamp counter reach target value.
   >
   >In 'immediate' mode, the packet is emitted as soon as possible: transferring the packet (and its parameters) from the host to the concentrator takes some time, then there is the lgw_i_tx_start_delay_us, then the packet is emitted.
   >
   >In 'triggered' mode (aka PPS/GPS mode), the packet, typically a beacon, is emitted lgw_i_tx_start_delay_us microsenconds after a rising edge of the trigger signal. Because there is no way to anticipate the triggering event and start the analog circuitry beforehand, that delay must be taken into account in the protocol.

   - 根据数据包类型将其``jit_enqueue``到jit_queue
4. TX_ACK packet：thread_down

5. PROTOCOL补充: 
   - [CSDN](https://blog.csdn.net/m0_38008027/article/details/89086175)
   - [freemote](https://blog.csdn.net/freemote/article/details/111737853)
   - [iotisan](https://blog.csdn.net/iotisan/article/details/102502165)
   - ipol:
     - paper: 
       - Long-Lived LoRa: Prolonging the Lifetime of a LoRa Network
       - Improving Redundancy in LoRaWAN for Mixed-Criticality Scenarios

### 4 补充资料
1. [LoRaWAN Network Server Demonstration: Gateway to Server Interface Definition](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/LoRa%20gateway%20to%20network%20server%20interface%20definition.pdf)
2. [LoRaWAN Network Server Demonstration: Inter-Server interface definition](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Network%20Server/LoRa%20inter-server%20interface%20definition.pdf)
3. [剖析 LoRaWAN Gateway 核心代码](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/%E5%89%96%E6%9E%90%20LoRaWAN%20Gateway%20%E6%A0%B8%E5%BF%83%E4%BB%A3%E7%A0%81%20%E5%AE%8C%E6%95%B4%E7%89%88.pdf)
4. [iotisan](https://blog.csdn.net/iotisan/article/details/72633960)