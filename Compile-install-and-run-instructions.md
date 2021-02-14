### 1 [Github](https://github.com/Lora-net/sx1302_hal#4-compile-install-and-run-instructions)
#### 1.1 本地主机
私钥已经在Github连接时生成过了

#### 1.2 树莓派
``ssh-copy-id -i ~/.ssh/id_rsa.pub pi@树莓派IP地址``

#### 1.3 Termius
[Zhihu](termius使用ssh教程 【XShell的神器Termius】 - MacW教程的文章 - 知乎
https://zhuanlan.zhihu.com/p/105025848): 直接导入id_rsa无后缀文件


### 2 执行方法

1. 卖家给的[攻略](https://www.cnblogs.com/answerinthewind/p/13154904.html)：

- 执行``make clean all``，调用所有helper program的make clean，即Clean and compile everything

- 执行``make install``，调用所有helper program的make install，把可执行程序都```scp```到gw1302s/bin中

- 不执行``make install_conf``，[无法将自定义的配置文件scp到bin中](https://github.com/Lora-net/sx1302_hal/blob/master/packet_forwarder/Makefile#L62)，直接自己手动复制就行

2. 注意: 代码修改无需重刷系统