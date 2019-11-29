
使用 `platform-tools.zip` 中的文件更新你的 `adb` 到最新版, 最新版的 `platform-tools` 可以在 [Android Developers](https://developer.android.com/studio/releases/platform-tools) 下载到, 本文仅提供 windows 版, 其他版本请到 [Android Developers](https://developer.android.com/studio/releases/platform-tools)  下载.

你可以打开 Powershell 输入 `adb version` 查看当前的 `adb` 版本, 

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222300.png)

如果你输入过后报错,说明你没有将 adb 添加到系统环境变量, 按如下步骤将它添加到系统环境变量:

* 将 `platform-tools.zip` 的文件解压到一个你喜欢的文件夹,例如 `C:\Android`

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222408.png)

* 用小娜搜索系统环境变量,进入

  ![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222524.png)
* 选择环境变量

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222551.png)

* 选择**系统变量**的 `Path` 选择编辑

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222612.png)

* 选择**新建**, 输入你的存放 adb 文件的文件夹, 比如我的 `C:\Android` ,一路点击确定,直到退出.

![](https://sukanka-figure-bed.oss-cn-chengdu.aliyuncs.com/githubImage2019/20191129222638.png)

* 再次尝试 ` adb version` 命令.