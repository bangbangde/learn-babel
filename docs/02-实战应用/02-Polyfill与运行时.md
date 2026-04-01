# Polyfill 与运行时

## @babel/plugin-transform-runtime

该插件可以复用 Babel 的辅助函数，减小代码体积。

**安装：**

```bash
npm install --save-dev @babel/plugin-transform-runtime
npm install @babel/runtime
```

**配置：**

```json
{
  "plugins": [
    [
      "@babel/plugin-transform-runtime",
      {
        "corejs": 3,
        "helpers": true,
        "regenerator": true
      }
    ]
  ]
}
```

## Polyfill 策略对比

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| `useBuiltIns: false` | 不自动注入 polyfill | 手动引入 |
| `useBuiltIns: "entry"` | 在入口处注入所有需要的 polyfill | 应用程序 |
| `useBuiltIns: "usage"` | 按需注入 polyfill | 库开发 |

> 💡 **最佳实践**：对于应用项目，推荐使用 `useBuiltIns: "usage"` + `corejs: 3`；对于库项目，推荐使用 `@babel/plugin-transform-runtime`。

## 下一步

**下一章：**[生产环境配置实践](./03-生产环境配置实践.md)
