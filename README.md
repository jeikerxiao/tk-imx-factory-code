# ATK IMX6U 交叉编译指南
## 文档目录
- [1. 交叉编译器使用场景](#1-交叉编译器使用场景)
- [2. Poky 交叉编译工具链安装](#2-01-安装-poky-交叉编译工具链)
- [3. 编译出厂 U-Boot 源码](#3-02-编译出厂源码-u-boot)
- [4. 编译出厂 Linux 内核](#4-03-编译出厂源码-linux-内核)
- [5. 编译出厂 Qt GUI 综合 Demo](#5-04-编译出厂-qt-gui-综合-demo)
- [6. 编译简单 C 测试程序](#6-05-编译一个简单的-c文件)

---

# 1. 交叉编译器使用场景
![编译器选型图](./assets/20260723111256.png)

正点原子I.MX6ULL提供两套交叉编译器，适用场景区分：
## 1.1 Linaro 编译器（arm-linux-gnueabihf）
参考教程：《【正点原子】I.MX6U 嵌入式 Linux 驱动开发指南》
路径：光盘资料 → 05、开发工具 → 01、交叉编译器
工具包：
```bash
gcc-linaro-4.9.4-2017.01-x86_64_arm-linux-gnueabihf.tar.xz
```

## 1.2 Poky Yocto 编译器（本文重点）

由NXP Yocto工程编译生成，**专门用于编译原厂出厂U-Boot、Linux内核、Qt应用**

在 `01-tools` 里有编译工具。

```bash
fsl-imx-x11-glibc-x86_64-meta-toolchain-qt5-cortexa7hf-neon-toolchain-4.1.15-2.1.0_20241230.sh
```

---

# 2. 01-安装 Poky 交叉编译工具链

## 2.1 拷贝工具链安装脚本

将`01-tools` 文件拷贝至Ubuntu虚拟机目录。

## 2.2 赋予执行权限 & 运行安装

```bash
# 添加执行权限
chmod u+x fsl-imx-x11-glibc-x86_64-meta-toolchain-qt5-cortexa7hf-neon-toolchain-4.1.15-2.1.0_20241230.sh

# 执行安装脚本
./fsl-imx-x11-glibc-x86_64-meta-toolchain-qt5-cortexa7hf-neon-toolchain-4.1.15-2.1.0_20241230.sh
```

### 完整安装日志参考

建议为默认安装位置：

```bash
$ ./fsl-imx-x11-glibc-x86_64-meta-toolchain-qt5-cortexa7hf-neon-toolchain-4.1.15-2.1.0_20241230.sh
NXP i.MX Release Distro SDK installer version 4.1.15-2.1.0
==========================================================
Enter target directory for SDK (default: /opt/fsl-imx-x11/4.1.15-2.1.0):
You are about to install the SDK to "/opt/fsl-imx-x11/4.1.15-2.1.0". Proceed[Y/n]? y
[sudo] password for jeiker:
Extracting SDK.........................................done
Setting it up...done
SDK has been successfully set up and is ready to be used.
Each time you wish to use the SDK in a new shell session, you need to source the environment setup script e.g.
 $ . /opt/fsl-imx-x11/4.1.15-2.1.0/environment-setup-cortexa7hf-neon-poky-linux-gnueabi
```

## 2.3 加载交叉编译环境变量

> 注意：**新开终端/切换用户后必须重新执行**，环境变量仅当前会话生效

```bash
source /opt/fsl-imx-x11/4.1.15-2.1.0/environment-setup-cortexa7hf-neon-poky-linux-gnueabi
```

如果要用户级永久生效（推荐，只对当前登录用户生效，不影响其他用户）

1.编辑当前用户 shell 配置文件
- Ubuntu 默认 bash：~/.bashrc
- 若使用 zsh：~/.zshrc

```bash
vim ~/.bashrc
```

2.在文件末尾追加加载脚本

```bash
# 自动加载i.MX6ULL Poky Qt交叉编译SDK
source /opt/fsl-imx-x11/4.1.15-2.1.0/environment-setup-cortexa7hf-neon-poky-linux-gnueabi
```

3.刷新配置，立即生效

```bash
source ~/.bashrc
```

新开任意终端，交叉编译器环境自动加载，无需重复执行 source。

## 2.4 验证工具链是否生效

1. 查看全部预设环境变量

```bash
env
```

2. 查看交叉编译器版本

```bash
arm-poky-linux-gnueabi-gcc --version
```

版本输出示例，表示安装成功。

```bash
$ arm-poky-linux-gnueabi-gcc --version
arm-poky-linux-gnueabi-gcc (GCC) 5.3.0
Copyright (C) 2015 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

## 2.5 内核/U-Boot编译依赖软件安装

编译原厂Bootloader、内核必须提前安装以下工具：

```bash
# 更新软件源
sudo apt update

# lzop：镜像压缩/解压工具
sudo apt install lzop 

# ncurses：内核/UBOOT menuconfig图形菜单依赖
sudo apt install libncurses-dev
```

---

# 3. 02-编译出厂源码 U-Boot

## 3.1 源码解压

- 源码路径：`1-factory-uboot`
- 压缩包名称：`uboot-imx-2016.03-2.1.0-g0ae7e33-v1.7.tar.bz2`

```bash
# 创建存放目录
mkdir -p IMX6/uboot-imx-2016.03-2.1.0

# 解压源码
tar xf uboot-imx-2016.03-2.1.0-gd3f0479-v1.4.tar.xz -C IMX6/uboot-imx-2016.03-2.1.0/

# 进入源码根目录
cd IMX6/uboot-imx-2016.03-2.1.0
ls
```

## 3.2 一键编译脚本

> 前置条件：已加载Poky交叉编译环境变量

源码内置`build.sh`，内置默认配置与编译规则，直接执行即可：

```bash
# 一键编译生成所有硬件版本U-Boot镜像
./build.sh
```


## 3.3 编译产物查看

编译输出文件全部存放在源码根目录`tmp`文件夹：

```bash
cd tmp
```

输出文件列表：

```
ls
u-boot-imx6ull-14x14-ddr256-emmc.bin
u-boot-imx6ull-14x14-ddr256-emmc.imx
u-boot-imx6ull-14x14-ddr256-nand.bin
u-boot-imx6ull-14x14-ddr256-nand.imx
u-boot-imx6ull-14x14-ddr256-nand-sd.bin
u-boot-imx6ull-14x14-ddr256-nand-sd.imx
u-boot-imx6ull-14x14-ddr512-emmc.bin
u-boot-imx6ull-14x14-ddr512-emmc.imx
u-boot-imx6ull-14x14-ddr512-nand.bin
u-boot-imx6ull-14x14-ddr512-nand.imx
u-boot-imx6ull-14x14-ddr512-nand-sd.bin
u-boot-imx6ull-14x14-ddr512-nand-sd.imx
```

### 镜像文件区分说明

1. `*.imx`：已添加NXP IVT头部校验，可直接`dd`烧录TF卡/eMMC
   参考文档：《【正点原子】I.MX6U 开发板文件拷贝及固件更新参考手册 V1.x.pdf》
2. `*.bin`：纯二进制裸镜像，需使用`imxdownload`工具添加头部后烧录
   参考教程：《【正点原子】I.MX6U 嵌入式 Linux 驱动开发指南》

---

# 4. 03-编译出厂源码 Linux 内核
## 4.1 源码解压

- 源码路径：2-factory-linux
- 压缩包名称：`linux-imx-4.1.15-2.1.0-e48931b1-v2.8.tar.bz2`

```bash
# 创建存放目录
mkdir -p IMX6/linux-imx-4.1.15-2.1.0

# 解压内核源码
tar xf linux-imx-4.1.15-2.1.0-gb78e551-v1.4.tar.xz -C IMX6/linux-imx-4.1.15-2.1.0/

# 进入内核根目录
cd IMX6/linux-imx-4.1.15-2.1.0
ls
```

## 4.2 一键编译脚本
> 前置条件：已加载Poky交叉编译环境变量
源码内置`build.sh`，自动完成配置、编译zImage、设备树、内核模块：
```bash
# 编译内核、设备树、驱动模块
./build.sh
```

## 4.3 内核产物查看
编译输出文件存放在`tmp`目录：
```bash
cd tmp
ls
```
输出文件：
```
imx6ull-14x14-emmc-10.1-1280x800-c.dtb  imx6ull-14x14-nand-4.3-480x272-c.dtb
imx6ull-14x14-emmc-4.3-480x272-c.dtb    imx6ull-14x14-nand-4.3-800x480-c.dtb
imx6ull-14x14-emmc-4.3-800x480-c.dtb    imx6ull-14x14-nand-7-1024x600-c.dtb
imx6ull-14x14-emmc-7-1024x600-c.dtb     imx6ull-14x14-nand-7-800x480-c.dtb
imx6ull-14x14-emmc-7-800x480-c.dtb      imx6ull-14x14-nand-hdmi.dtb
imx6ull-14x14-emmc-hdmi.dtb             imx6ull-14x14-nand-vga.dtb
imx6ull-14x14-emmc-vga.dtb              modules.tar.bz2
imx6ull-14x14-nand-10.1-1280x800-c.dtb  zImage
```
文件说明：
- `zImage`：压缩Linux内核镜像
- `*.dtb`：不同屏幕/存储硬件对应的设备树文件
- `modules.tar.bz2`：内核驱动模块压缩包

内核更新烧录方法参考：《【正点原子】I.MX6U 开发板文件拷贝及固件更新参考手册 V1.x.pdf》

---

# 5. 04-编译出厂 Qt GUI 综合 Demo

> ⚠️ 前置要求：必须完整安装并加载Poky带Qt5工具链！

## 5.1 源码拷贝解压

- 源码路径：`3-factory-qt`
- 压缩包：`systemui.tar.bz2`

```bash
tar xf systemui.tar.bz2

cd systemui/
```

## 5.2 Qt编译脚本使用
```bash
# 编译全部Qt界面程序
./build.sh all 

# 清理所有编译产物
./build.sh cleanall 
```

## 5.3 部署到开发板

编译完成后进入`ui`文件夹，将整个`ui`目录替换开发板根文件系统 `/opt` 目录即可。

单Qt项目独立编译教程参考：《【正点原子】I.MX6U 出厂系统 Qt 交叉编译环境搭建》

---

# 6. 05-编译一个简单的 C 文件

## 6.1 前置条件

已加载Poky交叉编译环境变量

```bash
source /opt/fsl-imx-x11/4.1.15-2.1.0/environment-setup-cortexa7hf-neon-poky-linux-gnueabi
```

## 6.2 创建测试工程
```bash
# 创建测试文件夹
mkdir test
cd test

# 新建main.c
vim main.c
```

## 6.3 Hello World 测试代码
```c
#include <stdio.h>

int main(void)
{
	printf("hello world!\n");
	return 0;
}
```

## 6.4 编译方式

### 完整手动书写交叉编译指令

```bash
arm-poky-linux-gnueabi-gcc \
-march=armv7ve \
-mfpu=neon \
-mfloat-abi=hard \
-mcpu=cortex-a7 \
--sysroot="$SDKTARGETSYSROOT" main.c -o main
```

参数说明：
- `-mcpu=cortex-a7`：指定CPU内核
- `-mfloat-abi=hard`：硬件浮点运算
- `--sysroot="$SDKTARGETSYSROOT"`：工具链自带目标系统库根目录（双引号包裹防止路径空格报错）

## 6.5 开发板运行验证

将编译生成的`main`可执行文件拷贝至开发板Linux系统，串口终端执行：

```bash
./main
```
预期输出：

```
hello world!
```