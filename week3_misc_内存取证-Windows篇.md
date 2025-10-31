# [Misc]内存取证-Windows 篇

这个题完全就是一个初学者的题目，根本上就是想让新生认识认识工具，然后使用一些非常非常常用的命令，以及熟悉一下虚拟机或者 WSL

> 本关考验你内存取证本领，请考生携带好文具（kali 虚拟机和 Volatility2），做好准备，迎接挑战本题的 flag 由多个问题的答案组成，使用下划线"_"将答案各部分连接，就能得到 flag
> 1、恶意进程的外联 `ip:port`
> 2、恶意进程所在的文件夹名称
> 3、用户的主机登录密码
> 4、电脑主机的名称
> 注意：涉及字母的部分统一小写，题目附件包含 flag 的举例，请做题人事先确认

先从题目开始一点点讲解。

虽然说 volatility2 和 volatility3 这两个工具在 windows 也可以使用，但是经过出题人的习惯考虑以及针对本题目可用性的测试，这里还是推荐大家用 Kali 的虚拟机或者安装 WSL 进行解题。

老规矩先贴一下 Kali 虚拟机安装教程（还有 WSL）

[https://blog.csdn.net/m0_74424496/article/details/147426082](https://blog.csdn.net/m0_74424496/article/details/147426082) 这是用镜像一点点安装的版本

[https://blog.csdn.net/m0_71744960/article/details/149971725](https://blog.csdn.net/m0_71744960/article/details/149971725) 这是直接从 kali 那边获取虚拟机的版本，比较简单快速

[https://blog.csdn.net/AIRBUSEX/article/details/147653921](https://blog.csdn.net/AIRBUSEX/article/details/147653921) WSL

[https://github.com/volatilityfoundation/volatility](https://github.com/volatilityfoundation/volatility) Volatility2

[https://github.com/volatilityfoundation/volatility3](https://github.com/volatilityfoundation/volatility3) Volatility3

如果不会安装 python 或者缺少哪些必要的包自行搜索一下都有教程，这里只把重点的几个列出来了

至此我们的工具应当是安装完毕了，接下来开始从 flag 要求的内容开始入手。

# 首先应该要获得 imageinfo

volatility2 的功能在使用之前都必须要先获得我们题目附件的系统版本，这也是 volatility2 最基础的一个操作

常用命令 [https://blog.csdn.net/Y525698136/article/details/135368107](https://blog.csdn.net/Y525698136/article/details/135368107)

为了方便，直接把 hellohacker.raw 和 vol.py 放在同一路径下，然后使用

```shell
python2 vol.py -f hellohacker.raw imageinfo
```

会先出现这样的提示

![](static/QkJBbGAW6oeCDpxrp9xcjMhsn3f.png)

然后我们稍等片刻，就可以得到“可能的”系统版本

![](static/G2OybqdDjonVlnxgEjYco79Tn9f.png)

怎么判断是哪个呢？不用判断，一般都是用第一个，不行就都试试就好了。我们直接用第一个进行尝试

# 恶意进程的外联 `ip:port`

这里就是在引导我们进行一个常规的排查。侵入者会利用一些恶意的进程与外部建立连接，以长期监视目标机器，这里我们只需要使用一个很基础的命令就能查看当前状态下各进程的网络连接状况

```shell
python2 vol.py -f hellohacker.raw --profile=Win7SP1x64 netscan
```

netscan，显示内存镜像被 dump 时仍在运行的所有进程的 偏移地址 协议 本地地址 外部地址 连接状态 pid 创建连接的进程 进程创建时间

我们要查看可能是恶意进程的外联 `ip:port`

一般来说，我们优先去关注连接状态为 ESTABLISHED 的进程，这些都是正在与外部进行连接的进程，当然有外联恶意进程的嫌疑。然后我们还要结合其是否有外联 ip，以及其进程名称来判断。有时候，查看 owner 也是一个很好的判断方式。

在这题中，上述的几种判断方式都可以单独起到作用，因为进程的情况没有那么复杂。

```shell
Volatility Foundation Volatility Framework 2.6
Offset(P)          Proto    Local Address                  Foreign Address      State            Pid      Owner          Created
0x7d540940         UDPv4    0.0.0.0:0                      *:*                                   912      svchost.exe    2025-09-30 11:32:55 UTC+0000
0x7d540940         UDPv6    :::0                           *:*                                   912      svchost.exe    2025-09-30 11:32:55 UTC+0000
0x7d727010         UDPv4    192.168.20.131:137             *:*                                   4        System         2025-09-30 11:27:57 UTC+0000
0x7d75f010         UDPv4    0.0.0.0:5355                   *:*                                   1032     svchost.exe    2025-09-30 11:28:00 UTC+0000
0x7d75f010         UDPv6    :::5355                        *:*                                   1032     svchost.exe    2025-09-30 11:28:00 UTC+0000
0x7d7ce4f0         UDPv4    0.0.0.0:3702                   *:*                                   1304     svchost.exe    2025-09-30 11:28:21 UTC+0000
0x7d7ce4f0         UDPv6    :::3702                        *:*                                   1304     svchost.exe    2025-09-30 11:28:21 UTC+0000
0x7d752010         TCPv4    -:0                            216.182.100.3:0      CLOSED           2        `
?????`?????? 
0x7da00590         UDPv4    0.0.0.0:53581                  *:*                                   1304     svchost.exe    2025-09-30 11:27:54 UTC+0000
0x7da00590         UDPv6    :::53581                       *:*                                   1304     svchost.exe    2025-09-30 11:27:54 UTC+0000
0x7da00ec0         UDPv4    0.0.0.0:53580                  *:*                                   1304     svchost.exe    2025-09-30 11:27:54 UTC+0000
0x7de9e850         UDPv4    0.0.0.0:3702                   *:*                                   1304     svchost.exe    2025-09-30 11:28:21 UTC+0000
0x7de9e850         UDPv6    :::3702                        *:*                                   1304     svchost.exe    2025-09-30 11:28:21 UTC+0000
0x7defb180         UDPv4    0.0.0.0:3702                   *:*                                   1304     svchost.exe    2025-09-30 11:28:21 UTC+0000
0x7df01750         UDPv4    0.0.0.0:5355                   *:*                                   1032     svchost.exe    2025-09-30 11:28:00 UTC+0000
0x7df0a530         UDPv4    0.0.0.0:0                      *:*                                   1032     svchost.exe    2025-09-30 11:27:57 UTC+0000
0x7df0a530         UDPv6    :::0                           *:*                                   1032     svchost.exe    2025-09-30 11:27:57 UTC+0000
0x7df173e0         UDPv4    192.168.20.131:138             *:*                                   4        System         2025-09-30 11:27:57 UTC+0000
0x7da12ef0         TCPv4    0.0.0.0:49155                  0.0.0.0:0            LISTENING        468      services.exe   
0x7da21ca0         TCPv4    0.0.0.0:49155                  0.0.0.0:0            LISTENING        468      services.exe   
0x7da21ca0         TCPv6    :::49155                       :::0                 LISTENING        468      services.exe   
0x7ddb7730         TCPv4    0.0.0.0:5357                   0.0.0.0:0            LISTENING        4        System         
0x7ddb7730         TCPv6    :::5357                        :::0                 LISTENING        4        System         
0x7de1c5d0         TCPv4    0.0.0.0:49156                  0.0.0.0:0            LISTENING        508      lsass.exe      
0x7de1c5d0         TCPv6    :::49156                       :::0                 LISTENING        508      lsass.exe      
0x7de81630         TCPv4    0.0.0.0:49156                  0.0.0.0:0            LISTENING        508      lsass.exe      
0x7dee54a0         TCPv4    192.168.20.131:139             0.0.0.0:0            LISTENING        4        System         
0x7df1ec70         TCPv4    0.0.0.0:49154                  0.0.0.0:0            LISTENING        912      svchost.exe    
0x7df27660         TCPv4    0.0.0.0:49154                  0.0.0.0:0            LISTENING        912      svchost.exe    
0x7df27660         TCPv6    :::49154                       :::0                 LISTENING        912      svchost.exe    
0x7e1680c0         TCPv4    0.0.0.0:135                    0.0.0.0:0            LISTENING        728      svchost.exe    
0x7e16e7b0         TCPv4    0.0.0.0:135                    0.0.0.0:0            LISTENING        728      svchost.exe    
0x7e16e7b0         TCPv6    :::135                         :::0                 LISTENING        728      svchost.exe    
0x7e174c20         TCPv4    0.0.0.0:49152                  0.0.0.0:0            LISTENING        404      wininit.exe    
0x7e17e980         TCPv4    0.0.0.0:49152                  0.0.0.0:0            LISTENING        404      wininit.exe    
0x7e17e980         TCPv6    :::49152                       :::0                 LISTENING        404      wininit.exe    
0x7e1a32e0         TCPv4    0.0.0.0:49153                  0.0.0.0:0            LISTENING        776      svchost.exe    
0x7e1a5210         TCPv4    0.0.0.0:49153                  0.0.0.0:0            LISTENING        776      svchost.exe    
0x7e1a5210         TCPv6    :::49153                       :::0                 LISTENING        776      svchost.exe    
0x7e0707f0         TCPv6    -:0                            a856:7e03:80fa:ffff:a856:7e03:80fa:ffff:0 CLOSED           1032     svchost.exe    
0x7e1698d0         TCPv4    -:0                            8.235.100.3:0        CLOSED           1        =U????       
0x7ef8bbf0         TCPv4    0.0.0.0:445                    0.0.0.0:0            LISTENING        4        System         
0x7ef8bbf0         TCPv6    :::445                         :::0                 LISTENING        4        System         
0x7fe07560         UDPv4    0.0.0.0:3702                   *:*                                   1304     svchost.exe    2025-09-30 11:28:21 UTC+0000
0x7fd69ac0         TCPv4    192.168.20.131:49158           125.216.248.74:11451 ESTABLISHED      2864     svchost.exe
```

可以看到，本题中连接状态为 ESTABLISHED 的只有一个进程，有点太刻意了。另外我们继续结合其他信息判断。外联地址有非本地连接的只有两个，而且很显然一个是 CLOSED 的状态，那么恶意进程非常大概率是我们最后一行这个进程。然后再看进程名称 svchost.exe，这是系统非常常见的一个应用，但是为什么会有外联地址？那当然很可疑了啊。到这里基本是可以锁定目标了

# 恶意进程所在的文件夹名称

我们可以看到，在上一题连接状态的信息中还有一项 pid，进程 id。这个信息可以帮助我们找到这个进程所在的位置，以及与其相关的其他进程。当然我们这题只要找到进程的位置就好了

我们进行文件的扫描，然后结合我们知道恶意进程的名称可能是 svchost.exe，来进行特定的查找

```shell
python2 vol.py -f hellohacker.raw --profile=Win7SP1x64 filescan | grep "svchost"
```

![](static/DgQEbhzlaosUx4x1l5wcWUsinug.png)

很显然的事情，svchost 这种可执行文件不应该存在于 Temp 这种路径里，这里的文件都是可以删掉的临时文件，事实上 temp 这个目录也经常是被放入恶意文件的地方。那就可以锁定文件目录名称为 temp

# 用户的主机登录密码

这里就涉及到 volatility2 中两种获得密码的办法：lasdump 和 hashdump。lsadump 可以直接得到明文密码，但是很多时候没法使用。而 hashdump 顾名思义就是能得到密码的 hash 值。

我们使用

```shell
python2 vol.py -f hellohacker.raw --profile=Win7SP1x64 lsadump
```

![](static/FWGKbWpAOoR64yxrPLGcuE5Knsd.png)

很遗憾，并不可以，那只能使用 hashdump 了

```shell
python2 vol.py -f hellohacker.raw --profile=Win7SP1x64 hashdump
```

```shell
Administrator:500:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
JustAGuestAwA:1000:aad3b435b51404eeaad3b435b51404ee:3008c87294511142799dca1191e69a0f:::
```

这个也是太刻意了，哪个是恶意用户都不用说了，然后我们注意一下，前面这一串 aad 什么的 hash 是一串空的字符，不用傻傻的去爆破他，第二段的才是我们需要的密码（31d 这个也是空的 NTLMhash）

```shell
3008c87294511142799dca1191e69a0f
```

因为我设置的是一个非常简单的密码，直接在这个网站都能破开 NTLM

[https://crackstation.net/](https://crackstation.net/)

密码是 admin123

但是还是要教会大家使用 hashcat，而不是跑去这些网站或者 cmd5，小心线下没得联网

[https://github.com/hashcat/hashcat](https://github.com/hashcat/hashcat)

下载 latest release 之后解压食用。

hashcat 可以进行限定位数限定字符范围的掩码爆破，也可以进行暴力破解，也可以进行字典破解

使用

```shell
hashcat.exe --help
```

可以让你看到一些举例以及具体的应用方式。要学会自己看 help 内容，不要因为是一堆英文就不看了。

```shell
Attack-          | Hash- |
  Mode             | Type  | Example command
 ==================+=======+==================================================================
  Wordlist         | $P$   | hashcat -a 0 -m 400 example400.hash example.dict
  Wordlist + Rules | MD5   | hashcat -a 0 -m 0 example0.hash example.dict -r rules/best64.rule
  Brute-Force      | MD5   | hashcat -a 3 -m 0 example0.hash ?a?a?a?a?a?a
  Combinator       | MD5   | hashcat -a 1 -m 0 example0.hash example.dict example.dict
  Association      | $1$   | hashcat -a 9 -m 500 example500.hash 1word.dict -r rules/best64.rule
```

这里也给出了一些例子了，当然我们啥都不知道的时候就得使用 brute-force 了

我们先确认 brute-force 的各参数含义

```shell
hashcat -a 3 -m 0 example0.hash ?a?a?a?a?a?a
```

-a 是指定爆破的类型，3 是暴力破解，其他的可以看 help。-m 是指定 hash 的类型，如果不知道就用 0，会自动去尝试不同类型，当然会减慢时间。然后就是指定 hash 文件，或者我们直接粘贴 hash 字符。最后的?a?a 是掩码，暴力的话就可以不填

为了加快我们的爆破，我们一般需要知道 hash 的类型，然后指定 hashmode。hashmode 可以在 help 中看到

```shell
- [ Hash Modes ] -

  please use -hh to show all supported Hash Modes
```

使用-hh 而不是--help，有点长，会卡一会

然后我们查一下 windows 的用户密码是什么类型的 hash

![](static/ETDKby1IuomMfCxHfNzcS6VYnCe.png)

ai 都告诉你了，我们 win7sp1x64 很显然是高于 win2000 的，所以就是 NTLM hash

NTLMhash 在 hashcat 指定的 mode 为 1000

所以我们的命令为

```shell
hashcat.exe -a 3 -m 1000 3008c87294511142799dca1191e69a0f
```

![](static/YtBDbMnICo75TexE2t9cX2kqntb.png)

可以看到，status 很快就是 cracked 了，非常的快速，就十几秒的时间

所以密码就是 admin123

# 电脑主机的名称

这里就要查看注册表中的内容，我们先用 hivelist 确定该注册表的虚拟地址

```shell
python2 vol.py -f hellohacker.raw --profile=Win7SP1x64 hivelist
```

```shell
0xfffff8a001be2010 0x000000005e82d010 \??\C:\Users\JustAGuestAwA\AppData\Local\Microsoft\Windows\UsrClass.dat
0xfffff8a00000f010 0x000000002c4c1010 [no name]
0xfffff8a000024010 0x000000002c5cc010 \REGISTRY\MACHINE\SYSTEM
0xfffff8a000053010 0x000000002c3fb010 \REGISTRY\MACHINE\HARDWARE
0xfffff8a0000f5010 0x000000001a12e010 \SystemRoot\System32\Config\DEFAULT
0xfffff8a000745010 0x000000001a451010 \Device\HarddiskVolume1\Boot\BCD
0xfffff8a0007c3010 0x000000001a673010 \SystemRoot\System32\Config\SOFTWARE
0xfffff8a000d26010 0x0000000011ecd010 \REGISTRY\MACHINE\SECURITY
0xfffff8a000d47010 0x0000000018d67010 \SystemRoot\System32\Config\SAM
0xfffff8a000e38010 0x0000000017f84010 \??\C:\Windows\ServiceProfiles\NetworkService\NTUSER.DAT
0xfffff8a000ec8010 0x00000000111d5010 \??\C:\Windows\ServiceProfiles\LocalService\NTUSER.DAT
0xfffff8a00199e410 0x000000006fd66410 \??\C:\Users\JustAGuestAwA\ntuser.dat
```

前面的是 virtual address，所以我们查看 registry/machine/system 下的键名，-o 是指定偏移，printket 查看键名

```shell
python2 vol.py -f hellohacker.raw --profile=Win7SP1x64 -o 0xfffff8a000024010 printkey
```

```shell
Subkeys:
  (S) ControlSet001
  (S) ControlSet002
  (S) MountedDevices
  (S) RNG
  (S) Select
  (S) Setup
  (S) Software
  (S) WPA
  (V) CurrentControlSet
```

然后进一步查看 ControlSet001

```shell
python2 vol.py -f hellohacker.raw --profile=Win7SP1x64 -o 0xfffff8a000024010 printkey -K "ControlSet001"
```

接下来我们循着这个路径去查找

ControlSet001\Control\ComputerName\ComputerName

```shell
python2 vol.py -f hellohacker.raw --profile=Win7SP1x64 -o 0xfffff8a000024010 printkey -K "ControlSet001\Control\ComputerName\ComputerName"
```

就能找到主机用户名了

```shell
Registry: \REGISTRY\MACHINE\SYSTEM
Key name: ComputerName (S)
Last updated: 2025-09-30 09:17:16 UTC+0000

Subkeys:

Values:
REG_SZ                        : (S) mnmsrvc
REG_SZ        ComputerName    : (S) ARISAMIK
```

根据题目要求，全小写，arisamik

所以我们最后的 flag 就是

flag{125.216.248.74:11451_temp_admin123_arisamik}

# 结语

这是一个非常基础的内存取证，实际上的题目远比这个复杂。当然也不是出题人不想出的复杂，是出题人有点弱寄了，生不出来，只能搞这些低脂东西给大家。希望各位能够通过这个题目，配置好需要的环境，了解一些最基础的操作，培养好信息搜索的思维，取证如喝水。

另外，用 lovelymem 这题完全是可以一把梭的，，，平常取证我也是都在用这个，还是推荐给大伙

[https://github.com/Tokeii0/LovelyMem](https://github.com/Tokeii0/LovelyMem)

这位大佬的很多工具都是很不错的，都可以探索一下。虽然工具的 Luxe 版本需要付费，但是开源版本也是完全足够使用了。觉得自己未来仍然会深耕这个领域的话可以考虑购买 luxe，反正出题人是不买了（QWQ）
