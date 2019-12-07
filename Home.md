# Nokia N1 B19 ROOT 教程

​																					*By sukanka*

---

**Note: ROOT 教程对A5CNB19 无效,执行步骤之后没有 ROOT.** 只能使用 ivoyroot 的方法获取临时root. 参见 [这里](https://github.com/jemyzhang/iovyroot/tree/nokia-n1) .也有其他方法ROOT, 参见百度贴吧.
## 文件下载

所有文件可从 链接: https://pan.baidu.com/s/1KTmXyjIgBHd0AY3X7YTpXw 提取码: 2333 下载到, 该连接比本文多两个大文件.

| 文件               | 说明         |
| ------------------ | ------------ |
| A5CNB19_update.zip | A5CNB19 固件 |
| A5FMB19_update.zip | A5FMB19 固件 |



## 文件说明

| 文件                        | 说明                         |
| --------------------------- | ---------------------------- |
| boot-cnb19.img              | A5CNB19 固件的 boot 文件     |
| boot-fmb19.img              | A5FMB19 固件的 boot 文件     |
| n1_twrp3.0_rec.img          | 网友编译的 3.0 的 twrp, 英文 |
| recovery-cnb19.img          | A5CNB19 固件的 recovery 文件 |
| recovery-fmb19.img          | A5FMB19 固件的 recovery 文件 |
| twrp2.8.7.1-nokia-n1.img    | 网友编译的 2.8 的 twrp, 英文 |
| twrp2.8.7.1-nokia-n1-zh.img | 网友编译的 2.8 的 twrp, 中文 |



## 基本步骤

如果你没有安装 Adb/Fastboot 驱动， 请看[安装Adb/Fastboot驱动](https://github.com/sukanka/NokiaN1Root/wiki/%E5%AE%89%E8%A3%85-Adb-Fastboot-%E9%A9%B1%E5%8A%A8)，下面是基本步骤

1. 进入bootloader, 解锁
2. 将你需要的ROM 的recovery 刷入 boot 分区, 正常重启, 进入recovery 分区,使用sideload 刷入需要的ROM.
3. 重启
4. 将 [Magisk](https://github.com/topjohnwu/Magisk/releases/latest), 对应的boot.img文件以及twrp_rec 复制到N1.
5. 重启到bootloader
6. 将twrp_rec 刷入 boot 分区
7. 在twrp 中刷入boot.img 到boot分区, 再刷入 Magisk.
8. 重启, 完毕!

## 详细步骤(以刷A5CNB19为例)

我想从 A5FMB19 刷到 A5CNB19 并且我已经解锁了,如果你没有解锁, 你需要先将N1连接到电脑,然后打开 Powershell (或者Cmd), 输入以下命令来重启到 bootloader. 

```
adb reboot bootloader
```
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207212424.jpg)

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222702.png)

由于我的已经解锁,因此显示 `DEVICE STATE - unlocked. 如果你的显示 locked, 你需要先输入 

```
fastboot oem unlock
```

注意解锁会失去所有数据! 根据 @ithaibo 的[评论](https://github.com/sukanka/NokiaN1Root/issues/1#issuecomment-504268980) 建议使用再清除一次数据,即可正常开机.
```
fastboot -w
```

然后将  recovery 刷入到 boot 分区, 提示, 可直接将 recovery 拖到 powershell 中 

```
fastboot flash  boot recovery-cnb19.img
```

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222734.png)

然后按电源键启动, 看到 Start 界面再次按电源键开机, 然后看到倒地的机器人, 同时按一下电源键和音量加。看到这个界面，**按音量下键选择第二项 apply update from ADB， 然后按音量上确认**

在电脑端输入
```
adb sideload A5CNB19_update.zip
```
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222800.png)

等到 100% 就会自己重启，就好了。完成了是这样的:
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222822.png)

然后重启到系统，把其他东西(boot, Magisk, twrp_rec) 复制到 N1，我把这些都复制过去了。
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207212954.png)

然后重启到 bootloader， 在命令行输入以下命令来刷入 twrp_rec, **其中 rec 可以直接从文件管理器拖进去.**
```
fastboot flash  boot n1_twrp3.0_rec.img
```
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222959.png)
然后重启， 在Start 界面按下电源键， 进入 twrp
![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211240.png)

将最下面的滑块滑到最右边， 进入主菜单，

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211327.png)

选择 `INSTALL` 再选择你存放资料的文件夹，选择 `Install Image`

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211347.png)

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211413.png)

刷入 boot, 选择刷入到boot 分区,滑块滑到最右边

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211531.png)

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211547.png)

再返回那个文件夹，选择 Install Zip, 安装Magisk，

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211347.png)

滑块滑到最右边，

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211659.png)



刷完先 Wipe cache/dalvik, 滑动滑块确认。之后直接重启， 选择Reboot System. 在Start 界面按下电源键， 开机！![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191207211717.png)

## 回锁
解锁后可以使用以下命令进行回锁.**不建议回锁!!**
```
fastboot oem lock 
```

## 致谢

首先感谢所有为 Nokia N1 root 而努力的人们.

以下是资料的来源(顺序不代表重要程度)

1. 百度贴吧 @850935381的帖子 [国行cnb19救砖工具](http://c.tieba.baidu.com/p/5072783903?fr=good) 获得国行 B19 的recovery
2. 从XDA 获得 Magisk-v18.1.zip [来源点此处](https://forum.xda-developers.com/apps/magisk/official-magisk-v7-universal-systemless-t3473445) 
3. 其他资源获得的时间太早, 来源记不清了. 在此鸣谢.
