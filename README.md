# DNS 完整规则集

## 介绍
这个仓库包含了一份全面的 DNS 服务器域名和 IP 段规则集，适用于 mihomo/clash-meta 等工具。该规则集旨在确保 DNS 查询永远直连，避免误伤，同时支持主流的 DoH 和 DoT 服务。

## 特点
- **全面覆盖**：包含国内外主流公共 DNS 服务提供商的域名和 IP 地址。
- **支持 DoH 和 DoT**：涵盖支持加密传输的 DNS 服务。
- **运营商 DNS**：包含国内主要运营商（中国移动、中国联通、中国电信）的 DNS 服务器地址。
- **自动更新**：通过 CDN 加速，确保规则集的实时更新。

## 使用方法
1. **保存文件**  
   将 `dns-complete.yaml` 文件保存到本地。
2. **引用规则集**  
   在 mihomo 配置文件中引用这个规则集：
   ```yaml
   rule-providers:
     dns-servers:
       type: http
       behavior: domain
       format: yaml
       interval: 86400
       url: "https://cdn.jsdelivr.net/gh/yourusername/your-repo-name@main/dns-complete.yaml"
   ```
3. **应用规则**  
   在 `rules` 部分使用这个规则集：
   ```yaml
   rules:
     - RULE-SET,dns-servers,DIRECT
     - AND,DST-PORT,53,NETWORK,UDP,DIRECT
     - AND,DST-PORT,853,NETWORK,TCP,DIRECT
   ```

## 贡献
如果你发现任何遗漏的主流 DNS 服务提供商，请提交 Pull Request 或 Issue，我会及时更新规则集。

## 许可
本项目采用 [MIT 许可证](LICENSE)。

---

希望这个描述能帮助你更好地介绍你的 GitHub 仓库！如果有任何其他需求，请随时告诉我。
