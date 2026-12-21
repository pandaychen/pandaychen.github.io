---
layout:     post
title:      eBPF 可观测技术详解（二）：skywalking-rover 核心源码分析（todo）
subtitle:   accesslog tracing 功能源码分析
date:       2026-04-13
author:     pandaychen
catalog:    true
tags:
    - eBPF
    - Observability
    - Kubernetes
---

##  0x00  前言
本文深入 eBPF 内核可观测项目，SkyWalking Rover 全链路技术解析。Skywalking Rover 是一个由 eBPF 驱动的指标收集器和分析器，用于诊断 CPU 和网络性能

![arch](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/ebpf/skywalking-rover/arch.jpg)

![rover](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/refs/heads/master/blog_img/ebpf/skywalking-rover/skywalking-rover_next_architecture.png)

##  0x01    基础知识

####    应用程序和网络如何相互作用
应用程序和网络之间的互动一般可分为以下步骤，从较高的抽象层次到较低的抽象层次

![1]()

-   用户代码：应用程序代码使用应用程序堆栈中的高级网络库，在网络上交换数据，如发送和接收 HTTP 请求
-   网络库：当网络库收到网络请求时，它与语言 API 进行交互以发送网络数据
-   语言 API：每种语言都提供了一个操作网络、系统等的 API。当收到一个请求时，它与系统的 API 进行交互。在 Linux 中，这个 API 被称为系统调用（syscalls）
-   Linux API：当 Linux 内核通过 API 收到请求时，它与套接字进行通信以发送数据，这通常更接近于 OSI 第四层协议，如 TCP、UDP 等
-   Socket Ops：向 / 从网卡发送或接收数据

####    Kprobes 和网络监控
按照 Linux [文档](https://linasm.sourceforge.net/docs/syscalls/network.php)中的网络系统调用，可以通过两类拦截方法实现网络监控：套接字操作和发送 / 接收方法

1、套接字操作

当接收或与另一个套接字连接时，可以得到以下信息：

-   连接信息：包括来自连接的远程地址，了解哪个 pod 被连接
-   连接统计 ：包括来自套接字的基本指标，如往返时间（RTT）、TCP 的丢包数等
-   套接字和文件描述符（FD）的映射：包括 Linux 文件描述符和套接字对象之间的关系。在通过 Linux 文件描述符发送和接收数据时比较有用

2、发送 / 接收

与发送或接收数据有关的接口是性能分析的重点。它主要包含以下参数：

-   Socket 文件描述符：当前操作对应的套接字的文件描述符
-   缓冲区：发送或接收的数据，以字节数组形式传递

基于上述参数可以分析以下数据：

-   字节：数据包的大小，以字节为单位
-   协议：根据缓冲区的数据进行协议分析，如 HTTP、MySQL 等
-   执行时间：发送 / 接收数据所需的时间

分析出连接的整个生命周期的以下步骤：

-   连接 / 接收：当连接被创建时
-   转化：在连接上发送和接收数据
-   关闭：当连接被关闭时

![2]()

####    协议和 TLS

![3]()

当使用 TLS 时，Linux 内核在用户空间中传输加密的数据。在上图中，应用程序通常通过第三方库（如 OpenSSL）传输 SSL 数据。对于这种情况，Linux API 只能得到加密的数据，所以它不能识别任何高层协议。为了在 eBPF 内部解密，需要遵循以下步骤：

-   通过 uprobe 读取未加密的数据：兼容多种语言，使用 uprobe 来捕获发送前或接收后没有加密的数据。通过这种方式，可以获得原始数据并将其与套接字联系起来
-   与套接字关联：可以将未加密的数据与套接字关联

####    OpenSSL 用例
例如，发送 / 接收 SSL 数据最常见的方法是使用 OpenSSL 作为共享库，特别是 `SSL_read` 和 `SSL_write` 方法，以提交缓冲区数据与套接字

按照文档，可以截获这两种方法，这与 Linux 中的 API 几乎相同。OpenSSL 中 SSL 结构的源代码显示， Socket FD 存在于 SSL 结构的 BIO 对象中，可以通过 offset 得到它

####    协议栈追踪链路全局视角
核心设计：三层 ID 体系
整个追踪链路不依赖单一全局 ID，而是用三种不同作用域的 ID 在不同层次之间做"接力传递"：

todo

##  0x01    

####    各层 ID 使用总结（一张表打通全局）

核心结论：

1.  没有单一全局 ID，而是三级 ID 接力：pid_tgid（syscall 上下文）→ sk_buff *（数据包上下文）→ conid（连接上下文）
2.  发送路径的桥接点是 `kprobe/__ip_queue_xmit`（pid_tgid → sk_buff *）和 `kretprobe/__ip_queue_xmit`（sk_buff * → pid_tgid）
3.  接收路径的桥接点是 `tracepoint/skb/skb_copy_datagram_iovec`（在 read syscall 上下文中，同时持有 pid_tgid 和 sk_buff *）
用户态关联依赖 data_id，它是同一次 syscall 产生的 L7 chunk 和 L2/L3/L4 detail 的唯一共同标识

####    全局 ID 传递链路最终总结

##  0x0  参考
-   [用 eBPF 监控 Kubernetes 网络](https://zhuanlan.zhihu.com/p/672644861)
-   [使用 eBPF 诊断服务网格网络性能](https://skywalking.apache.org/zh/diagnose-service-mesh-network-performance-with-ebpf/)
-   [使用 eBPF 提升 HTTP 可观测性 - L7 指标和追踪](https://skywalking.apache.org/zh/ebpf-enhanced-http-observability-l7-metrics-and-tracing/)
-   [SkyWalking 极简入门](https://skywalking.apache.org/zh/2020-04-19-skywalking-quick-start/)