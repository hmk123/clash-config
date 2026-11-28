<div align="center">

# Clash 配置模板

**开箱即用的 mihomo / Clash.Meta 配置，含分流规则与订阅接入示例**

[![规则](https://img.shields.io/badge/rules-400%2B-blue)](configs/clash-config.yaml)
[![内核](https://img.shields.io/badge/kernel-mihomo-green)](https://github.com/MetaCubeX/mihomo)
[![许可](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

---

### 🚀 需要现成节点？

**稳定高速 · 全球节点 · 流媒体解锁 · 一键订阅**

### [👉 点此注册，即刻畅享](https://qiaomimi.de/#/register?code=bkMedjlH)

<sub>通过上方链接注册后，你在使用服务的同时也能支持本仓库的持续维护。</sub>

---

</div>

## 这是什么

一个纯配置文件仓库，不含任何程序二进制，也不代理任何流量。它提供：

- 一份结构完整、可直接改用的 mihomo 配置模板
- 常用分流规则（国内外分流、广告拦截、流媒体解锁）
- 订阅接入方式与常见客户端的配置路径说明

## 快速开始

### 1. 准备订阅链接

你需要一个 Clash / mihomo 格式的订阅地址。如果还没有，可以通过[上方链接](https://qiaomimi.de/#/register?code=bkMedjlH)获取。

### 2. 套用配置

```bash
git clone https://github.com/<你的用户名>/clash-config.git
cd clash-config
cp configs/clash-config.yaml ~/.config/mihomo/config.yaml
```

然后编辑 `~/.config/mihomo/config.yaml`，把 `proxy-providers` 里的 `url` 换成你自己的订阅地址：

```yaml
proxy-providers:
  subscription:
    type: http
    url: "https://你的订阅地址"
```

### 3. 启动

```bash
mihomo -d ~/.config/mihomo
```

图形客户端用户可以直接把 `configs/clash-config.yaml` 导入客户端，各平台路径见 [docs/客户端配置路径.md](docs/客户端配置路径.md)。

## 仓库结构

```
clash-config/
├── configs/
│   ├── clash-config.yaml        # 主配置模板（订阅接入版）
│   ├── clash-config-local.yaml  # 本地节点版（手填节点）
│   └── rules.yaml               # 分流规则片段
├── docs/
│   ├── 快速开始.md
│   ├── 客户端配置路径.md
│   └── 常见问题.md
└── LICENSE
```

## 配置要点

| 项目 | 说明 |
| --- | --- |
| 混合端口 | `mixed-port: 7890`，同时支持 HTTP 与 SOCKS5 |
| 控制面板 | `external-controller: 127.0.0.1:9090`，可接 Yacd / MetaCubeXD |
| 分流模式 | `mode: rule`，按规则匹配，未命中走 `MATCH` 兜底 |
| DNS | 已开启 `enhanced-mode: fake-ip`，减少 DNS 泄漏 |
| 规则集 | 使用 `rule-providers` 远程加载，自动更新 |

## 常见问题

**订阅更新后节点没变化？**
在客户端里手动刷新订阅，或重启内核。`proxy-providers` 的 `interval` 控制自动更新频率。

**部分网站打不开？**
先在控制面板里把该域名切到直连试试。如果是规则误判，在 `rules` 顶部加一条 `DOMAIN-SUFFIX,example.com,DIRECT`。

更多见 [docs/常见问题.md](docs/常见问题.md)。

## 说明

- 本仓库仅提供配置文件，不提供任何代理服务，也不对第三方服务作任何可用性承诺。
- 配置模板可自由修改分发，遵循 [MIT](LICENSE)。
- 请在遵守当地法律法规的前提下使用网络工具。

---

<div align="center">
<sub>

需要节点？[👉 点此注册](https://qiaomimi.de/#/register?code=bkMedjlH)

</sub>
</div>
