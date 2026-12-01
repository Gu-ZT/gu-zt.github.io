---
title: Magic Code Group
date: 2026-01-22
tags: [ VitePress, Component, Code Group ]
---

<script setup>
import CheckBox from '@theme/components/elements/CheckBox.vue'
</script>

# Magic Code Group

## 为什么做这个组件

VitePress 自带的 `:::code-group` 用来切换多个文件很方便，但点 Tab 切换时内容是生硬跳变的。如果我想对比同一段代码的重构前后（比如从 Java 21 简化到 Java 25，或者从普通写法改成异步写法），直接切过去很难一眼看出哪几行变了。

**Magic Code Group** 就是为了解决这个需求写的自定义组件：保持 VitePress 原生代码块的外观和指令习惯，底层接入 `shiki-magic-move`，让切换 Tab 时的代码增删改带上平滑的过渡动画。

## 实现方式

### 1. 自定义容器语法

通过 `markdown-it-container` 扩展了一个 `:::magic-code-group` 容器，写法和 VitePress 原生 `:::code-group` 保持一致：

````markdown
:::magic-code-group

```ts [main.ts]
console.log('Hello World')
```

```js [utils.js]
function add(a, b) {
  return a + b
}
```
:::
````

### 2. Markdown 解析（config.mts）

在 [config.mts](https://github.com/Gu-ZT/gu-zt.github.io/docs/.vitepress/config.mts) 里拦截 `:::magic-code-group` 容器，把里面的各个 fence 代码块提取出来：

- **语言识别**：从 fence info 里解析语言名（如 `ts`、`js`）
- **标签名解析**：提取 `[filename]` 作为 Tab 标题
- **行号配置**：
  - `:line-numbers` - 显示行号
  - `:no-line-numbers` - 隐藏行号
  - `:line-numbers=10` - 指定起始行号

提取完成后把数组序列化成 JSON，再转成十六进制字符串挂到 `<MagicCodeGroup files-data="...">` 上。选 Hex 编码主要是为了省心——代码里经常有双引号、单引号、尖括号和反斜杠，直接塞进 HTML 属性很容易破坏模板解析，转成纯十六进制字符最安全。

```typescript
const jsonStr = JSON.stringify(codeBlocks)
const base64Data = Buffer.from(jsonStr).toString('hex')
return `<MagicCodeGroup files-data="${base64Data}">`
```

### 3. Vue 组件渲染（MagicCodeGroup.vue）

[MagicCodeGroup.vue](https://github.com/Gu-ZT/gu-zt.github.io/docs/.vitepress/theme/components/MagicCodeGroup.vue) 收到 `files-data` 后在前端完成解码与高亮渲染：

**数据解码**
```javascript
function decodeHex(hex) {
  const bytes = new Uint8Array(hex.length / 2)
  for (let i = 0; i < hex.length; i += 2) {
    bytes[i / 2] = parseInt(hex.substr(i, 2), 16)
  }
  return new TextDecoder('utf-8').decode(bytes)
}
```

渲染部分的核心逻辑：
- 用 `shiki` 按当前代码块实际用到的语言按需创建高亮器（避免一次性加载所有语言包拖慢页面），并联动 VitePress 的亮/暗主题切换；
- 用 `shiki-magic-move` 在切换 Tab 时计算 Token 差异并播放 600ms 过渡动画；
- 自己补了一层行号栏、复制按钮以及行高亮 / Diff / Focus / Warning / Error 遮罩层，尽量对齐 VitePress 原生代码块的样式和交互细节。

## 依赖技术

- **markdown-it-container** - 扩展自定义 Markdown 容器
- **Shiki** - 语法高亮
- **shiki-magic-move** - 代码 Token 级切换动画
- **Vue 3** / **VitePress**

## 使用示例与效果对比

下面每组都把 `:::magic-code-group` 和 VitePress 原生 `:::code-group` 放在一起，方便对照效果。

### 基础用法

````markdown
:::magic-code-group

```typescript [config.ts]
export default {
  title: 'My App',
  version: '1.0.0'
}
```

```javascript [index.js]
import config from './config'

console.log(config.title)
```

:::
````

:::magic-code-group

```typescript [config.ts]
export default {
  title: 'My App',
  version: '1.0.0'
}
```

```javascript [index.js]
import config from './config'

console.log(config.title)
```

:::

````markdown
:::code-group

```typescript [config.ts]
export default {
  title: 'My App',
  version: '1.0.0'
}
```

```javascript [index.js]
import config from './config'

console.log(config.title)
```

:::
````

:::code-group

```typescript [config.ts]
export default {
  title: 'My App',
  version: '1.0.0'
}
```

```javascript [index.js]
import config from './config'

console.log(config.title)
```

:::

### 带行号与起始行控制

````markdown
:::magic-code-group

```ts:line-numbers=10 [utils.ts]
function calculate(x: number, y: number) {
  return x + y
}
```

```js:no-line-numbers [simple.js]
console.log('No line numbers')
```

:::
````

:::magic-code-group

```ts:line-numbers=10 [utils.ts]
function calculate(x: number, y: number) {
  return x + y
}
```

```js:no-line-numbers [simple.js]
console.log('No line numbers')
```

:::

````markdown
:::code-group

```ts:line-numbers=10 [utils.ts]
function calculate(x: number, y: number) {
  return x + y
}
```

```js:no-line-numbers [simple.js]
console.log('No line numbers')
```

:::
````

:::code-group

```ts:line-numbers=10 [utils.ts]
function calculate(x: number, y: number) {
  return x + y
}
```

```js:no-line-numbers [simple.js]
console.log('No line numbers')
```

:::

## 处理流程

```mermaid
graph LR
    A[Markdown 文件] --> B[markdown-it 解析]
    B --> C[提取代码块信息]
    C --> D[JSON 序列化]
    D --> E[十六进制编码]
    E --> F[MagicCodeGroup 组件]
    F --> G[解码数据]
    G --> H[Shiki 高亮]
    H --> I[渲染展示]
    I --> J[用户交互]
```

## ~~待实现~~ 已实现指令

### 概览

:::magic-code-group
```js{4} [Highlight]
export default {
  data () {
    return {
      msg: 'Highlighted!'
    }
  }
}
```

```js:no-line-numbers {4} [Highlight]
export default {
  data () {
    return {
      msg: 'Highlighted!'
    }
  }
}
```

```js [Focus]
export default {
  data () {
    return {
      msg: 'Focused!' // [!code focus]
    }
  }
}
```

```js:no-line-numbers [Focus]
export default {
  data () {
    return {
      msg: 'Focused!' // [!code focus]
    }
  }
}
```

```js [Diff]
export default {
  data () {
    return {
      msg: 'Removed' // [!code --]
      msg: 'Added' // [!code ++]
    }
  }
}
```

```js:no-line-numbers [Diff]
export default {
  data () {
    return {
      msg: 'Removed' // [!code --]
      msg: 'Added' // [!code ++]
    }
  }
}
```

```js [Error|Warning]
export default {
  data () {
    return {
      msg: 'Error', // [!code error]
      msg: 'Warning' // [!code warning]
    }
  }
}
```

```js:no-line-numbers [Error|Warning]
export default {
  data () {
    return {
      msg: 'Error', // [!code error]
      msg: 'Warning' // [!code warning]
    }
  }
}
```
:::

### <CheckBox checked/> 在代码块中实现行高亮
````markdown
:::code-group
```js{4}
export default {
  data () {
    return {
      msg: 'Highlighted!'
    }
  }
}
```
:::
````
:::code-group
```js{4}
export default {
  data () {
    return {
      msg: 'Highlighted!'
    }
  }
}
```
:::
````markdown
:::magic-code-group
```js{4}
export default {
  data () {
    return {
      msg: 'Highlighted!'
    }
  }
}
```
:::
````
:::magic-code-group
```js{4}
export default {
  data () {
    return {
      msg: 'Highlighted!'
    }
  }
}
```
:::
### <CheckBox checked/> 代码块中聚焦
````markdown
:::code-group
```js
export default {
  data () {
    return {
      msg: 'Focused!' // [!!code focus]
    }
  }
}
```
:::
````
:::code-group
```js
export default {
  data () {
    return {
      msg: 'Focused!' // [!code focus]
    }
  }
}
```
:::
````markdown
:::magic-code-group
```js
export default {
  data () {
    return {
      msg: 'Focused!' // [!!code focus]
    }
  }
}
```
:::
````

:::magic-code-group
```js
export default {
  data () {
    return {
      msg: 'Focused!' // [!code focus]
    }
  }
}
```
:::
### <CheckBox checked/> 代码块中的颜色差异
````markdown
:::code-group
```js
export default {
  data () {
    return {
      msg: 'Removed' // [!!code --]
      msg: 'Added' // [!!code ++]
    }
  }
}
```
:::
````
:::code-group
```js
export default {
  data () {
    return {
      msg: 'Removed' // [!code --]
      msg: 'Added' // [!code ++]
    }
  }
}
```
:::
````markdown
:::magic-code-group
```js
export default {
  data () {
    return {
      msg: 'Removed' // [!!code --]
      msg: 'Added' // [!!code ++]
    }
  }
}
```
:::
````
:::magic-code-group
```js
export default {
  data () {
    return {
      msg: 'Removed' // [!code --]
      msg: 'Added' // [!code ++]
    }
  }
}
```
:::
### <CheckBox checked/> 高亮“错误”和“警告”
````markdown
:::code-group
```js
export default {
  data () {
    return {
      msg: 'Error', // [!!code error]
      msg: 'Warning' // [!!code warning]
    }
  }
}
```
:::
````
:::code-group
```js
export default {
  data () {
    return {
      msg: 'Error', // [!code error]
      msg: 'Warning' // [!code warning]
    }
  }
}
```
:::
````markdown
:::magic-code-group
```js
export default {
  data () {
    return {
      msg: 'Error', // [!!code error]
      msg: 'Warning' // [!!code warning]
    }
  }
}
```
:::
````
:::magic-code-group
```js
export default {
  data () {
    return {
      msg: 'Error', // [!code error]
      msg: 'Warning' // [!code warning]
    }
  }
}
```
:::

## 几点实现上的注意点

- **装饰层独立于动画 DOM**：`shiki-magic-move` 切换时内部节点会重新定位，所以行高亮、Diff 和 Focus 背景层是单独叠在下面的（切换期间先隐藏 400ms 再淡入），否则动画过程中行背景会跟着乱跑。
- **代码内容对齐原生**：目前支持了行高亮、focus、diff（`++` / `--`）、`warning` 和 `error`，平时写教程对比演进过程基本够用了。
