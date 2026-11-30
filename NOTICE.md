# 第三方资源声明

[English](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/NOTICE.en.md)

`overrides/resourcepacks/CNFullTextures-CC.zip` 是分发包携带的可分发合并包，同样以 CC BY-SA 4.0 分发；实例本身使用不入库的全量包 `TNFulltextures.zip`。包内 `CREDITS.txt` 列出署名，`LICENSES/MIT.txt` 与 `LICENSES/CC-BY-SA-4.0.txt` 为许可原文与再分发要求。来源为 Backport Everything 1.12-1.12.2 v1.8（CC BY-SA 4.0）与 ModernityExtra 的 main、addition、fix 子包（MIT），未包含 Modernity、ModernityExtra 的 adjunct 子包与 FFD 附加包。


## 包含来源

| 资源包 | 作者 | 许可 | 条目 |
|---|---|---|---|
| Backport Everything 1.12-1.12.2 v1.8 | samfortyseven | CC BY-SA 4.0 | 2060 |
| ModernityExtra（main、addition、fix 子包） | RuiXuqi | MIT | 1490 |
| 本包自制：34 份汉化补充与 9 张 ironchest 贴图 | — | 随本包 | 43 |

按路径逐条对账，包内 3593 条素材全部有归属，没有来源不明的条目。不再随包的模组（AtlasLib、Celeritas Dynamic Lights、Loliasm、WanionLib）遗留的汉化条目已剔除。

MIT 素材保留原始许可；CC BY-SA 4.0 素材再分发时需要署名并以相同方式共享。许可证原文存放在 `docs/licenses/`：`ModernityExtra-MIT.txt`、`Backport-Everything-CC-BY-SA-4.0.txt`。Backport Everything 的部分素材来自 Qwuiblington 的 actually correct 1.14 texture backport。Minecraft 原版素材版权归 Mojang Studios，随包用于游戏内显示。

`assets/futuremc/textures/block/netherite_block.png` 是给 `ironchest-netherite` 的兼容贴图，取自 Farmer's Future Delight 的同名素材，只在该模组引用 `futuremc:block/netherite_block` 时生效。

## 未纳入的素材

以下素材因许可不兼容或缺少许可文件，未进入分发包，当前没有引入计划；如后续使用，需要先取得授权或改用许可兼容的替代素材。

| 资源包 | 作者 | 原因 |
|---|---|---|
| FFD Additional Resource Pack 1.2 (Minecraft 1.12.2) | xy177 | 未附许可文件 |
| Modernity Adjunct 改版 | RuiXuqi 等 | LGPL-2.1，与整包 CC BY-SA 4.0 不兼容 |
| Fabric Chests 材质 | anner | GPL-3.0，与整包 CC BY-SA 4.0 不兼容 |

Modernity-f3 3.10.3 采用 LGPL-3.0-only，与整包 CC BY-SA 4.0 不兼容，未引入；对应的原版贴图覆盖由 Backport Everything 提供。


## 随包嵌入的模组

分发包里以下模组以 jar 形式嵌入 `client-overrides/mods/`：

| 模组 | 版本 | 许可 | 来源 |
|---|---|---|---|
| Clear My Background | 1.0.4-1.12.2 | MIT | https://github.com/RuiXuqi/ClearMyBackground |
| Tinkers Alloying Addon Replant (TAIGARR) | beta-1.0.2 | GPL-3.0 | https://gitee.com/peter20050526/taigarr |
| Dynamic Surroundings（Outlands 重建版） | 4.0.0 | MIT | https://github.com/FCLCQ/DynamicSurroundings |
| OreLib（Outlands 修复版） | 3.6.0.2-fix | MIT | https://github.com/FCLCQ/OreLib |
| Key Binding API shim | 1.3.3.3 | MIT（本包自制，未使用 Key Binding Patch 代码） | 随包提供 |

Clear My Background、Dynamic Surroundings、OreLib 与 TAIGARR 的许可见 `docs/licenses/` 下对应文件；TAIGARR 以 GPL-3.0 分发，对应源码可从 Gitee 仓库取得，jar 未修改。Tinkers' Evolution 自 1.1.10 起由上游发布于 CurseForge，分发包改为按下载地址引入、不再嵌入；许可为 MIT 变体（Good, not Evil），许可原文随上游项目提供。

## 光影包

| 光影包 | 来源 | 许可 |
|---|---|---|
| Mellow 3.5 | https://modrinth.com/shader/BUxf36AP | MIT |

Mellow 3.5 不随仓库与分发包提供，请从上面的地址自行下载后放入 `shaderpacks/`；SHA-1 `9c309a5170ae555990cf2adfde71c7ac755f560c` 对应该版本，许可为 MIT，原文见 `docs/licenses/Mellow-MIT.txt`。默认不启用光影，在视频设置的着色器页面选择后生效；模组侧由 Actinium 提供着色器管线。
