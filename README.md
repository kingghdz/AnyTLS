# AnyTLS 一键安装脚本

基于 [sing-box](https://sing-box.sagernet.org/) 部署 AnyTLS 服务端的交互式安装脚本。脚本会检查所需组件，必要时使用 APT 安装；若系统已有兼容版本的 `sing-box`，会复制其可执行文件到独立目录，否则下载安装官方稳定版。

> **测试状态：**脚本已通过 Bash 语法检查。AMD64 沙盒中已验证 sing-box 下载与摘要校验、配置校验和本地 AnyTLS 数据传输；尚未完整实测服务器安装、Let's Encrypt 签发与续期，也未在 ARM64 上实机测试。请先在测试环境使用。

## 支持环境

- Debian / Ubuntu，使用 systemd 和 APT
- AMD64（x86_64）或 ARM64（aarch64），不支持 32 位 ARM
- root 权限、可用的网络连接
- 已解析到服务器公网 IPv4 的域名
- TCP 80 未被占用，供 Let's Encrypt standalone 验证使用
- 防火墙和云安全组允许 TCP 80 以及 AnyTLS 服务端口（默认 8443）

脚本当前只监听 IPv4，不会自动修改防火墙或停止现有 Web 服务。如果 Nginx、Apache 等已占用 TCP 80，请勿直接运行；需要自行选择适合现有环境的证书验证方式。

## 安装

先下载并检查脚本，再执行：

```bash
curl -fL https://raw.githubusercontent.com/kingghdz/AnyTLS/main/install-anytls.sh -o install-anytls.sh
less install-anytls.sh
chmod +x install-anytls.sh
sudo ./install-anytls.sh
```

根据提示输入域名和用于证书通知的邮箱。也可以通过环境变量运行：

```bash
sudo DOMAIN=your.example.com EMAIL=you@example.com PORT=8443 ./install-anytls.sh
```

将示例域名和邮箱替换成自己的信息。`PORT` 为可选参数，默认 `8443`；必须确保该 TCP 端口未被占用并已在防火墙和云安全组中放行。

## 客户端配置

安装后，查看生成的 sing-box **出站配置片段**：

```bash
sudo cat /etc/sing-box-anytls/client-outbound.json
```

将其中的 AnyTLS 出站配置合并到你已有的 sing-box 客户端配置，并按照客户端的路由规则选择该出站。它是配置片段，不是包含本地入站和路由规则的完整客户端配置。

配置文件包含密码，应妥善保管，不要公开分享。客户端需要信任服务器证书，并使用配置中的域名进行 TLS 验证。

## 服务管理

```bash
sudo systemctl status sing-box-anytls
sudo systemctl restart sing-box-anytls
sudo journalctl -u sing-box-anytls -e
```

安装后请检查证书自动续期机制是否启用，例如：

```bash
systemctl list-timers --all | grep certbot
```

续期仍需要满足 certbot standalone 的验证条件，包括 TCP 80 可用且外部可访问。脚本会安装 certbot deploy hook，在证书成功续期后重启正在运行的 AnyTLS 服务。实际续期行为取决于系统安装的 certbot 版本和定时配置，应在部署后验证。

## 文件位置

| 路径 | 用途 |
| --- | --- |
| `/etc/sing-box-anytls/config.json` | 服务端配置，含密码 |
| `/etc/sing-box-anytls/client-outbound.json` | 客户端出站配置片段，含密码 |
| `/usr/local/lib/sing-box-anytls/sing-box` | 本脚本使用的独立二进制副本 |
| `/etc/systemd/system/sing-box-anytls.service` | systemd 服务单元 |
| `/etc/letsencrypt/renewal-hooks/deploy/sing-box-anytls-restart` | 证书续期后的重启钩子 |

安装脚本会拒绝覆盖上述已存在的受管理文件。若安装中途失败，已创建的文件和证书不会自动回滚；请先检查日志和备份，再人工处理。独立二进制副本不会随系统中已有的 sing-box 自动更新。

## 安全说明

- 服务以 root 运行，以便读取 Let's Encrypt 私钥；脚本为 systemd 服务启用了部分沙盒限制。请限制系统访问并及时维护软件。
- 下载的发布包通过 GitHub 发布元数据中的 SHA-256 摘要校验；摘要与文件来自同一发布渠道，并非独立签名验证。
- AnyTLS 端口向可访问网络开放后，持有密码的客户端可以使用服务。请保护客户端配置，必要时结合防火墙限制来源。
- 请遵守所在地法律、服务商条款及网络使用政策。
