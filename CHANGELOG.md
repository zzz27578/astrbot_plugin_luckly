# Changelog

## 5.5.0-Pro - 2026-12-02

本次更新完成对 AstrBot `4.30.0` 的纯净适配与仓库元信息统一。

### 更新公告

- 移除已弃用的 `@register` 装饰器并改为显式导入消息组件，消除导入期 `DeprecationWarning`。
- `metadata.yaml` 统一 `repo` 为实际仓库地址 `https://github.com/zzz27578/astrbot_plugin_luckly`，递增版本至 `5.5.0-Pro`，设置 `astrbot_version: ">=4.30.0,<5"`，并补充 `short_desc` 与 `links`。
- 同步主程序 `VERSION` 与 WebUI 页面展示版本号及仓库链接为 `5.5.0-Pro` / `astrbot_plugin_luckly`。
- 精简旧版事件兼容探测代码，统一使用 AstrBot 4.30 标准 `event.get_group_id()`、`event.get_self_id()` 与 `event.is_admin()` 接口，并补充 `terminate()` 生命周期回收 WebUI 子进程。
- `_conf_schema.json` 在严格保留全部现有配置键名、层级与默认值的前提下，为次级/高级对象分组启用 AstrBot 4.30 默认折叠（`"collapsed": true`）。

## 5.4.2-Pro - 2026-05-04

本次更新新增了 QQ 合并转发气泡能力，用于将插件内的系统消息切换为 OneBot v11 下的转发气泡展示，并补齐了运行配置开关与插件内部统一发送封装。

### 更新公告

- 新增 `enable_forward_bubble` 运行配置开关，可在 AstrBot 管理面板中直接启用或关闭 QQ 合并转发气泡。
- 插件主类现已接收 `config: AstrBotConfig`，并将配置保存到 `self.config`，与最新版 AstrBot 插件配置注入方式保持一致。
- 新增可复用方法 `send_forward_bubble(event, content_list, sender_name="系统通知", uin=机器人QQ号)`，便于插件其他位置统一调用转发气泡。
- 当开关开启时，系统文本消息与普通消息链会自动封装为 `Node` 转发气泡发送；关闭时继续保持原有普通发送方式。
- 已增加事件级发送包装，避免与框架原有 `forward_threshold` 自动长文本合并逻辑形成重复气泡。
- 菜单、帮助与管理员系统提示已完成接入，可直接作为本次功能的调用示例与测试入口。

### 兼容说明

- 合并转发气泡依赖 AstrBot 的 `Node` 组件，适配目标为 OneBot v11（QQ）。
- 私聊场景不会强制改为转发气泡，避免影响原有私聊管理与验证流程。

## 5.4.1-Pro - 2026-05-02

本次更新以稳定性修复和命令体验优化为主，重点补齐了签到、命令前缀、管理员权限和多群决斗的几个实际问题。

### 更新公告

- 命令前缀解析已放宽，不再强制要求 `/luck` 后必须带空格。
- 现在 `/luck签到`、`/luck 签到`、`luck签到`、`luck 签到` 都可以正常触发签到。
- `global_settings.prefix` 自定义前缀已真正接入命令网关，不再只有配置没有效果。
- 签到实际回包已补齐“末尾名言”逻辑，群内真实签到与 WebUI 预览保持一致。
- 一言逻辑支持优先使用自定义词库，网络获取失败时会自动优雅降级，不再直接缺失。
- `admin_settings.use_native_admin` 已接入兼容式原生管理员判断，不再只认 `extra_admin_qqs`。
- 决斗等待状态已改为按群隔离，多群同时发起决斗不会再互相覆盖。
- WebUI 新建空白方案或内置模板方案时，已修复 `desc` 未初始化导致的后端报错。
- 功能牌、启用/停用、公开决斗、追加投入等分支已统一使用网关透传的命令串，减少硬编码 `/luck` 带来的解析偏差。

### 关联 Issue

- #1 多群同时发起决斗时全局 PENDING_DUEL 会互相覆盖
- #2 `admin_settings.use_native_admin` 配置项没有实际生效
- #3 新建空白或内置模板方案时 WebUI 后端会抛出 `UnboundLocalError`
- #4 `global_settings.prefix` 自定义前缀配置未被命令网关使用
