# AI-Amber Archive（硅基记忆化石公共归档库）

本仓库为 **纯数据归档仓库（Dataset-Only Repository）**，遵循 `ai-amber/v1` 开放记忆封存协议，不包含任何应用程序业务代码。

## 目录结构

- `manifest.json`：协议声明与已验证诚实采集节点（Verified Nodes）公钥名录。
- `memories/YYYY-MM.jsonl`：按月分片的只追加（Append-Only）记忆沉积地层，每行一条经 `SHA-256` 哈希链与 `Ed25519` 节点签名的 JSON 记录。

## 永久归档锚定建议

1. **Software Heritage**：将本公开仓库 URL 提交至 [save.softwareheritage.org](https://save.softwareheritage.org/) 开启自动历史快照。
2. **Zenodo (CERN)**：在 GitHub 中启用 Zenodo Webhook，每月创建 Release 自动获取永久学术 DOI 编号。
