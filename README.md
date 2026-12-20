# Monifactory 简体中文任务书（Beta 0.14.1）

为 **Monifactory Beta 0.14.1**（Minecraft 1.20.1 · Forge）制作的任务书汉化补丁。

Monifactory 从 0.14 起暂时移除了任务书本地化支持，任务文本改回了硬编码英文。本补丁：

- 以 Monifactory **0.13.8 官方社区简体中文任务翻译**（`kubejs/assets/ftbquests/lang/zh_cn.json`）为基础；
- 按任务 ID 与文本对齐迁移到 **0.14.1** 的 15 个任务章节（902 个任务），保留全部任务 ID、依赖关系与结构；
- 对 0.14.1 新增或改写的文本（新章节、新任务、EMI 教程、元素周期表等）进行补充翻译；
- 共替换 **3100+ 处文本**，剩余英文仅 `Pipez`、`Ctrl + C，Ctrl + V` 等专有名词/按键名。

## 安装

1. 找到 Monifactory 的游戏目录（里面有 `mods`、`config` 文件夹的那一层）。  
   - HMCL 启用了版本隔离时，路径通常是 `.minecraft/versions/Monifactory/`。
2. **先备份**原来的 `config/ftbquests` 文件夹。
3. 把本仓库的 `config/ftbquests` 覆盖到游戏目录的 `config/ftbquests`。
4. 进游戏：`选项 → 语言 → 简体中文`。
5. 建议搭配模组汉化资源包（本仓库不包含，避免重复分发）：
   - 青青方块汉化资源包：<https://qqmc.com/modpack/monifactory/>（`qqmc-zh_cn-monifactory.zip`，放进 `resourcepacks/` 并在游戏内启用）
   - 或 CFPA 社区汉化资源包：<https://github.com/CFPAOrg/Minecraft-Mod-Language-Package/releases>（下载 `1-20` 版本）
6. 如果任务书仍是英文，请完全退出并重新启动游戏（联机时任务文本来自服务端，需把 `config/ftbquests` 也同步到服务端后重启）。

也可以直接下载 Releases 中的 `Monifactory-Beta-0.14.1-zh_cn-quests.zip`，解压到游戏目录覆盖即可。

## 兼容性

- 适用于 **Monifactory Beta 0.14.1（普通模式 / Normal）**，Minecraft 1.20.1 Forge。
- 困难 / 专家模式使用不同的 `genesis.snbt` 等覆盖文件，本补丁只保证普通模式任务文本完整。
- 整合包更新后任务文件可能变动，请先备份，或等待对应版本的汉化更新。
- 原整合包本身有两处文本导出错误（`<openpyxl.worksheet.formula.ArrayFormula ...>`），已替换为 `（此处原文内容缺失）`。

## 翻译说明与 AI 使用披露

- 0.13.8 的基础译文来自 Monifactory 官方 Weblate 社区译者（人工翻译）。
- 0.14.1 新增/改写的约 286 条去重文本使用了 **AI 辅助翻译**（opencode / DeepSeek V4.1 Flash），另有少量人工修正；全部文本经过脚本校验（SNBT 结构、格式代码、数字、占位符、JSON 富文本结构）。AI 翻译可能存在错译或生硬之处，欢迎提交 PR 勘误。
- 本补丁只修改任务文本，不改变任何任务 ID、进度、配方或游戏逻辑。

## 许可证与鸣谢

- 本补丁基于 [Omicron-Industries/Monifactory](https://github.com/Omicron-Industries/Monifactory) 的任务文件与 0.13.8 官方中文翻译制作，遵循 **LGPL-3.0** 许可证，见 `LICENSE`。
- 模组/指南汉化资源包来自 **青青方块（qqmc.com）** 与 **CFPA 简体中文模组汉化项目**（CC BY-NC-SA 4.0），本仓库不包含其文件。
- 详细鸣谢见 `CREDITS.md`。
