# 贡献指南

[English](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/CONTRIBUTING.en.md)

## 可以提交的内容

- 模组版本更新：附上新版本的文件名、SHA-1 与来源链接，`mods-manifest.json` 与 `pack-sources.json` 会同步更新
- 配置修正：说明改动的配置项、游戏内表现与验证方式
- GroovyScript 脚本：说明脚本对应的配方或词条，附上游戏内验证结果
- 资源包与语言：说明来源与许可，许可不兼容的素材不接收
- 文档修正：错别字、过期版本号、失效链接

## 流程

1. 先开 issue 说明要改什么，附环境信息与日志片段。
2. 改完后在 pull request 中列出改动的文件与验证方式：进入游戏、触发对应内容、说明结果。
3. 涉及模组增删时，同时更新 `mods-list.txt`、`mods-manifest.json`、`pack-sources.json` 与 `docs/MODS.md`。

## 发布

有改动就先发预发布版本（Pre-release），正文只保留「变更」与「校验」两节，格式如下：

````markdown
## 变更

- 说明改了什么、为什么改、涉及哪个模组或文件

## 校验

SHA-256 `附件 sha256`
````

同一版本当天继续有改动时，往「变更」里追加条目，重传附件并把「校验」换成新附件的 sha256。安装方式、模组清单与已知限制写在 README 与 `docs/` 里，不重复进发布正文。

预发布转为正式版（Latest）需要同时满足两条：

- 基线是 Outlands 当天最后一版。Outlands 按日期命名，当天后续构建依次加 `-2`、`-3`、`-4` 后缀，因此必须等该日期结束后，核对 nexus 的 `<release>` 确认当天没有再发新构建。核对命令：`curl -sS https://nexus.jsdu.cn/repository/top/outlands/outlands/maven-metadata.xml`。
- 在该 Outlands 版本上实测通过：进入世界、模组全部加载、匠魂与资源包内容正常、日志无报错。

任一条件不满足时保持预发布。

## 不接收

- 只改文档措辞、不改变信息的批量格式化
- 未说明来源或许可的素材
- 与本整合包目标无关的功能扩展
