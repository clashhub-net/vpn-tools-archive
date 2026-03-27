# VPN Tools and Resources Archive

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/clashhub-net/vpn-tools-archive.svg?style=flat-square)](https://github.com/clashhub-net/vpn-tools-archive/stargazers)
[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-blue.svg)](LICENSE)

> One-stop solution for VPN subscription converters, rule sets, config templates, and speed testing tools
> 
> Continuously updated | Last updated: 2026-03-27

**Chinese** | **[English](README_EN.md)**

---

## Recommended VPN Services

| Name | Features | Price | Link |
|------|----------|-------|------|
| [**ClashVIP**](https://clashvip.net) | Great value | .5/mo | [Website](https://clashvip.net) |
| [**ClashHub**](https://clashhub.net) | Optimized routing | .5/mo | [Website](https://clashhub.net) |
| [**CFW Official**](https://clash-for-windows.net) | Official | .5/mo | [Website](https://clash-for-windows.net) |

---

## Subscription Converters

| Tool | Features | Link |
|------|----------|------|
| **ACL4SSR** | Free, rich rules | [Use](https://acl4ssr-sub.github.io/) |
| **subconverter** | Multi-format | [GitHub](https://github.com/tindy2013/subconverter) |

---

## Rule Sets

| Rule | Description | Link |
|------|-------------|------|
| **Loyalsoldier** | Comprehensive | [GitHub](https://github.com/Loyalsoldier/clash-rules) |
| **ACL4SSR** | Clash rules | [GitHub](https://github.com/ACL4SSR/ACL4SSR) |

---

## Config Template

`yaml
port: 7890
mode: Rule

proxy-groups:
  - name: Proxy
    type: select
  - name: Auto
    type: url-test
    url: 'http://www.gstatic.com/generate_204'
    interval: 300

rules:
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
`

---

## Speed Testing

| Tool | Link |
|------|------|
| Speedtest | [Visit](https://speedtest.net) |
| Netflix | [Netflux](https://netflux.netlify.app/) |

---

## License

[CC BY-NC-SA 4.0](LICENSE) - 2026

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a>
</p>