# VPN工具与资源存档

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/clashhub-net/vpn-tools-archive.svg?style=flat-square)](https://github.com/clashhub-net/vpn-tools-archive/stargazers)
[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)

> VPN工具与资源存档 - 订阅转换、规则集、配置模板、节点测速工具一站式解决方案
> 
> 持续更新中 | 最后更新: 2026-03-27

**中文** | **[English](README_EN.md)**

---

## 目录

- [订阅转换工具](#订阅转换工具)
- [规则集资源](#规则集资源)
- [配置模板](#配置模板)
- [节点测速工具](#节点测速工具)
- [常见问题](#常见问题)

---

## 推荐机场

| 名称 | 特点 | 价格 | 链接 |
|------|------|------|------|
| [**ClashVIP**](https://clashvip.net) | 高性价比，全协议支持 | ¥15/月起 | [官网](https://clashvip.net) |
| [**ClashHub**](https://clashhub.net) | 专线优化，游戏加速 | ¥20/月起 | [官网](https://clashhub.net) |
| [**CFW官方节点站**](https://clash-for-windows.net) | 官方推荐，稳定可靠 | ¥25/月起 | [官网](https://clash-for-windows.net) |

### 机场对比导航

- [ClashVIP导航站](https://nav.clashvip.net) - 多机场价格对比
- [ClashHub社区](https://bbs.clashhub.net) - 用户评价与测速

---

## 订阅转换工具

### 在线工具

| 工具名称 | 特点 | 链接 |
|----------|------|------|
| **ACL4SSR** | 免费使用，规则丰富 | [在线使用](https://acl4ssr-sub.github.io/) |
| **subconverter** | 支持多种格式，功能强大 | [GitHub](https://github.com/tindy2013/subconverter) |
| **Pharos Hub** | 界面友好，操作简单 | [在线使用](https://sub.v1.mk/) |

### 自托管部署

`ash
docker run -d -p 25500:25500 -v /path/to/config:/config tindy2013/subconverter:latest
`

### 支持的格式

Clash / Surge / Quantumult X / Shadowrocket / v2rayN / sing-box

---

## 规则集资源

### Clash 规则集

| 规则名称 | 说明 | 链接 |
|----------|------|------|
| **Loyalsoldier** | 综合规则，包含广告拦截 | [GitHub](https://github.com/Loyalsoldier/clash-rules) |
| **ACL4SSR** | 适配Clash的规则集 | [GitHub](https://github.com/ACL4SSR/ACL4SSR) |
| **blackmatrix7** | iOS规则合集 | [GitHub](https://github.com/blackmatrix7/ios_rule_script) |

### 规则配置示例

`yaml
rule-providers:
  reject:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt"
    path: ./ruleset/reject.yaml
    interval: 86400

rules:
  - RULE-SET,reject,REJECT
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
`

---

## 配置模板

### 基础配置模板

`yaml
port: 7890
socks-port: 7891
allow-lan: false
mode: Rule

proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - Auto
      - 香港节点
      - 日本节点
  - name: Auto
    type: url-test
    proxies: []
    url: 'http://www.gstatic.com/generate_204'
    interval: 300

rules:
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
`

### 广告拦截配置

`yaml
rules:
  - DOMAIN-KEYWORD,adserver,REJECT
  - DOMAIN-SUFFIX,doubleclick.net,REJECT
`

---

## 节点测速工具

### 在线测速网站

| 网站名称 | 功能 | 链接 |
|----------|------|------|
| **Speedtest** | 全球节点测速 | [访问](https://speedtest.net) |
| **Fast** | Netflix推荐测速 | [访问](https://fast.com) |

### 流媒体解锁检测

| 流媒体平台 | 检测网站 | 说明 |
|------------|----------|------|
| **Netflix** | [Netflux](https://netflux.netlify.app/) | 检测解锁等级 |
| **Disney+** | [官网测试](https://disneyplus.com) | 直接访问 |
| **ChatGPT** | [ChatGPT](https://chat.openai.com) | API可用性 |

---

## DNS解决方案

`yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  nameserver:
    - 223.5.5.5
    - 119.29.29.29
  fallback:
    - 8.8.8.8
    - 1.1.1.1
`

---

## 常见问题

### Q: 订阅转换失败怎么办？

1. 检查订阅链接是否有效
2. 确认节点协议是否匹配
3. 尝试使用其他转换工具

### Q: 规则不生效？

1. 确认规则格式正确
2. 检查规则优先级
3. 更新到最新规则集

---

## 客户端推荐

| 平台 | 推荐工具 | 下载 |
|------|----------|------|
| Windows | [Clash for Windows](https://clash-for-windows.net) | [下载](https://clash-for-windows.net/download) |
| macOS | [Clash for Windows Mac版](https://clash-for-windows.net) | [下载](https://clash-for-windows.net/download) |
| Android | [Clash for Android](https://github.com/Kr328/ClashForAndroid) | [下载](https://github.com/Kr328/ClashForAndroid/releases) |
| iOS | Shadowrocket | App Store |

---

## License

[CC BY-NC-SA 4.0](LICENSE) - 2026

---

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a> |
  <a href="https://clash-for-windows.net">CFW官网</a> |
  <a href="https://nav.clashvip.net">机场导航</a>
</p>