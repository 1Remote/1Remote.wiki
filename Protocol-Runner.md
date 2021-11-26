- [English](#English) 
- [简体中文](#简体中文)


# English

## What is Protocol Runner

Although we provide some built-in runner for all protocols(MSTSC for RDP, KiTTY for ssh/telnet), we still assume that you want to use your favorite tools for your sessions. Annnd you can custom the protocol runner now!

# 简体中文

## 什么是 Protocol Runner

启动会话时我们需要一个工具来将配置转化为会话，这个工具我们称之为 `Protocol Runner`。

例如目前 PRemoteM 内置了许多 Protocol Runner

- RDP 的 Runner 基于 [Remote Desktop ActiveX control](https://docs.microsoft.com/en-us/windows/win32/termserv/remote-desktop-activex-control) 开发
- SSH 的 Runner 是 [KiTTY](http://www.9bis.net/kitty/#!index.md),
- VNC 的 Runner 基于 [VNCSharp](https://github.com/humphd/VncSharp) 开发
- SFTP 的 Runner 基于 [SSH.NET](https://github.com/sshnet/SSH.NET) 开发
- FTP 的 Runner 基于 [FluentFTP](https://github.com/robinrodricks/FluentFTP) 开发...

当然你也可以为某些协议自定义启动器

## 定制启动器

现在，PRemoteM 支持自定义外部 `Runner`，只要外部程序支持通过命令行或环境变量传递参数，你就可以用 PRemoteM 来启动它们。

例如 SSH 协议中，PuTTY 可以通过命令 "putty.exe username@192.168.1.100 -pw mypassword"，启动一个 SSH 会话，因此 PuTTY 可以作为 PRemoteM 的外置 Runner。

***

为演示如何定制自己的 Runner，我们将添加 WinSCP 作为 sftp 的 Runner

其他可支持的 Runner 可参考：https://mremoteng.readthedocs.io/en/latest/external_tools_cheat_sheet.html


> WinSCP 是一款开源图形化 SFTP 客户端，支持通过命令行
``` 
winscp.exe sftp://username:password@example.com:22/
winscp.exe ftps://username:password@ftp.example.com/
```

1. 首先在你的电脑上安装 WinSCP 软件；

2. 打开 PRemoteM 的设置界面，依次选择“协议” -> “SFTP” -> "＋"，并输入 Runner 名称；

![image](https://user-images.githubusercontent.com/10143738/141071918-6c8ce283-f6c0-4c47-80d8-9f853707283a.png)

3. 点击 “选择” 按钮，选择 WinSCP.exe 的程序路径
4. 点击 “i” 按钮，查看弹出的全局变量名称

![image](https://user-images.githubusercontent.com/10143738/141076456-881ffe90-3b29-45c9-b83c-355df73fc1a8.png)

5. 将 WinSCP 命令行参数中对应的项目改为全局变量

即 `sftp://username:password@example.com:22/` 改为 `sftp://%PRM_USERNAME%:%PRM_PASSWORD%@%PRM_HOSTNAME%:%PRM_PORT%` 

6. 将命令参数填入输入框，然后在顶部下拉栏中把默认 Runner 改为 WinSCP 即可。

![image](https://user-images.githubusercontent.com/10143738/141077060-2cbf0449-385d-4ae7-89b5-5ffa5fd76b91.png)

7. 之后 SFTP 将通过 WinSCP 程序启动

![image](https://user-images.githubusercontent.com/10143738/141077700-8ff4d6b4-3d80-4a31-8429-d5d198d53e2d.png)


# Known runner

here are some supported runner we found:


| APP           | Type | Arguments                                                                                                                      |
| ------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------ |
| WinSCP        | SFTP | sftp://%PRM_USER_NAME%:%PRM_PASSWORD%@%PRM_ADDRESS%:%PRM_PORT%                                                                 |
| FileZilla FTP | SFTP | sftp://%PRM_USERNAME%:%PRM_PASSWORD%@%PRM_HOSTNAME%                                                                            |
| FileZilla FTP | FTP  | ftp://%PRM_USERNAME%:%PRM_PASSWORD%@%PRM_HOSTNAME%                                                                             |
| Kitty         | SSH  | -ssh %PRM_HOSTNAME% -P %PRM_PORT% -l %PRM_USER_NAME% -pw %PRM_PASSWORD% -%PRM_SSH_VERSION% -cmd ""%PRM_STARTUP_AUTO_COMMAND%"" |
| TightVNC      | VNC  | %PRM_HOSTNAME%::%PRM_PORT% -password=%PRM_PASSWORD% -scale=auto                                                                |
| UltraVNC      | VNC  | %PRM_HOSTNAME%:%PRM_PORT% -password %PRM_PASSWORD%                                                                             |