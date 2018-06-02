Entware-ng 是一个适用于嵌入式系统的软件包库，使用 opkg 包管理系统进行管理，现在在官方的源上已经有超过 2000 个软件包了，可以说是非常的丰富

官方地址：[Entware-ng](http://entware.net/)

# U盘、硬盘格式化（可选）

我们的设备本身的储存较少，而且如果哪天崩了，数据还有找不回的风险，所以我们一般把软件包和程序安装到 U盘之类的外置设备上，所以需要对它进行格式化，NTFS 格式我个人不推荐使用

[如何在路由器上格式化 U 盘为 ext4](https://github.com/xzhih/ONMP/wiki/如何在路由器上格式化-U-盘为-ext4)

# U盘挂载

## 1. 新建 opt 文件夹

在U盘（建议先格式化为 ext4 格式）根目录新建一个 opt 文件夹，插到路由器；或者在路由器上格式化并拔插U盘，命令行新建 opt 文件夹

Padavan 固件可以在插入磁盘的时候自动识别文件系统并挂载，所以说是相当方便了

## 2. 开启 Entware

![在Padavan上使用entware.jpg](https://i.loli.net/2018/06/02/5b1201f4b7ff9.jpg)

## 3. 重启路由器

开机的时候会自动安装 opt

## 4. 查看是否成功挂载 /opt

进入 shell，输入 `df -h`，看到 `/opt` 挂载了就对了

![查看是否成功挂载.jpg](https://i.loli.net/2018/06/02/5b1201f3d5eae.jpg)

如果 opt 没挂载，说明没安装上，则可以进 shell 输入 `opkg.sh` 回车

如果使用固件自带脚本出现错误，可以尝试使用以下脚本

```
$ wget -O - http://bin.entware.net/mipselsf-k3.4/installer/generic.sh | /bin/sh
```
