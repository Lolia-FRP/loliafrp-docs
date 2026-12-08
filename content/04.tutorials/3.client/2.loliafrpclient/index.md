---
title: 简介
description: 由 C# 与 Avalonia 构建的 LoliaFRP 官方跨平台图形客户端，支持 Windows、Linux 与 Android。
---

## LoliaFrpClient

> 基于 [.NET 10](https://dotnet.microsoft.com/) 与 [Avalonia](https://avaloniaui.net/) 构建的 **Lolia FRP** 官方图形客户端，覆盖 Windows、Linux 与 Android，为用户提供图形化的隧道管理与 `frpc` 核心控制体验。

`LoliaFrpClient` 通过 Lolia 官方 OAuth 授权接入，界面采用 FluentAvaloniaUI 构建，无需手动编写配置文件或在命令行中启停进程。Android 端安装包已内置 `frpc` 核心，无需额外下载。

## 主要功能

- **总览与签到**：查看账号信息、可用流量、隧道数量与每日流量趋势图，支持客户端内每日签到。
- **隧道管理**：按名称、节点或协议搜索筛选，查看隧道详情并新建或删除隧道。
- **节点列表**：查看节点在线状态、当前负载与计费倍率。
- **Frpc 管理**：桌面端支持一键安装与更新 `frpc` 核心，可选国内镜像加速。
- **运行状态与日志**：统一启停或重启本地隧道，并按隧道分标签页查看实时日志。

## 快速开始

前往 [网页控制台客户端下载页](https://dash.lolia.link/dash/downloads) 或 [GitHub Releases](https://github.com/SALTWOOD/LoliaFrpClient/releases) 下载对应平台版本。按使用流程分步查阅：

1. [下载与安装](/tutorials/client/loliafrpclient/install)：按 Windows / Linux / Android 平台完成下载安装，并完成 OAuth 登录及 Android 后台保活配置
2. [安装 frpc](/tutorials/client/loliafrpclient/install-frpc)：在桌面端安装 `frpc` 核心程序（Android 端已内置，可跳过）
3. [创建和查看隧道](/tutorials/client/loliafrpclient/tunnels)：在客户端内查看隧道列表或新建隧道
4. [启动隧道](/tutorials/client/loliafrpclient/run)：在 `Frpc 管理` 页面启动或停止隧道，并查看实时运行日志

各平台界面细节也可参考[桌面与移动端功能参考](/references/gui/loliafrpclient/)。

## 许可证

本项目基于 [MIT 许可证](https://github.com/SALTWOOD/LoliaFrpClient/blob/master/LICENSE) 开源。
