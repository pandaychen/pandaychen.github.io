---
layout:     post
title:      主机入侵检测系统 Elkeid：设计与分析（二）--todo
subtitle:   分析一款开源的 HIDS 系统实现
date:       2024-08-20
author:     pandaychen
catalog:    true
tags:
    - HIDS
---


##  0x00    前言
Elkeid 提供从内核级别的防护能力，其基于内核态采集进程、网络、文件相关数据，具备比典型用户态 HIDS 更全面的数据采集功能，本文对笔者学习该项目做一个汇总

####   编译构建 agent
由于 elkeid 是基于 LKM 实现，所以需要查看自己的操作系统和内核版本是否被支持，参考[ko_list](https://github.com/bytedance/Elkeid/blob/main/driver/ko_list.md)，如果部署的服务器内核版本在支持的驱动列表列表中，可直接下载对应的驱动`ko`文件


Elkeid 提供从内核级别的防护能力，其基于内核态采集进程、网络、文件相关数据，具备比典型用户态 HIDS 更全面的数据采集功能，本文对笔者学习该项目做一个汇总。相关[介绍](https://elkeid.bytedance.com/docs/server/service_discovery)

1、入侵检测技术：对主机与容器的入侵行为进行检测并提供处置方案，包括：反弹 shell、本地提权、容器逃逸、后门木马、内核态后门、恶意命令、可疑命令序列、暴力破解等


2、RASP 技术：对应用运行时入侵行为进行实时检测并提供处置方案，包括：各类内存马、各类 RCE、SSRF、ONGL 注入、可疑命令序列等，且支持热补丁技术

对主机与容器的入侵行为进行检测并提供处置方案，包括：反弹 shell、本地提权、容器逃逸、后门木马、内核态后门、恶意命令、可疑命令序列、暴力破解等


##  0x0    参考
-   [最后防线：三款开源 HIDS 功能对比评估](https://mp.weixin.qq.com/s?__biz=MzU4NjY0NTExNA==&mid=2247488176&idx=1&sn=879142f6acbdcb291b432f8d4f6a45aa&chksm=fdf979a5ca8ef0b3b979a8cfe9b27dc8885427eab347fb31c94c2e43c6eac72eae8066652fe7&scene=178&cur_album_id=1783332321308229634#rd)
-   [如何利用 Elkeid 发现生产网内恶意行为](https://www.anquanke.com/post/id/250881)
-   [手把手带你部署 Elkeid 开源项目](https://zhuanlan.zhihu.com/p/498091918)