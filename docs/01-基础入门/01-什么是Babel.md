# Babel 是什么？

## 概述

Babel 是一个 JavaScript 编译器，主要用于将 ECMAScript 2015+ 代码转换为向后兼容的 JavaScript 版本，以便能够运行在当前和旧版本的浏览器或其他环境中。

## Babel 能做什么？

- **语法转换**：将 ES6+ 语法转换为 ES5
- **Polyfill 注入**：为目标环境添加缺失的功能
- **代码转换**：通过插件机制实现自定义转换逻辑
- **源码转换**：支持 JSX、TypeScript 等语法

## 一个简单的例子

**输入代码：**

```javascript
const greeting = (name) => `Hello, ${name}!`;
```

**输出代码：**

```javascript
var greeting = function(name) {
  return "Hello, " + name + "!";
};
```

## 下一步

现在你已经了解了 Babel 的基本概念，接下来让我们深入学习 Babel 的核心原理。

**下一章：**[核心概念](./02-核心概念.md)
