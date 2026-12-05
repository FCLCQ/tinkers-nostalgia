# 工匠怀古

[English](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/README.en.md)

在 Minecraft 1.12.2 上体验高版本内容的 Outlands 整合包，匠魂怀古(匠魂2)作为玩法核心。适用于希望继续留在匠魂2、同时想体验高版本方块、生物、村庄与下界内容的玩家。  
整合包使用维护的分支与新式优化，代替停止维护或已经过时的模组。

## 模组清单

完整分类清单见 [MODS.md](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/docs/MODS.md)，按加载器与前置、匠魂体系、向下移植、农业与食物、世界与冒险、界面与信息、视觉与音效、优化与修复、其他九类列出，每项包含版本与作用。

## 仓库内容

- `overrides/config/` 模组配置，按实例收录 173 个文件（缓存与首次启动生成的文件不入库）
- `overrides/groovy/` GroovyScript 脚本
- `overrides/resourcepacks/CNFullTextures-CC.zip` 可分发资源包，来源与许可见包内 `CREDITS.txt` 与 `LICENSES/`；实例实际使用的是不入库的全量包 `TNFulltextures.zip`
- `mods-list.txt`、`mods-manifest.json` 模组清单与哈希
- `pack-sources.json` 模组的下载地址和哈希
- `tools/build_pack.py` 打包脚本
- 光影包不随仓库与分发包提供，Mellow 3.5 的来源与 SHA-1 见 [NOTICE.md](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/NOTICE.md)，许可原文在 `docs/licenses/Mellow-MIT.txt`
- [从 Cleanroom 迁移至 Outlands](https://github.com/users/FCLCQ/projects/1)

## 安装

需要能够运行 [Outlands](https://github.com/Project-Outlands/Outlands) 的启动器。  
可用启动器见 [LAUNCHERS.md](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/docs/LAUNCHERS.md)。

1. 从 [Releases](https://github.com/FCLCQ/tinkers-nostalgia/releases) 下载 `.mrpack` 并导入启动器。`modrinth.index.json` 以下载地址与哈希列出 63 个模组，另外 3 个没有公开下载页的模组随包嵌入 `client-overrides/mods/`，合计 66 个；`client-overrides/` 还内含配置、脚本与资源包，根目录带 `LICENSE` 与中英文两份第三方声明。
2. 导入后把实例版本切到 Outlands，具体版本见 `mods-manifest.json` 的 `loaderVersion`。mrpack 的 `dependencies` 只能声明 `minecraft`，不会自动安装 Outlands。
3. 手动搭建：新建 Outlands 实例，按 `mods-list.txt` 安装模组，把 `overrides/` 下的目录复制到实例根目录。

## 本地打包

```bash
python3 tools/build_pack.py --mods /path/to/instance/mods --out dist --version 26.11.28
```

生成 `dist/TinkersNostalgia-<版本>.mrpack`，结构与启动器导出的包一致；包内名称是 `[OTL]工匠怀古`，文件名用 ASCII 以便作为 Releases 附件。模组与光影写进 `modrinth.index.json` 的 `files`，下载地址与哈希取自 `pack-sources.json`；该文件没有覆盖的模组默认不进入分发包，需要时加 `--with-offline`，脚本会从 `--mods` 指向的实例目录按 `mods-manifest.json` 的 SHA-1 校验后嵌入 `client-overrides/mods/`。配置、脚本与资源包只取 git 跟踪的文件，`splash.properties`、`shaders.properties`、`outlands_load_timings.dat` 与 `*.dat` 缓存不进入分发包。需要整体 zip 时加 `--format zip`。分发包的 `licenses/` 取自 `docs/licenses/`。

## 脚本

`overrides/groovy/` 按 `preInit/`、`init/`、`postInit/` 分阶段。改完先 `/gs check`，再用 `Ctrl + R` 或 `/gs reload` 热重载；`init/` 里的材料注册无法热重载，需要重启客户端。

## 参与

已知问题见 [KNOWN-ISSUES.md](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/docs/KNOWN-ISSUES.md)。问题反馈使用仓库的 issue 模板，附版本、日志与复现步骤；安全相关问题按 [SECURITY.md](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/.github/SECURITY.md) 私下报告；提交改动的流程与要求见 [CONTRIBUTING.md](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/CONTRIBUTING.md)。

## 许可

作者编写的脚本、工具与文档采用 MIT 许可证，见 `LICENSE`。资源包采用 CC BY-SA 4.0，第三方材质来源与条款见 [NOTICE.md](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/NOTICE.md)。

整合包作者：枫川瑠初晴(FCLCQ)  
开发协助：DeepSeek Harness  
模组与资源包版权归各自作者。
