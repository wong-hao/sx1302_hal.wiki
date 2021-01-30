### 1 [Downlink server](https://github.com/Lora-net/sx1302_hal/tree/master/util_net_downlink)
1. input:
   - 启动UDP forwarded: server_address: **localhost**
   - ```cpp 
      pi@raspberrypi:~/sx1302_hal/bin $ ./net_downlink -P 1700 -l log.csv
      +++ Start of network uplink logger (30ms delay) +++
      INFO: util_net_downlink listening on port 1700

      INFO: End of downstream thread for RF 0

      INFO: End of downstream thread for RF1
      -> pkt in , host 127.0.0.1 (port 41453), 242 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 41453), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 36834), 12 bytes, PULL_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PULL_ACK for host 127.0.0.1 (port 36834), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 41453), 242 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 41453), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 36834), 12 bytes, PULL_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PULL_ACK for host 127.0.0.1 (port 36834), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 41453), 243 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 41453), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 41453), 167 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 41453), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 36834), 12 bytes, PULL_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PULL_ACK for host 127.0.0.1 (port 36834), 4 bytes sent for ACK
      -> pkt in , host 127.0.0.1 (port 41453), 242 bytes, PUSH_DATA from gateway 0x0016C001FF10D3F6
      <-  pkt out, PUSH_ACK for host 127.0.0.1 (port 41453), 4 bytes sent for ACK
      ^CERROR: recvfrom returned Interrupted system call 
      INFO: Exiting uplink logger
      ```



2. log.csv:
```cpp
tmst,ftime,chan,rfch,freq,mid,stat,modu,datr,bw,codr,rssic,rssis,lsnr,size,data
37925137,,5,1,476.400000,1,1,LORA,12,125,4/5,-75.0,-77.0,0.0,20,410c2050130023002300a1b2c3d4e5a1b2c3d4e5
42909556,,5,1,476.400000,1,1,LORA,12,125,4/5,-75.0,-77.0,0.0,20,410c2050130024002400a1b2c3d4e5a1b2c3d4e5
57911473,,5,1,476.400000,0,1,LORA,12,125,4/5,-75.0,-77.0,-0.2,20,410c2050130027002700a1b2c3d4e5a1b2c3d4e5
62919576,,5,1,476.400000,0,1,LORA,12,125,4/5,-75.0,-77.0,0.0,20,410c2050130028002800a1b2c3d4e5a1b2c3d4e5
```

3. 作用:
   - 相当于LoRaWAN里的Network Server
   - [util_net_downlink](https://github.com/Lora-net/sx1302_hal/tree/master/util_net_downlink) (sx1302) = [util_sink](https://github.com/Lora-net/packet_forwarder/tree/master/util_sink) + [util_ack](https://github.com/Lora-net/packet_forwarder/tree/master/util_ack) + [util_tx_test](https://github.com/Lora-net/packet_forwarder/tree/master/util_tx_test) (sx1301)

### 2 问题
- [ ] DEPENDANCIES相关的函数定义及实现



