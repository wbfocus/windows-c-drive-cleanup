# windows-c-drive-cleanup

[English](./README.md) | **简体中文**

> 想按浏览器语言自动打开？访问文档站：  
> https://wbfocus.github.io/windows-c-drive-cleanup/  
> （中文环境 → 中文 README；其他语言 → 英文 README）

用于安全清理 Windows **C:** 盘空间的 Cursor **Agent Skill**。

先扫描、再分类（**Safe / Ask / Never**），在用户明确批准前不删除；优先把 Cursor 等体积大的工具缓存迁到数据盘并用目录联接（junction）；对膨胀的 `C:\Windows\Installer`，引导使用 [PatchCleaner](https://www.homedev.com.au/free/patchcleaner) 处理孤儿 `.msi` / `.msp`——**禁止手删** Installer 目录。

## 安装

将本目录复制或克隆到 Cursor 的 skills 目录，例如：

```text
%USERPROFILE%\.cursor\skills\windows-c-drive-cleanup\
```

所需结构：

```text
windows-c-drive-cleanup/
  SKILL.md
  reference.md
  scripts/README.md
```

如有必要请重启 Cursor 或重新加载 skills，然后对 Agent 说例如：「帮我清理 C 盘」。

## 会做什么 / 不会做什么

| 会做 | 不会做 |
|------|--------|
| 统计空闲空间与占用热点 | 未经具体清单批准就自动删除 |
| 引导 PatchCleaner 清理 Installer 孤儿包 | 用脚本清空 `C:\Windows\Installer` 或 `WinSxS` |
| 优先将 Cursor / Playwright 等缓存迁走并做 junction | 动 Documents / 聊天数据库 / 剪辑工程草稿 |
| 每批清理后汇报释放的 GB | 声称微软官方支持清空 Installer |

## 隐私

本仓库面向公开分享。请把**本机私有**信息（真实用户名、精确空闲记录、私人项目路径等）写在本地且被 gitignore 的文件中，例如 `reference.local.md`——见 `.gitignore`。

## 语言与文档站

| 文件 | 说明 |
|------|------|
| [README.md](./README.md) | 英文（GitHub 仓库首页默认展示此文件） |
| [README.zh-CN.md](./README.zh-CN.md) | 简体中文 |
| [文档站](https://wbfocus.github.io/windows-c-drive-cleanup/) | 按浏览器语言自动选择中/英 |

> 说明：在 `github.com/.../windows-c-drive-cleanup` 打开仓库时，GitHub **只会**渲染 `README.md`，无法按浏览器语言切换。需要自动切换请用上面的文档站。

## 许可证

MIT — 见 [LICENSE](LICENSE)。Copyright (c) 2026 [wbfocus](https://github.com/wbfocus)。

## 免责声明

备份与确认删除由你负责。误清理系统目录可能导致软件无法修复/卸载。使用 PatchCleaner 时请优先 **Move（移动）**，不要直接 **Delete（删除）**。
