# 洛克王国世界 Codex 桌宠

这里收集基于《洛克王国世界》宠物形象制作的 Codex 桌宠包。

## 已收录

- [迪莫](dimo/)：基于迪莫制作的 Codex 自定义桌宠。
- [帽兜娃娃](maodou-wawa/)：基于帽兜娃娃制作的 Codex 自定义桌宠。
- [月牙雪熊](crescent-snow-bear/)：基于月牙雪熊制作的 Codex 自定义桌宠。
- [异色恶魔狼](shiny-demon-wolf/)：基于异色恶魔狼制作的 Codex 自定义桌宠。

## 使用方式

将对应宠物目录复制到 Codex 的自定义宠物目录中：

```powershell
Copy-Item -Recurse -Force .\dimo "$env:USERPROFILE\.codex\pets\dimo"
```

然后在 Codex 中选择对应的自定义桌宠。

## 目录格式

每个宠物目录包含：

- `pet.json`：Codex 自定义桌宠配置。
- `spritesheet.webp`：桌宠动画图集。

图集使用 Codex 桌宠布局：`1536x1872`，单元格尺寸 `192x208`，透明背景。

## 说明

这是非官方的同人桌宠资源包。《洛克王国世界》及相关角色形象归其权利方所有。
