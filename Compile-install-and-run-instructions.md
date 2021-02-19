### 1 总览
#### 1.1 [Github](https://github.com/Lora-net/sx1302_hal#4-compile-install-and-run-instructions)
#### 1.2 Hardware
1. 各种reference design
2. [Rejee](https://github.com/wong-hao/LoRa-Wiki/blob/main/LoRaWAN%20documents/Gateway/M-GW1302S%20%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C(2)(1)(1).pdf)
### 2 一次性操作
#### 2.1 本地主机
私钥已经在Github连接时生成过了

#### 2.2 树莓派
1. ``ssh-copy-id -i ~/.ssh/id_rsa.pub pi@树莓派IP地址``，接下来可以在任意终端中执行``ssh pi@树莓派IP地址``登录；``exit``退出
2. 执行
   ```cpp
    pi@raspberrypi:~ $ ssh-keygen -t rsa
    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/pi/.ssh/id_rsa): 
    Enter passphrase (empty for no passphrase): 
    Enter same passphrase again: 
    Your identification has been saved in /home/pi/.ssh/id_rsa.
    Your public key has been saved in /home/pi/.ssh/id_rsa.pub.
    The key fingerprint is:
    SHA256:ebYVMAXSaZ7R8ggTWlulbfFtg29e4Pejuj2oY2xE9/M pi@raspberrypi
    The key's randomart image is:
    +---[RSA 2048]----+
    |        +o=*+    |
    |       oo+*=.o.. |
    |      . .=.*+.o.o|
    |         o+o.o.o.|
    |        S + o .oo|
    |         + o oo.o|
    |        o . . oo.|
    |         = ....E.|
    |        o.oooo.  |
    +----[SHA256]-----+
    ```
    ```cpp
    pi@raspberrypi:~ $ ssh-copy-id -i ~/.ssh/id_rsa.pub pi@localhost
    /usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/pi/.ssh/id_rsa.pub"
    /usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
    /usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
    pi@localhost's password: 

    Number of key(s) added: 1

    Now try logging into the machine, with:   "ssh 'pi@localhost'"
    and check to make sure that only the key(s) you wanted were added.
    ```
    接下来执行都不需要输入密码了
#### 2.3 Termius
[Zhihu](https://zhuanlan.zhihu.com/p/105025848): 直接导入id_rsa无后缀文件


### 3 可重复操作

1. 卖家给的[攻略](https://www.cnblogs.com/answerinthewind/p/13154904.html)
2. [makefile](https://github.com/Lora-net/sx1302_hal/blob/master/Makefile):

- 执行``make clean all``，调用子文件夹的makefile里的make clean，即Clean and compile everything

- 执行``make install``，调用子文件夹的makefile里make install，把可执行程序都```scp```到gw1302s/bin中

- 不执行``make install_conf``，[无法将自定义的配置文件scp到bin中](https://github.com/Lora-net/sx1302_hal/blob/master/packet_forwarder/Makefile#L62)，直接自己手动复制就行

2. 注意: 代码修改无需重刷系统