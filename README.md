# openpgpkey.ericterminal.com

`ericterminal.com` 的 OpenPGP Web Key Directory (WKD, Advanced Method) 静态站点与公钥展示页。

## 目录结构

- `.well-known/openpgpkey/ericterminal.com/policy`：WKD 策略标识文件
- `.well-known/openpgpkey/ericterminal.com/hu/1mep61dgdmxpbtekihyjhm69izo5tzmw`：`ericterminal@ericterminal.com` 对应的二进制公钥环（OpenPGP v4 + LibrePGP v5 + OpenPGP v6）
- `pgp.asc`：OpenPGP v4 (RFC 4880) · Ed25519 主力签名与混合加密公钥（ASCII Armor）
- `pgp-ed448.asc`：LibrePGP v5 · Ed448 + Kyber-1024 / X448 后量子混合加密公钥（ASCII Armor）
- `pgp-v6.asc`：OpenPGP v6 (RFC 9580) · Ed448 + X448 下一代标准公钥（ASCII Armor）
- `index.html`：根路径公钥展示页
- `_headers`：Cloudflare Pages 跨域与 MIME 类型配置

## Cloudflare Pages 配置

- **框架预设**：`None`
- **构建命令**：留空
- **构建输出目录**：`/`

## 更新密钥备忘

```bash
# 导出完整 ASCII Armor 公钥
gpg --armor --export DDFFBE9D6D4ADA9CD70BC36D8C9DD07C93EDF17F > pgp.asc
gpg --armor --export 81DCFE4D6FAB6E70AC1ADDF1BD0AB3DFB9FA1221A87E05D443FF9995FA980F8B > pgp-ed448.asc
sq cert export --cert DEE1A767391516497F28943C7F3FD95BB59F94D3FFDB84D24CE1A85BEBBF1C02 > pgp-v6.asc

# 导出 WKD 二进制公钥环（仅保留 ericterminal@ericterminal.com UID，合并 v4/v5 与 v6）
{
  gpg --no-armor --export-options export-minimal --export '<ericterminal@ericterminal.com>'
  sq keyring filter --experimental --userid 'Eric-Terminal <ericterminal@ericterminal.com>' --prune-certs pgp-v6.asc
} > .well-known/openpgpkey/ericterminal.com/hu/1mep61dgdmxpbtekihyjhm69izo5tzmw
```
