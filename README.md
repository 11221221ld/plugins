# plugins

个人 Claude Code 插件市场。在 MsKit / Claude Code 里添加市场时填：

```
11221221ld/plugins
```

## 插件

| 插件 | 说明 |
| --- | --- |
| `senior-dev` | 高级开发工程师工作方式：规划 → 增量实现 → 交付清单，含代码自检与错误恢复纪律 |

## 加新插件

1. 建目录 `plugins/<名称>/`，里面放 `.claude-plugin/plugin.json` 和 `skills/<名称>/SKILL.md`。
2. 在根目录 `.claude-plugin/marketplace.json` 的 `plugins` 数组里加一条，`source` 写 `./plugins/<名称>`。
3. 提交推送，客户端里点同步即可看到。
