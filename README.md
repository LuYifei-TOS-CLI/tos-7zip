# 7-Zip for TerraMaster TOS

使用 `7zz` 创建、校验和解压缩归档。上游开发者为 Igor Pavlov，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-7zip/releases)

在要归档的目录中运行下面的命令，将 `资料` 替换为你的目录。解压命令将内容写入单独的 `解包目录`。

```sh
7zz a 资料备份.7z ./资料
7zz t 资料备份.7z
7zz x -o解包目录 资料备份.7z
```

## 隐私与来源

归档和解压在 TNAS 上执行，会按命令读取文件并写入归档或解压目录。压缩包可能包含原始文件名和文件内容。该包从上游归档提取静态版 `7zzs`，安装后使用命令 `7zz`。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://7-zip.org) · [对应上游源码](https://github.com/ip7z/7zip/tree/26.06)
