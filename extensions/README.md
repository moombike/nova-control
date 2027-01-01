# Nova 扩展包

扩展包是数据包（JSON），不是 APK，不需要安装，也不会进入应用更新流程。
应用内「设置 → 扩展包」可在线安装、粘贴 GitHub 仓库链接安装、导入扩展码。

## 目录结构

```
extensions/
  index.json                  # 扩展索引
  aurora-gold/manifest.json   # 一个主题扩展
  sparkle-motion/manifest.json # 一个动画扩展
  calm-winter/manifest.json   # 一个装饰扩展
```

`index.json`：

```json
{
  "version": 1,
  "extensions": [
    {
      "id": "aurora-gold",
      "name": "极光·金",
      "version": "1.0.0",
      "type": "theme",
      "description": "金蓝极光主题",
      "manifest": "https://raw.githubusercontent.com/USER/REPO/main/extensions/aurora-gold/manifest.json"
    }
  ]
}
```

## manifest.json 字段

- `id`：唯一标识，安装包会以它区分扩展
- `name`、`version`、`description`、`author`：展示信息
- `type`：`theme` 主题 / `animation` 动画 / `effect` 装饰
- `minAppVersion`：可选，低于该版本会拒绝安装
- `theme.colors`：主题颜色变量（`accent1/2/3`、`bg`、`fg`、`muted`、`surface1/2/surfaceSolid`、`navbg`、`line`、`glassSoft`、`glassStrong`、`bgGrad`、`scrim`、`shadow`）
- `theme.radius`、`theme.blur`、`theme.cover`：圆角、模糊和封面渐变
- `animation.speed`：动画倍率，范围 0.5–2
- `animation.transition.mode`：`fade` / `slide` / `zoom` / `sparkle`
- `decor.colors.dark` / `decor.colors.light`：雪花粒子颜色，格式 `r,g,b`

扩展包只允许声明式颜色和参数，不执行任意脚本。启用扩展后：
- 主题和动画同一类型只保留一个生效；
- 装饰类可同时启用；
- 无动画、省电、低性能、减少动画模式下仍会自动降级。
