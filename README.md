# ISAAC 公共资源库

供 ISAAC 所有用户共用的资料、软件与工具资源仓库，由维护者统一整理和发布。

## 发布与下载方式

参考鹭岛书阁的存储方式：**实际文件放在 GitHub Releases，资源目录与文件存储分开管理，客户端下载可通过 GitHub 镜像完成。**

- **Releases**：存放资料、软件安装包、压缩包等实际文件，不把大文件提交到 Git 历史。
- **资源目录**：整理名称、分类、版本、说明、文件大小、SHA-256 与对应的 Release 附件地址。
- **ISAAC 客户端**：接入后展示统一资源目录，下载指定附件并校验文件，镜像失效时切换下载线路。
- **维护者凭据**：只用于维护和发布，不向普通用户分发，也不写入仓库或客户端。

## 上传第一批文件

1. 打开本仓库的 [Releases](https://github.com/geanlen9-ui/isaac-resources/releases)。
2. 编辑 `b0001` 资源包，将待发布文件作为附件上传。
3. 为资源记录名称、分类、版本、说明和 SHA-256，供后续接入 ISAAC 的资源目录使用。
4. 后续可继续使用新的资源包标签，例如 `b0002`、`b0003`。已被客户端引用的附件应保持稳定。

建议按“资料 / 软件 / 工具”组织资源；各文件保留自己的来源及许可说明。

仓库现已提供 `catalog.json` 与连接测试文件。维护流程见 [PUBLISHING.md](PUBLISHING.md)。客户端需使用包含共享资源功能的新版 ISAAC；现有安装版需另行更新。

## 参考

- [鹭岛书阁保留源码副本](https://github.com/Fliskey/XMUHub)
- [GitHub Releases 说明](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
