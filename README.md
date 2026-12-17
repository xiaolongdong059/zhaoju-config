# 找剧 App 远程配置

`config.json` 由 APP 启动时 / 打开分享面板时自动拉取（多镜像并行，取 `version` 最大的一份，本地有缓存）。

改配置 = 改 `config.json` → `version` 加 1 → push 到 main → 调一次 jsDelivr 刷新：

```
https://purge.jsdelivr.net/gh/xiaolongdong059/zhaoju-config@main/config.json
```

字段：

- `version`：整数，每次改动必须比上次大（否则旧镜像的配置不会被覆盖）
- `quark_url`：夸克网盘分享链接（必须 https://pan.quark.cn/ 开头，否则忽略）
- `share_text`：系统分享时的文案前缀
- `share_tip`：分享面板副标题
- `quota_title` / `quota_desc`：额度不足提醒弹窗的标题 / 说明
- `quota_prompt`：额度不足时是否弹分享提醒（true/false）
