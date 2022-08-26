# PRemoteM

[English](https://github.com/1Remote/PRemoteM#PRemoteM) | 中文

[![version](https://img.shields.io/github/v/release/1Remote/premotem?color=Green&include_prereleases)](https://github.com/1Remote/PRemoteM/releases)
[![codebeat badge](https://codebeat.co/badges/93f34fa5-f6e3-476d-a80b-93d3b801e7bf)](https://codebeat.co/projects/github-com-1remote-premotem-dev_net6)
[![issues](https://img.shields.io/github/issues/1Remote/premotem)](https://github.com/1Remote/PRemoteM/issues)
[![license](https://img.shields.io/github/license/1Remote/premotem?color=blue)](https://github.com/1Remote/PRemoteM/blob/dev/LICENSE)
![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fvshawn%2Fpremotem&count_bg=%23E83D61&title_bg=%23102B3E&icon=github.svg&icon_color=%23CED8E1&title=&edge_flat=false)

PRemoteM 是一款现代的远程会话管理和启动器，它让你能够在任何时候快速开启一个远程会话。目前 PRemoteM 已支持 微软远程桌面(RDP)、VNC、SSH、Telnet、SFTP, FTP, [RemoteApp](./RemoteApp-program)等协议。

## 特性

- 支持 RDP, SSH, VNC, Telnet, (S)FTP, [RemoteApp](./%5BProtocol%5D-RemoteApp), [NoMachine 和外部程序嵌入](./%5BProtocol%5D-APP)
- 快捷方便的远程会话启动器 (Alt + M)，支持拼音检索汉字
- 支持 RDP 多显示器远程管理的第三方工具。(测试基于 **Win10 + 4k 显示器\*2** 远程至 **Win2016**)
- 支持细节配置：如 tags、图标、连接前后执行脚本等（如 SSH 打开编译服务器后自动执行 make，编译完成后退出 SSH）
- 多语言、主题、可分离的用户界面
- [可从 mRemoteNG 迁移会话](https://raw.githubusercontent.com/1Remote/PRemoteM/Doc/DocPic/Migrate.jpg)
- [基于 RSA 的敏感数据保护](./Security)
- 可自定义启动器，在 sFTP、VNC 等协议中，你可以用自己喜欢的程序来替换内置程序。[wiki](./%5BProtocol%5D--Protocol-Runners)
- 绿色无需安装 - Exe 版本下载解包即可，不需要执行任何安装操作

## 安装

- [微软商店版](https://www.microsoft.com/store/productId/9PNMNF92JNFP)
- [下载版](../releases)
- [Chocolatey](https://chocolatey.org/packages/premotem): `choco install premotem`

### 系统要求

- [Windows10 17763 and above](https://support.lenovo.com/us/en/solutions/ht502786)
- [.NET 6 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/6.0/runtime)

### 快速开始

1. 运行 PRemoteM.exe.

2. 点击 "+" 按钮新增远程服务器信息

3. 默认快捷键 <kbd>Alt</kbd> + <kbd>M</kbd> 可打开快速启动器，键入关键字并回车以启动远程会话

## Overview

<p align="center">
	<img src="https://raw.githubusercontent.com/1Remote/PRemoteM/Doc/DocPic/maindemo.png" width="800"/>
</p>

<p align="center">
    <img src="https://raw.githubusercontent.com/1Remote/PRemoteM/Doc/DocPic/quickstart.gif" width="400"/>
</p>

<p align="center">
    ↑ 快速启动器 (Alt + M) 开启远程桌面
</p>

<p align="center">
    <img src="https://raw.githubusercontent.com/1Remote/PRemoteM/Doc/DocPic/tab.gif" width="500" />
</p>

<p align="center">
    ↑ 选项卡分离和 SSH 连接后自动执行指令
</p>

<p align="center">
    <img src="https://raw.githubusercontent.com/1Remote/PRemoteM/Doc/DocPic/multi-screen.jpg" width="500"/>
</p>

<p align="center">
    ↑ 远程桌面多显示器全屏模式
</p>

<p align="center">
    <img src="https://raw.githubusercontent.com/1Remote/PRemoteM/Doc/DocPic/RemoteApp/demo.jpg" width="800"/>
</p>

<p align="center">
    ↑ RemoteApp via RDP
</p>

<p align="center">
    <img src="https://raw.githubusercontent.com/1Remote/PRemoteM/Doc/DocPic/Runner/vnc_runners.jpg" width="800"/>
</p>

<p align="center">
    ↑ 自定义启动器
</p>


## 帮助改进项目

若你有意愿参与到 **PRemoeM**, 的改进，这些是你可以做的：

1. 给个 star 让更多人看到这个项目.
2. [帮助翻译](https://github.com/1Remote/PRemoteM/wiki/Help-wanted-Translation)
3. [捐赠赞助本项目](#欢迎捐咖啡)
4. [参与开发](../blob/dev/DEVELOP.md)
5. [加入QQ群讨论(168542318)](https://jq.qq.com/?_wv=1027&k=iF8dguHU)

## 欢迎捐咖啡

<p align="center">
    <img src="https://raw.githubusercontent.com/1Remote/PRemoteM/Doc/DocPic/others/donate.jpg"/>
</p>

## Special thanks

<a href="http://www.jetbrains.com/resharper/"><img src="http://www.tom-englert.de/Images/icon_ReSharper.png" alt="ReSharper" width="64" height="64" /></a>
