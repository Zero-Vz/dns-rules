# DNS 完整规则集

## 介绍
这个仓库包含了一份全面的 DNS 服务器域名和 IP 段规则集，适用于 mihomo/clash-meta 等工具。该规则集旨在确保 DNS 查询永远直连，避免误伤，同时支持主流的 DoH 和 DoT 服务。

## 特点
- **全面覆盖**：包含国内外主流公共 DNS 服务提供商的域名和 IP 地址。
- **支持 DoH 和 DoT**：涵盖支持加密传输的 DNS 服务。
- **运营商 DNS**：包含国内主要运营商（中国移动、中国联通、中国电信）的 DNS 服务器地址。
- **自动更新**：通过 GitHub 的 raw 文件链接，确保规则集的实时更新。

## 使用方法
1. **保存文件**  
   将 `dns-complete.yaml` 文件保存到本地。
2. **引用规则集**  
   在 mihomo 配置文件中引用这个规则集：
   ```yaml
   rule-providers:
     dns-servers:
       type: http
       behavior: classical
       format: yaml
       interval: 86400
       url: "https://raw.githubusercontent.com/Zero-Vz/dns-rules/main/dns-complete.yaml"
   ```
   
4. **应用规则**  
   在 `rules` 部分使用这个规则集：
   ```yaml
   rules:
     - RULE-SET,dns-servers,DIRECT
   ```

## 文件链接
- **GitHub 原始链接**：[https://github.com/Zero-Vz/dns-rules/blob/main/dns-complete.yaml](https://github.com/Zero-Vz/dns-rules/blob/main/dns-complete.yaml)
- **Raw 文件链接**：[https://raw.githubusercontent.com/Zero-Vz/dns-rules/main/dns-complete.yaml](https://raw.githubusercontent.com/Zero-Vz/dns-rules/main/dns-complete.yaml)
- **CDN 加速链接**（可选）：[https://cdn.jsdelivr.net/gh/Zero-Vz/dns-rules@main/dns-complete.yaml](https://cdn.jsdelivr.net/gh/Zero-Vz/dns-rules@main/dns-complete.yaml)

## 贡献
如果你发现任何遗漏的主流 DNS 服务提供商，或者有任何改进建议，请提交 Pull Request 或 Issue。你的贡献将帮助我们不断完善这个规则集。

## 许可
本项目采用 [MIT 许可证](LICENSE)。

## 国内 IP 分离列表（IPv4 / IPv6）

`cnipv4.list`（IPv4）与 `cnipv6.list`（IPv6）由 GitHub Actions 每天 06:00（UTC+8）从 [DustinWin/ruleset_geodata](https://github.com/DustinWin/ruleset_geodata) 所使用的 `DustinWin/geoip` `cnip.list` 自动重新拆分并提交；上游无变化时不产生提交。

- IPv4：`https://raw.githubusercontent.com/Zero-Vz/dns-rules/main/cnipv4.list`
- IPv6：`https://raw.githubusercontent.com/Zero-Vz/dns-rules/main/cnipv6.list`
- 手动触发：仓库 Actions 页 `Split CN IP rules (IPv4 / IPv6)` → Run workflow

mihomo 引用示例（`format: text`，注意 `behavior` 为 `ipcidr`）：

```yaml
rule-providers:
  大陆地址v4:
    type: http
    behavior: ipcidr
    format: text
    url: "https://raw.githubusercontent.com/Zero-Vz/dns-rules/main/cnipv4.list"
  大陆地址v6:
    type: http
    behavior: ipcidr
    format: text
    url: "https://raw.githubusercontent.com/Zero-Vz/dns-rules/main/cnipv6.list"
```

```yaml
rules:
  - RULE-SET,大陆地址v6,国内V6出口,no-resolve
  - RULE-SET,大陆地址v4,国内V4出口,no-resolve
```
