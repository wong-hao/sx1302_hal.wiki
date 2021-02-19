### 1 [Helper programs](https://github.com/Lora-net/sx1302_hal#2-helper-programs)

#### 1.1 [Downlink server](https://github.com/wong-hao/sx1302_hal/tree/master/util_net_downlink)
1. input:
   - 启动UDP forwarded: server_address: **localhost**
   - ```cpp 
      pi@raspberrypi:~/sx1302_hal/bin $ ./net_downlink -P 1700 -A 47.110.36.225 -l log.csv
      +++ Start of network uplink logger (30ms delay) +++
      INFO: socket 3 opened for upstream traffic, host: 47.110.36.225, port: 1700
      INFO: util_net_downlink listening on port 1700

      INFO: End of downstream thread for RF 0

      INFO: End of downstream thread for RF1
      -> pkt in , host 127.0.0.1 (port 37691), 12 bytes, PULL_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PULL_ACK for host 127.0.0.1 (port 37691), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 37691), 12 bytes, PULL_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PULL_ACK for host 127.0.0.1 (port 37691), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 42771), 286 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 42771), FORWARD PUSH_DATA to 47.110.36.225 (port 1700), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 42771), 167 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 42771), FORWARD PUSH_DATA to 47.110.36.225 (port 1700), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 37691), 12 bytes, PULL_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PULL_ACK for host 127.0.0.1 (port 37691), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 37691), 12 bytes, PULL_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PULL_ACK for host 127.0.0.1 (port 37691), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 42771), 286 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 42771), FORWARD PUSH_DATA to 47.110.36.225 (port 1700), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 37691), 12 bytes, PULL_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PULL_ACK for host 127.0.0.1 (port 37691), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 42771), 286 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 42771), FORWARD PUSH_DATA to 47.110.36.225 (port 1700), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 42771), 168 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 42771), FORWARD PUSH_DATA to 47.110.36.225 (port 1700), 4 bytes sent for ACK
      ```



2. log.csv:
```cpp

tmst,ftime,time,tmms,chan,rfch,freq,mid,stat,modu,datr,bw,codr,rssic,rssis,lsnr,size,data,PHYPayload
21762225,,2021-02-11T15:43:12.000000000Z,1297093392000,4,1,487.100000,9,1,LORA,7,125,4/5,-61.0,-66.0,-7.2,18,QHbECwCAAAACG3rABSmarECY,4076c40b00800000021b7ac005299aac4098
21762336,,2021-02-11T15:43:12.000000000Z,1297093392000,2,0,486.700000,8,1,LORA,7,125,4/5,-3.0,-3.0,13.2,18,QHbECwCAAAACG3rABSmarECY,4076c40b00800000021b7ac005299aac4098
25618541,,2021-02-11T15:43:15.000000000Z,1297093395000,7,1,487.700000,8,1,LORA,7,125,4/5,-5.0,-5.0,12.8,18

```

3. 作用:
   - 与LoRaWAN里的Gateway-bridge作用相似/冲突:
     - Gateway-bridge配置文件中使用了``udp_bind = "0.0.0.0:1700"``
     - 故只有Gateway-bridge安装在云端而非网关上时可以共用
   - [util_net_downlink](https://github.com/Lora-net/sx1302_hal/tree/master/util_net_downlink) (sx1302) = [util_sink](https://github.com/Lora-net/packet_forwarder/tree/master/util_sink) + [util_ack](https://github.com/Lora-net/packet_forwarder/tree/master/util_ack) + [util_tx_test](https://github.com/Lora-net/packet_forwarder/tree/master/util_tx_test) (sx1301)

### 2 [Helper scripts](https://github.com/Lora-net/sx1302_hal#2-helper-programs)

#### 2.1 [tools](https://github.com/Lora-net/sx1302_hal/tree/master/tools)
1. [reset_lgw.sh](https://github.com/Lora-net/sx1302_hal/tree/master/tools/reset_lgw.sh)
   - tools中只有[reset_lgw.sh](https://github.com/Lora-net/sx1302_hal/blob/master/libloragw/Makefile#L53)被使用到
2. [payload_tools](https://github.com/Lora-net/sx1302_hal/blob/master/tools/payload_tools/):
   - [Makefile](https://github.com/Lora-net/sx1302_hal/blob/master/tools/payload_tools/Makefile)甚至都[没有被调用过](https://github.com/Lora-net/sx1302_hal/blob/master/Makefile)
3. [systemd](https://github.com/Lora-net/sx1302_hal/tree/master/tools/systemd)
   - 与在bin文件夹中执行lora_pkt_fwd可执行文件最大的区别: 
     - 保存所有日志到文件中
     - 退出host后仍继续记录，而实时执行文件则看不到