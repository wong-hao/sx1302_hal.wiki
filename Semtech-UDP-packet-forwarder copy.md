## 6 Helper program
### 6.1 [Downlink server](https://github.com/Lora-net/sx1302_hal/tree/master/util_net_downlink)
1. input:
   - 启动UDP forwarded: server_address: localhost
   - ./net_downlink -P 1700 -l log.csv
2. log.csv:
```cpp
tmst,ftime,chan,rfch,freq,mid,stat,modu,datr,bw,codr,rssic,rssis,lsnr,size,data
37925137,,5,1,476.400000,1,1,LORA,12,125,4/5,-75.0,-77.0,0.0,20,410c2050130023002300a1b2c3d4e5a1b2c3d4e5
42909556,,5,1,476.400000,1,1,LORA,12,125,4/5,-75.0,-77.0,0.0,20,410c2050130024002400a1b2c3d4e5a1b2c3d4e5
57911473,,5,1,476.400000,0,1,LORA,12,125,4/5,-75.0,-77.0,-0.2,20,410c2050130027002700a1b2c3d4e5a1b2c3d4e5
62919576,,5,1,476.400000,0,1,LORA,12,125,4/5,-75.0,-77.0,0.0,20,410c2050130028002800a1b2c3d4e5a1b2c3d4e5
```

3. 作用:
   相当于LoRaWAN里的Network Server

# 7 问题
- [ ] DEPENDANCIES相关的函数定义及实现



