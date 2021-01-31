### 1 [Downlink server](https://github.com/Lora-net/sx1302_hal/tree/master/util_net_downlink)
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
tmst,ftime,time,chan,rfch,freq,mid,stat,modu,datr,bw,codr,rssic,rssis,lsnr,size,PHYPayload,data
45205629,,2021-01-31T06:58:29.000000000Z,5,1,476.400000,1,1,LORA,12,125,4/5,-67.0,-69.0,2.5,24,410c2050130001000100a1b2c3d4e5a1a2a3a4a5a6a7a8a9,QQwgUBMAAQABAKGyw9TloaKjpKWmp6ip
65191203,,2021-01-31T06:58:49.000000000Z,7,1,476.800000,0,-1,LORA,12,125,4/5,-44.0,-52.0,-8.8,24,410c205019a56a83c31829be9b84f7e1a7a3a4ecc6a168f3,QQwgUBmlaoPDGCm+m4T34aejpOzGoWjz
95201635,,2021-01-31T06:59:19.000000000Z,5,1,476.400000,2,1,LORA,12,125,4/5,-73.0,-74.0,2.2,24,410c2050130006000600a1b2c3d4e5a1a2a3a4a5a6a7a8a9,QQwgUBMABgAGAKGyw9TloaKjpKWmp6ip



```

3. 作用:
   - 相当于LoRaWAN里的Gateway-bridge
   - [util_net_downlink](https://github.com/Lora-net/sx1302_hal/tree/master/util_net_downlink) (sx1302) = [util_sink](https://github.com/Lora-net/packet_forwarder/tree/master/util_sink) + [util_ack](https://github.com/Lora-net/packet_forwarder/tree/master/util_ack) + [util_tx_test](https://github.com/Lora-net/packet_forwarder/tree/master/util_tx_test) (sx1301)

### 2 问题
- [ ] DEPENDANCIES相关的函数定义及实现



