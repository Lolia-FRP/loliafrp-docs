---
title: 使用 UPX 压缩 frpc 二进制文件
description: 使用 UPX 对 frpc 可执行文件进行压缩、校验完整性及还原原始文件的方法，适用于存储空间受限的设备。
---

`frpc` 编译产物通常在 15 MB 至 19 MB 之间（不同架构略有差异，详见[构建与发布](/references/lolia-frpc/release)）。在闪存或磁盘空间紧张的嵌入式设备、路由器（如 OpenWrt）及小容量主机上，您可以使用 [UPX](https://upx.github.io/) 在本地压缩 `frpc` 二进制文件后再上传部署，以减小占用体积。

:::note
压缩过程可以在您的本地电脑（Windows、Linux 或 macOS）上完成，无需在目标设备上安装 UPX。
:::

## 一、下载 UPX

前往 [UPX Releases](https://github.com/upx/upx/releases) 下载对应本地操作系统的压缩包并解压，获取其中的 `upx`（Windows 下为 `upx.exe`）可执行文件。

## 二、压缩与校验

将需要压缩的 `frpc` 与 `upx` 放在同一目录中，在终端进入该目录并执行以下命令：

::tabs
  :::tabs-item{label="Linux / macOS"}
  ```sh
  ./upx --best --lzma frpc
  ```

  压缩完成后，查看文件大小并校验压缩包完整性：

  ```sh
  ls -lh frpc
  ./upx -t frpc
  ```
  :::

  :::tabs-item{label="Windows (PowerShell)"}
  ```powershell
  .\upx.exe --best --lzma .\frpc
  ```

  压缩完成后，查看文件大小并校验压缩包完整性：

  ```powershell
  Get-Item .\frpc | Select-Object Name, Length
  .\upx.exe -t .\frpc
  ```
  :::
::

如果本机已将 `upx` 安装至系统 `PATH`（例如通过包管理器安装），也可以省略前面的 `./` 或 `.\`。

## 三、还原原始文件

当需要恢复未压缩的原始二进制文件时，执行解压命令：

::tabs
  :::tabs-item{label="Linux / macOS"}
  ```sh
  ./upx -d frpc
  ```
  :::

  :::tabs-item{label="Windows (PowerShell)"}
  ```powershell
  .\upx.exe -d .\frpc
  ```
  :::
::

## 四、使用注意

:::caution
- 经过 UPX 压缩的可执行文件在启动时需要在内存中完成自解压，因此启动阶段会额外消耗少量内存。内存极小的设备（例如 64 MB 内存的路由器）建议先在目标设备上手动试运行确认稳定，再配置开机自启。
- 若压缩后的程序在目标设备上无法正常启动或运行异常，请使用 `upx -d` 还原后重新部署，或改用外部存储介质存放二进制文件。
- 对静态二进制文件执行 UPX 压缩后，文件内容会发生变化，原有的 `sha256sum.txt` 校验仅适用于压缩前的原始发布包，因此建议先完成官方哈希校验后再进行 UPX 压缩。
:::
