# 维护 ISAAC 公共资源

所有用户读取本仓库 `main/catalog.json` 的同一份目录。实际资料、安装包或工具附件存放在本仓库 Releases；不要把大文件提交到 Git 历史。

## 添加资源

1. 打开 Releases，编辑资源包 `b0001`，将文件作为附件上传。后续资源包可使用 `b0002` 等稳定标签。
2. 从 Release 附件复制下载链接。
3. 在本机计算文件大小及 SHA-256，例如 PowerShell：

```powershell
(Get-Item -LiteralPath 'C:\资料\使用说明.pdf').Length
(Get-FileHash -LiteralPath 'C:\资料\使用说明.pdf' -Algorithm SHA256).Hash.ToLowerInvariant()
```

4. 编辑仓库 `catalog.json`，在 `resources` 数组中增加记录：

```json
{
  "id": "my-guide",
  "name": "使用说明.pdf",
  "category": "document",
  "description": "资料内容说明",
  "version": "1.0",
  "size": 12345,
  "sha256": "填写实际文件的64位小写SHA-256",
  "url": "https://github.com/geanlen9-ui/isaac-resources/releases/download/b0001/my-guide.pdf"
}
```

示例中的大小、摘要和附件地址必须替换成实际值。仓库现有 `connection-check` 记录可以作为完整的真实示例。

5. 提交目录更新后，在含“共享资源”功能的 ISAAC 新版客户端中打开“个人 → 常用功能 → 共享资源”，点击“刷新目录”。客户端会显示更新后的目录；GitHub CDN 可能有短暂缓存。

## 目录约定

- 顶层结构为 `{"schemaVersion":1,"resources":[...]}`。
- `id` 唯一且稳定，最多80个ASCII字母、数字、短横线或下划线。同一资源换版本可保留 ID，更新 version、size、sha256 与 url。
- `category` 为 `document`（资料）、`software`（软件）或 `tool`（工具）。
- 文件名最多180个UTF-16单位，且UTF-8编码不超过255字节，不含路径分隔符、Windows保留文件名或尾部空格/句点；description 最多4000个UTF-16单位，version 最多80个。
- `size` 是实际字节数，范围为1至2147483648；SHA-256 为64位小写十六进制。
- `url` 只允许本仓库的 HTTPS Release 附件地址，不带凭据、查询参数或片段。
- 目录最多2000项、2 MiB。原文件更新时发布新附件和新摘要，保留已有下载地址对应的字节。
- 仓库已有的连接测试文件仅用于验证下载流程，可以在实际资源准备好后从目录中移除。

## 下载流程

客户端下载目录时使用 GitHub 官方 HTTPS 来源并保留本机缓存；文件依次尝试 ghfast.top、gh-proxy.com 与 GitHub 直连。只有大小与目录中的 SHA-256 都一致时才保存为可打开文件。下载本身不携带维护者令牌或学校登录会话。

本仓库不自动授予附件统一许可；每个资料或软件保留自身来源及许可说明。

Windows 新通道沿用已有的静态系统代理与代理例外配置；本次不增加 PAC/WPAD 自动配置功能。下载时若本地同名文件已变化，重新下载会在校验新文件后另行保留原件，再保存新文件。
