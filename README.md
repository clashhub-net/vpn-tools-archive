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

- [推荐机场](#推荐机场)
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

- [机场导航站](https://nav.clashvip.net)
- [用户社区](https://bbs.clashhub.net)

---

## 订阅转换工具

| 工具名称 | 特点 | 链接 |
|----------|------|------|
| **ACL4SSR** | 免费，规则丰富 | [在线使用](https://acl4ssr-sub.github.io/) |
| **subconverter** | 多格式支持 | [GitHub](https://github.com/tindy2013/subconverter) |

---

## 规则集资源

| 规则名称 | 说明 | 链接 |
|----------|------|------|
| **Loyalsoldier** | 综合规则 | [GitHub](https://github.com/Loyalsoldier/clash-rules) |
| **ACL4SSR** | Clash规则集 | [GitHub](https://github.com/ACL4SSR/ACL4SSR) |

---

## 配置模板

`yaml
port: 7890
socks-port: 7891
mode: Rule

proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - Auto
  - name: Auto
    type: url-test
    proxies: []
    url: 'http://www.gstatic.com/generate_204'
    interval: 300

rules:
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
`

---

## 节点测速

| 工具 | 链接 |
|------|------|
| Speedtest | [访问](https://speedtest.net) |
| Netflix检测 | [Netflux](https://netflux.netlify.app/) |

---

## 常见问题

Q: 订阅转换失败？检查链接是否有效，尝试其他工具。

---

## License

[CC BY-NC-SA 4.0](LICENSE) - 2026

---

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a> |
  <a href="https://clash-for-windows.net">CFW官网</a>
</p>