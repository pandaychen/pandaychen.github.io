---
layout:     post
title:      OpenSSH Certificate 证书最佳实践
subtitle:   How Do We USE OpenSSH Certificate Properly?
date:       2020-04-09
author:     pandaychen
header-img: img/golang-horse-fly.png
catalog: true
category:   false
tags:
    - OpenSSH
---


##  0x00    前言
针对零信任安全领域的 SSH 服务器安全管控，OpenSSH 的证书体系绝对是最佳的安全选择。上一篇文章 [证书（Certificate）的那些事](https://pandaychen.github.io/2019/07/24/auth/) 简单介绍了 OpenSSH 的证书体系。本文针对 OpenSSH Certificate 的应用做一个系统的梳理。大概涉及到如下几个方面，本文中 `Certificate` 代指 OpenSSH 证书：
-       `Certificate` VS 公钥
-       `Certificate` 的优化及改造实践
-       `Certificate` 和 SSO 的结合（零信任方案）
-       `Certificate` 的安全性及不足
-       `Certificate` 的其他知识点

##  0x01     Certificate VS 公钥
首先，这两者是不相同的，但是其实在 OpenSSH 的处理逻辑中，是在相同的流程中处理的逻辑。OpenSSH `Certificate` 也是基于密钥认证的, `Certificate` 是经过 CA 签名后的公钥（回顾上一篇文章 [证书（Certificate）的那些事](https://pandaychen.github.io/2019/07/24/auth/) 的内容）：<br>

$$ 证书（Certificate） = 公钥（PublicKey） + 元数据 (公钥指纹 / 签发 CA / 序列号 / 证书有效日期 / 登录用户等)$$

![pubkeyVScert](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/ssh/sshkeyVScert.png)

####    公钥认证
SSH 公钥认证流程如下图所示，SSH 公钥是公开分发的，任何持有它的人都可以使用公钥验证使用其私钥副本签名的消息（signature），SSH 服务器生成一个随机字符串（Challenge），并要求 SSH 客户端对其进行签名。服务器使用 SSH 公钥验证客户端的签名，以证明客户端拥有与可信公钥关联的私钥。

![pub-auth](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/openssh/ssh-certs-public-key-auth.png)

![pub-auth-flow](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/openssh/ssh-certs-public-key-protocol.png)

####    证书认证
证书认证复用了公钥认证的两阶段流程（协议层细节见 [OpenSSH 协议全链路深度解析](https://pandaychen.github.io/2026/10/10/A-OPENSSH-PROTOCOL-INTERNALS/) 的 0x09/0x0A），区别在于客户端送上的不是裸公钥，而是 **CA 签名过的证书（cert blob）**，服务端在"用户持有私钥"之外，**额外校验 CA 信任链**。用户证书登录的完整流程如下：

![cert-auth](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/openssh/ssh-certs-user-certs.png)

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端 (持有 user_priv + 证书)
    participant S as sshd (配置了 TrustedUserCAKeys)
    C->>S: USERAUTH_REQUEST { publickey, cert blob, has_sig=FALSE }
    Note over S: 1) 解析证书, type==USER<br/>2) CA 验签 cert.signature<br/>3) signature_key ∈ TrustedUserCAKeys?<br/>4) 有效期 / principals 命中登录用户<br/>5) critical options / KRL 吊销
    S-->>C: USERAUTH_PK_OK
    Note over C: 对 session_id 绑定数据用 user_priv 签名
    C->>S: USERAUTH_REQUEST { ..., has_sig=TRUE, sig }
    Note over S: 用证书内公钥验签 → 证明私钥持有
    S-->>C: USERAUTH_SUCCESS
```

服务端启用用户证书认证只需在 `sshd_config` 指定受信 CA 公钥（无需再逐个分发 `authorized_keys`）：

```bash
# /etc/ssh/sshd_config
TrustedUserCAKeys /etc/ssh/ca_user.pub
# 可选：集中式 principals 授权
AuthorizedPrincipalsFile /etc/ssh/auth_principals/%u
```

对应的，**主机证书**让客户端免除逐主机 TOFU，只需在 `known_hosts` 里信任一个 CA：

```text
# ~/.ssh/known_hosts
@cert-authority *.example.com ssh-ed25519 AAAAC3Nza... CA-host-key
```

####    certificate 的优点

-  Certificates are tied to user identity
-  Certificates automatically expire
-  Certificates can contain SSH restrictions, e.g. forbidding PTY allocation or port forwarding
-  SSH certificates can be synchronized with Kubernetes certificates
-  **Certificates include metadata. This enables role-based access control**（teleport 的这个实现蛮有意思）
-  Certificates solve TOFU (trust on first use) problems. The user and host certificates signed by the same CA establish trust and eliminate the need for TOFU


####    算法安全
常用的 SSH 登录秘钥生成算法有如下四种：
-   `DSA`
-   `RSA`
-   `ECDSA`
-   `ED25519`

在安全性上，`DSA` 和 `RSA` 是易于对两个极大质数乘积做质因数分解的困难度，而 `ECDSA`, `ED25519` 则是基于椭圆曲线的离散对数难题。

总结来说：这 4 种算法的推荐排序如下（推荐使用 `ED25519` 算法，从对低版本的兼容性而言，`RSA` 更为兼容，但建议至少使用 `2048` 位的秘钥）：<br>
<br>
🚨 DSA: It’s unsafe and even no longer supported since OpenSSH version 7, you need to upgrade it!

⚠️ RSA: It depends on key size. If it has 3072 or 4096-bit length, then you’re good. Less than that, you probably want to upgrade it. The 1024-bit length is even considered unsafe.

👀 ECDSA: It depends on how well your machine can generate a random number that will be used to create a signature. There’s also a trustworthiness concern on the NIST curves that being used by ECDSA.

✅ Ed25519: It’s the most recommended public-key algorithm available today!

关于安全性可以参考此文 [Comparing SSH Keys - RSA, DSA, ECDSA, or EdDSA?](https://goteleport.com/blog/comparing-ssh-keys/)

##      0x02    Certificate 的优化及改造实践
基于 OpenSSH 证书签发 CA, 与所熟知的 HTTPS 证书的签发使用的 `X.509` 体系不同, 它不支持证书链（Certificate Chain） 和可信商业 CA。在项目实践中，基于 OpenSSH 证书做了大量的安全性提升的工作。如下，OpenSSH 证书存在两种类型，用户证书（User Certificate）和主机证书（Host Certificate）：

####    用户认证
基于 CA 签发的用户证书主要用于 SSH 登录，如下面这个用户证书，可以基于 `key ID` 或者 `Critical Options` 这个字段做些额外的工作。

```text
 Type: ssh-ed25519-cert-v01@openssh.com user certificate
        Public key: ED25519-CERT SHA256:wdzTWhCrVeJrxRIC1KU5nJr8FbxxCUJt1IVeG7HYjmc
        Signing CA: ED25519 SHA256:OEhTm77qM7ZDwb5oltxt78FIpKraXCzxoaboi/KpNbM
        Key ID: "08a093ec-cb4e-4bc2-9800-825095418397:981b88e2-a214-4075-af77-72da9600f34f"
        Serial: 0
        Valid: from 2019-07-31T11:21:00 to 2019-07-31T12:22:50
        Principals:
                root
                pandaychen
        Critical Options: (none)
        Extensions:
                permit-X11-forwarding
                permit-agent-forwarding
                permit-port-forwarding
                permit-pty
                permit-user-rc
```

此外，作为登录使用的证书对，建议满足如下几点（提升证书使用的安全性）：
1.      证书签发的生效时间区间尽量缩短（快速过期）
2.      证书的登录用户唯一（最小化签发）
3.      一次一签
4.      一机一证书

####    Principals / Critical Options / Extensions：用证书做 RBAC
OpenSSH 证书里三个字段是做访问控制（RBAC）的核心抓手，签发时即固化、不可伪造：

-   **Principals（`-n`）**：证书可登录的用户名（用户证书）或主机名（主机证书）集合。服务端要求"登录用户名命中 principals 列表"。空列表语义是"对所有用户名有效"，生产环境应避免，并配合 `AuthorizedPrincipalsFile` 做集中授权，把"角色"写进 principals（如 `n=role-dba,role-sre`）、服务端按角色放行
-   **Critical Options**：**强约束**，服务端若不认识某个 critical option 会**直接拒绝登录**（fail-closed），常用：
    -   `source-address=10.0.0.0/8,192.168.1.1`：限定证书只能从指定网段/IP 使用；
    -   `force-command="/usr/bin/backup.sh"`：无论用户敲什么命令，强制执行指定命令（做跳板/审计/受限 shell）
-   **Extensions**：**非强约束**（fail-open），服务端不认识就忽略，用于开关 SSH 功能：`permit-pty`、`permit-port-forwarding`、`permit-agent-forwarding`、`permit-X11-forwarding`、`permit-user-rc`。最小权限原则下，签发时应**按需关闭**不需要的功能（如禁止端口转发）

签发示例（最小权限 + 短时 + 限定来源）：

```bash
ssh-keygen -s ca_user \
  -I "user=pandaychen,role=sre,req=20261010-1200" \
  -n sre,root \
  -V +5m \
  -O source-address=10.0.0.0/8 \
  -O no-port-forwarding -O no-agent-forwarding -O no-x11-forwarding \
  ~/.ssh/id_ed25519.pub
```

```mermaid
flowchart LR
    REQ["用户请求登录 user=root"] --> CA["CA 按身份/角色签发证书"]
    CA --> CERT["证书: principals=[sre,root]<br/>critical: source-address, force-command<br/>ext: 仅 permit-pty"]
    CERT --> SSHD{"sshd 校验"}
    SSHD -->|"principals 含 root?"| A1[是]
    SSHD -->|"源 IP ∈ source-address?"| A2[是]
    SSHD -->|"未知 critical option?"| A3["无 → 放行<br/>有 → 拒绝"]
    A1 & A2 & A3 --> LOGIN["登录, 按 extensions 限定功能"]
```

####    主机认证
主机证书主要用于替换服务器的 Hostkey 认证，用于服务端告诉客户端，我是经由 CA 签发（认证）的合法服务器：
```text
ssh_host_ecdsa_key-cert.pub:
        Type: ecdsa-sha2-nistp256-cert-v01@openssh.com host certificate
        Public key: ECDSA-CERT 51:7e:99:5d:dc:05:9e:21:85:d1:e1:10:d3:a3:77:8a
        Signing CA: RSA d9:a2:2f:ca:f5:15:9b:9e:0b:c6:5e:4e:bb:4d:3e:fd
        Key ID: "08a093ec-cb4e-4bc2-9800-825095418397:981b88e2-a214-4075-af77-72da9600f123e"
        Serial: 0
        Valid: forever
        Principals: (none)
        Critical Options: (none)
        Extensions:
                permit-X11-forwarding
                permit-agent-forwarding
                permit-port-forwarding
                permit-pty
                permit-user-rc
```

####    Comparing X.509 properties with OpenSSH certificate
OpenSSH 证书与 `X.509` 是两种不同的证书体系，二者的区别如下图：

![diff](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/openssh/sshcert-vs-x509.png)



####    其他安全特性
由于证书的不可伪造性（Unforgeability），可以利用证书的内置字段或结构来提升证书使用的安全性。此外，OpenSSH 还支持多个 CA （公钥）共用（虽然不推荐这样配置）

##      0x03   OpenSSH Certificate With SSO（零信任方案）
CloudFlare 的 OpenSSH 实践：[Public keys are not enough for SSH security](https://blog.cloudflare.com/public-keys-are-not-enough-for-ssh-security/)，文中给出了一个非常值得借鉴的 OpenSSH 证书架构与 SSO 结合的安全登录体系。整体架构图如下：

![img](https://blog-cloudflare-com-assets.storage.googleapis.com/2019/10/Short-lived-Cert@2x.png)

图中的流程大致如下：
1.      用户发起 SSH 登录请求
2.      Cloudflare Access 的认证流程，这里可以采用 Oauth、OneLogin 等等开放的认证体系来完成，另外推荐也加入 2FA
3.      Cloudflare Access 为用户生成 JWT 票据
4.      Cloudflare CA 验证 JWT 票据，验证 ok 后请求签发新的客户端 SSH 登录证书
5.      Cloudflare CA 完成签发证书并返回
6.      日志审计
7.      此时用户可以使用 JWT 票据 +`short-lived certificates` 登录服务器（当然管理员需要实现在目标服务器上部署证书的公钥）

####    零信任短时证书：通用架构
抛开具体厂商，所有"SSO + SSH CA"方案本质都是同一个闭环：**用 SSO 认证身份 → 换取一张有效期极短（分钟级）的用户证书 → 持证登录 → 全程审计**。短时证书把"静态、长期、难吊销"的公钥，变成"动态、随用随签、自动过期"的凭证，这正是零信任"持续验证、最小权限"的落地

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户/ssh
    participant IDP as IdP (OIDC/SAML + 2FA)
    participant CA as SSH CA 服务
    participant H as 目标主机 sshd
    participant LOG as 审计/SIEM
    U->>IDP: 1. 发起登录, 完成 SSO + 2FA
    IDP-->>U: 2. 签发 JWT/id_token (含身份与角色)
    U->>CA: 3. 持 JWT 申请签发用户证书 (附带本地临时公钥)
    CA->>IDP: 4. 校验 JWT 合法性/取用户身份
    CA->>CA: 5. 按身份+角色生成 principals/options, 有效期 +5m 签发
    CA-->>U: 6. 返回 short-lived cert
    CA->>LOG: 7. 记录签发事件 (谁/何时/何角色/证书serial)
    U->>H: 8. 用 short-lived cert 登录 (sshd 信任 CA)
    H->>LOG: 9. 记录登录会话
    Note over U,H: 证书分钟级过期, 无需手工吊销, 天然最小暴露面
```

关键设计点：
1.      CA 私钥是整个体系的信任根，必须用 KMS/HSM 保护并定期轮换（见 0x04）
2.      证书有效期尽量短（分钟级），把"吊销"问题转化为"过期"问题
3.      身份与角色从 IdP 的 JWT/断言中提取，映射为证书的 principals 与 critical options
4.      签发、登录全链路审计，证书的 `key id`/`serial` 作为贯穿审计的关联键

####    典型开源/商业方案对照
| 方案 | 形态 | 身份源 | 证书有效期 | 特点 |
| ---- | ---- | ---- | ---- | ---- |
| [Teleport](https://goteleport.com/) | 开源/商业，访问代理 | OIDC/SAML/GitHub | 分钟~小时 | 内置 CA + 代理 + 会话录制，功能最全 |
| [HashiCorp Vault SSH CA](https://developer.hashicorp.com/vault/docs/secrets/ssh/signed-ssh-certificates) | 开源，Secrets Engine | Vault 鉴权后端 | 可配 | 与 Vault 权限体系打通，签发即审计 |
| [Netflix BLESS](https://github.com/Netflix/bless) | 开源，Lambda | AWS IAM/KMS | 极短 | 无状态 Lambda 签发，CA 私钥存 KMS |
| [Smallstep step-ca](https://smallstep.com/docs/step-ca/) | 开源，ACME-like CA | OIDC | 可配 | 同时支持 X.509 与 SSH 证书 |
| [Cloudflare Access](https://blog.cloudflare.com/public-keys-are-not-enough-for-ssh-security/) | 商业，边缘 | 多 IdP | 极短 | 边缘鉴权 + 短时证书 |

> 推荐：自建优先 **Teleport**（一体化、社区活跃）或 **Vault SSH CA**（已有 Vault 则无缝接入）；强调无状态/云原生可考虑 BLESS 思路。


##  0x04    Certificate 的安全性及不足

####    CA 密钥安全
虽然 OpenSSH 证书登录的方案，集中化的 CA 密钥管理简化了认证管理流程，不幸的是这同时也简化了攻击面，攻击者只许获得 CA 密钥的管理就能攻破相应机器的 SSH 登录。所以，对 CA 的保护是非常核心的一环：
1.      对 CA 的加密存储，可以使用 `KMS` 或者使用复杂的加密算法加密后存储
2.      CA 私钥的定期轮换机制

####    CA 证书安全
对 CA 证书的管理，在项目应用中主要还是加强对用户证书（User Certificate）的管理，一般按照下面的维度来实施：
1.      证书签发的生效时间区间尽量缩短（快速过期）
2.      证书的登录用户唯一（最小化签发）
3.      一次一签
4.      一机一证书
5.      证书尽可能保存在内存中，如必须落盘在本地，建议登录后立即删除

##      0x05    Certificate 的其他知识点


####    Trust On First Use
首次建立 SSH 连接时，SSH 服务器会发送其公钥以向用户标识自己的身份。用户可以接受 SSH 服务器提供的公钥，并且如果用户第一次连接到该主机，则认​​为该主机是可信的，该方案也称为 Trust On First Use 问题（与此对应的是 man in the middle 问题）

![tofu](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/openssh/ssh-certs-host-auth.png)

证书如何解决 TOFU 问题呢？参考下图流程

![tofu-cert](https://raw.githubusercontent.com/pandaychen/pandaychen.github.io/master/blog_img/openssh/ssh-certs-host-certs.png)

####    证书吊销：KRL（Key Revocation List）
短时证书把大部分吊销需求转化为"等它过期"，但仍有需要**主动吊销**的场景（私钥泄露、员工离职、误签发）。OpenSSH 提供两种机制：

-   `RevokedKeys`（`sshd_config`）：指向一个吊销公钥/证书的文件
-   **KRL**：一种紧凑的二进制吊销列表，可按 **CA + serial 区间**、按 **key id** 或按 **具体公钥** 吊销，体积远小于逐条列举，适合大规模签发场景

```bash
# 生成/更新 KRL：按 serial 吊销某 CA 下的若干证书
ssh-keygen -k -f /etc/ssh/revoked.krl -s ca_user.pub revoked_serials.txt
# 追加吊销
ssh-keygen -k -u -f /etc/ssh/revoked.krl -s ca_user.pub more.txt
# 校验某证书是否已被吊销
ssh-keygen -Q -f /etc/ssh/revoked.krl ~/.ssh/id_ed25519-cert.pub
```

```bash
# /etc/ssh/sshd_config
RevokedKeys /etc/ssh/revoked.krl
```

吊销在登录校验链中的位置（承接 0x0A 的逐字段校验）：

```mermaid
flowchart TB
    LOGIN["证书登录请求"] --> CAV{"CA 验签通过?"}
    CAV -->|否| REJ["拒绝"]
    CAV -->|是| KRL{"证书在 KRL/RevokedKeys 中?<br/>(按 serial / key id / 公钥)"}
    KRL -->|是| REJ
    KRL -->|否| VALID{"有效期 & principals & options?"}
    VALID -->|否| REJ
    VALID -->|是| OK["放行"]
```

> KRL 需要分发到每台 sshd（配置管理/定时同步），这与"短时证书尽量少依赖吊销"的理念互补：优先缩短有效期，KRL 作为应急兜底

####    OpenSSH Certificate With Ldap
[HashiCorp Vault SSH CA and Sentinel](https://medium.com/hashicorp-engineering/hashicorp-vault-ssh-ca-and-sentinel-79ea6a6960e5)

##  0x06    参考
-       [How Uber, Facebook, and Netflix Do SSH](https://gravitational.com/blog/how_uber_netflix_facebook_do_ssh/)
-   [How to SSH Properly](https://gravitational.com/blog/how-to-ssh-properly/)
-   [Public keys are not enough for SSH security](https://blog.cloudflare.com/public-keys-are-not-enough-for-ssh-security/)
-   [If you’re not using SSH certificates you’re doing SSH wrong](https://smallstep.com/blog/use-ssh-certificates/)
-   [Upgrade Your SSH Key to Ed25519](https://medium.com/risan/upgrade-your-ssh-key-to-ed25519-c6e8d60d3c54)
-   [使用 openssh 证书认证](https://wooyun.js.org/drops/%E4%BD%BF%E7%94%A8OpenSSH%E8%AF%81%E4%B9%A6%E8%AE%A4%E8%AF%81.html)
-   [Blessing your SSH at Lyft](https://eng.lyft.com/blessing-your-ssh-at-lyft-a1b38f81629d)
-   [Scalable and secure access with SSH](https://engineering.fb.com/security/scalable-and-secure-access-with-ssh/)
-   [Introducing the Uber SSH Certificate Authority](https://medium.com/uber-security-privacy/introducing-the-uber-ssh-certificate-authority-4f840839c5cc)
-   [Netflix-bless](https://github.com/Netflix/bless)
-   [HashiCorp Vault SSH CA and Sentinel](https://medium.com/hashicorp-engineering/hashicorp-vault-ssh-ca-and-sentinel-79ea6a6960e5)
-   [Signed SSH Certificates](https://www.vaultproject.io/docs/secrets/ssh/signed-ssh-certificates.html#known-issues)
-   [SSH Certificate Authentication](https://docs.banyansecurity.io/docs/securing-private-resources/ssh-servers/cert-auth/)
-   [SSH Certificates: How Do OpenSSH Certificates Compare to X.509?](https://goteleport.com/blog/x509-vs-openssh-certificates/)
-   [SSH Certificates Security](https://goteleport.com/blog/ssh-certificates/)
-   [Comparing SSH Keys - RSA, DSA, ECDSA, or EdDSA?](https://goteleport.com/blog/comparing-ssh-keys/)
-   [SSH Handshake Explained](https://goteleport.com/blog/ssh-handshake-explained/)
-   [Teleport Authentication with Certificates](https://goteleport.com/docs/architecture/authentication/)

转载请注明出处，本文采用 [CC4.0](http://creativecommons.org/licenses/by-nc-nd/4.0/) 协议授权
