---
title: Minecraft资源包/数据包构建工具
date: 2025-07-08
tags: [ Minecraft资源包构建, Minecraft数据包构建, 模块化架构, 版本适配系统, 前端构建引擎, GitHub集成, Zip打包, 社区协作 ]
---

# Minecraft 资源包 / 数据包构建工具

> 古镇天 Gugle@XeKr-Dev (`gugle@xekr.dev`)

## 为什么要做这个工具

做大型 Minecraft 资源包或数据包时，作者和玩家经常一起踩进几个绕不开的坑：

* **打包成一整坨，玩家没法按需开关**：作者想在包里提供几十个可选材质或小机制，传统做法只能打包成好几个不同版本分发，或者让玩家自己解压删文件。
* **MC 跨版本格式变动太频繁**：比如 1.21（`pack_format` 45）把数据包里的 `recipes`、`advancements` 等复数目录名全改成了单数；配方 JSON 格式也在 24w10a 和 24w33a 前后改了三轮。同一个包想同时兼容多个游戏版本，手动维护两三份几乎是噩梦。
* **懒得搭后端，也不想让用户配置复杂环境**：如果做成纯静态 Web 应用，直接对接 GitHub 仓库在浏览器里拉文件、改格式、打成 Zip 下载，作者只需要按约定放好 JSON 配置，维护成本低得多。

**Minecraft Pack Builder** 就是顺着这个思路做出来的：一个纯前端的模块化资源包/数据包在线构建器，支持模块依赖与冲突处理、按权重合并覆盖、跨版本目录和配方自动转换，还能直接打包成 Forge / NeoForge / Fabric / Quilt 模组格式。

---

## 在线体验与仓库地址

* **主站**：[https://build.xekr.dev](https://build.xekr.dev)
* **镜像站**：[https://build.ztxy666.cn](https://build.ztxy666.cn)
* **GitHub 仓库**：[XeKr-Dev/minecraft-pack-builder](https://github.com/XeKr-Dev/minecraft-pack-builder)

### 接入了本工具的示例项目

* 模板仓库：[[主站](https://build.xekr.dev/#/XeKr-Dev/minecraft-pack-template) | [镜像站](https://build.ztxy666.cn/#/XeKr-Dev/minecraft-pack-template)]
* XeKr 的合成增强：[[主站](https://build.xekr.dev/#/XeKr-Dev/crafting-pro) | [镜像站](https://build.ztxy666.cn/#/XeKr-Dev/crafting-pro)]
* XeKr 的方纹资源包：[[主站](https://build.xekr.dev/#/XeKr/Squareful) | [镜像站](https://build.ztxy666.cn/#/XeKr/Squareful)]
* 森罗物语：装饰：[[主站](https://build.xekr.dev/#/KaleidoscopeMods/KaleidoscopeDeco) | [镜像站](https://build.ztxy666.cn/#/KaleidoscopeMods/KaleidoscopeDeco)]

---

## 整体架构与技术栈

整体流程全部跑在浏览器里，没有后端服务：

```mermaid
graph TD
    A[用户界面] --> B[配置加载]
    B --> C[模块选择]
    C --> D[版本适配]
    D --> E[构建引擎]
    E --> F[ZIP生成]
    F --> G[下载]
```

### 技术栈

* **前端框架**：Vue 3 (v3.5.17) + TypeScript (v5.8.3) + Vite (v7.0.0)
* **UI 组件库**：Arco Design (v2.57.0)
* **网络请求**：Axios (v1.10.0)
* **客户端打包**：JSZip (v3.10.1) + FileSaver (v2.0.5)
* **Markdown 渲染**：Marked (v16.0.0) + DOMPurify (v3.2.6，防 XSS)
* **许可证**：AGPL-3.0-or-later

### 核心目录结构

`src` 下的代码分工比较明确：

* `src/components`：界面组件
  * `FileSelectorDialog.vue`：文件选择对话框（用于本地 ZIP 离线构建模式）
  * `FakeProgress.vue`：构建过程中的进度反馈条
  * `MarkdownView.vue`：在页面里直接渲染仓库的 `README.md`
  * `Notice.vue` / `PageHeader.vue`：提示与页头组件
* `src/pages/HomePage.vue`：主页面与仓库加载、模块勾选交互逻辑
* `src/scripts`：核心业务逻辑
  * `builder/`：构建器（`AbstractBuilder` 基类 + `OnlineBuilder` / `FileBuilder` 两种数据源实现）
  * `formatter/`：跨版本转换器（`PathFormatter` 路径转换、`RecipeFormatter` 配方转换）
  * `github/index.ts`：GitHub API 与代理池封装
  * `request/index.ts`：Axios 封装与 GitHub PAT 鉴权处理
  * `type/index.ts`：`ConfigJson`、`ModuleConfigJson` 等配置类型定义
  * `util/index.ts`：Base64 编解码、像素图放大等工具函数
  * `version/index.ts`：Minecraft 版本号比较工具

仓库里约定用到的配置文件有三类：
* `config.json`：包名、作者、版本、主模块路径、版本模块映射等基础信息
* `module.config.json`：放在各个模块目录下，声明模块名、权重、互斥关系和绑定依赖
* `*.set.config.json`：作者预设的模块合集，方便玩家一键勾选一套组合

---

## 核心模块实现

### 1. 仓库加载与模块化组织

用户在界面填入 GitHub 仓库地址后，前端先并发拉取两类元数据：根目录的 `config.json`、`README.md` 与图标，以及各模块下的 `module.config.json` 和合集配置。

一个包的内容分三层叠加：
1. **主模块（`main_module`）**：必选的基础文件。
2. **版本模块（`version_modules`）**：用来放特定 MC 版本独有的差异文件。支持 `strict: true`（精确匹配版本）或非严格模式（向下兼容选取 `<= 目标版本` 里最新的模块），也支持 `version_reverse` 控制排序方向。
3. **可选模块**：玩家自己勾选的扩展功能。

为了避免玩家勾出互相打架的模块，前端做了两套检查：
* **互斥检测（`breaks`）**：双向判断——不仅看当前模块声称和谁冲突，也看已选模块里有没有声明和当前模块冲突，冲突项在 UI 上自动禁用。
* **绑定依赖（`bindings`）**：选中某个模块时，递归把它的传递依赖一并勾上。
* **权重覆盖（`weight`）**：合并文件时按 `weight` 从小到大依次叠加，高权重模块的同名文件会覆盖低权重模块。

核心勾选与冲突检查逻辑（来自 `HomePage.vue`）：

```typescript
// 检查模块是否因冲突或依赖不可用而禁用（双向检测）
function checkModuleDisabled(key: string) {
    const basePath = Builder.getBasePath(status.config!)
    const self = status.modules.get(key)
    if (self == undefined) return true

    for (const subKey of status.selectedModules) {
        for (let breakKey of self.breaks) {
            breakKey = `${basePath}/${breakKey}`
            if (subKey == breakKey) return true
        }
        const sub = status.modules.get(subKey)
        if (sub == undefined) continue
        for (const breakKey of sub.breaks) {
            if (`${basePath}/${breakKey}` == key) return true
        }
    }

    if (self.bindings) {
        for (let binding of self.bindings) {
            binding = `${basePath}/${binding}`
            if (!binding || binding == key) return true
            if (checkModuleDisabled(binding)) return true
        }
    }
    return false
}

// 递归选中绑定依赖（深度优先）
function selectWithBindings(key: string) {
    const basePath = Builder.getBasePath(status.config!)
    const self = status.modules.get(key)
    if (self == undefined) return
    if (!status.selectedModules.includes(key)) {
        status.selectedModules.push(key)
    }
    if (self.bindings) {
        for (let binding of self.bindings) {
            binding = `${basePath}/${binding}`
            if (!binding || binding == key) return
            selectWithBindings(binding)
        }
    }
}
```

---

### 2. 构建流程与双数据源（模板方法 + 简单工厂）

打包时的文件来源有两种情况：公开仓库直接走网络拉取，私有仓库或者国内网络抽风时由用户上传一份仓库 ZIP 在本地解析。

这里用**模板方法模式**把构建主流程收在 `AbstractBuilder` 基类里（由 `Builder` 工厂根据配置决定实例化哪个子类）：

* **`OnlineBuilder`**：继承 `AbstractBuilder`，实现 `getFileTree()`，通过 `GithubAPI.getRepoContents()` 递归拉取仓库文件树。
* **`FileBuilder`**：同样继承 `AbstractBuilder`，用 JSZip 直接从用户上传的 `.zip` 里读取文件树（会自动剥掉 GitHub 下载包自带的顶层仓库名目录）。

至于查版本 `pack_format`、生成 `pack.mcmeta`、合并文件树、做内容格式转换、生成模组元数据、最终打成 `.zip` / `.jar` 下载，全都在 `AbstractBuilder.build()` 里统一走完：

1. **查版本信息**：根据目标 Minecraft 版本查内置的 `minecraft_version.json`（收录了 200 多个正式版与快照版），拿到对应的 `datapack_version` 或 `resources_version`。
2. **生成 `pack.mcmeta`**：根据版本新旧，自动写入 `pack_format` 或新版 `min_format` / `max_format`。
3. **加载并按权重合并文件树**：先加载 `main_module`，再按权重从小到大依次把选中模块、版本模块通过 `mergeFileOrTree()` 合并上去：

```typescript
class AbstractBuilder {
    public mergeFileOrTree(file1: FileOrTree, file2: FileOrTree): FileOrTree {
        if (file1.children === undefined || file2.children === undefined) {
            throw new Error("file1 or file2 is not a tree")
        }
        const file: FileOrTree = {path: file2.path}
        file.children = file1.children

        for (let child of file2.children) {
            let contain = false
            for (let child1 of file.children) {
                if (child1.path == child.path) {
                    // 文件节点：高权重直接覆盖内容
                    if (child1.content !== undefined && child.content !== undefined) {
                        child1.content = child.content
                        contain = true
                        break
                    }
                    // 目录节点：递归合并子树
                    if (child1.children !== undefined && child.children !== undefined) {
                        const merged = this.mergeFileOrTree(child, child1)
                        child1.children = merged.children
                        contain = true
                        break
                    }
                }
            }
            if (contain) continue
            file.children.push(child)
        }
        return file
    }
}
```

4. **内容预处理**：遇到配方文件时调用 `RecipeFormatter` 转换格式：

```typescript
class AbstractBuilder {
    public preprocessContent(content: string, path: string) {
        const pathSplit = path.split("/")
        const type = pathSplit[2] // 提取资源目录类型，例如 recipe / recipes
        if (!type) return content
        if (type === "recipe" || type === "recipes") {
            content = RecipeFormatter.format(content, this.minecraftVersion)
        }
        return content
    }
}
```

5. **写入 ZIP 并交付下载**：按用户选的构建类型（`all` 全部 / `resources` 仅资源包 / `data` 仅数据包）过滤 `assets/` 和 `data/`，勾选了模组模式就补写元数据，最后生成 Blob 通过 FileSaver 触发浏览器下载，文件名格式为 `{pack_name}-{version}-{type}-mc{minecraft_version}.{jar|zip}`。

---

### 3. 跨版本自动适配

为了让作者不用针对每个 MC 大版本单独维护分支，构建阶段挂了两个格式化器。

#### PathFormatter：路径单复数双向转换

从 MC 1.21（`datapack_version` 45）起，数据包下好几个常见目录从复数改成了单数：

```typescript
PathFormatter.dataPathMap.set(45, [
    {from: "structures", to: "structure"},
    {from: "advancements", to: "advancement"},
    {from: "recipes", to: "recipe"},
    {from: "loot_tables", to: "loot_table"},
    {from: "predicates", to: "predicate"},
    {from: "item_modifiers", to: "item_modifier"},
    {from: "functions", to: "function"}
])
```

`PathFormatter.format()` 会根据目标版本号自动做单复数双向映射，不管仓库原本是按新版本还是老版本目录结构写的，打包出来都能对上目标版本的要求。

#### RecipeFormatter：三代配方格式链式转换

MC 的合成配方 JSON 在不同快照阶段改过三轮：

1. **24w10a 之前**（`datapack_version < 34`）：产物用 `"item"` 字段
   ```json
   {
     "result": {
       "item": "minecraft:diamond",
       "count": 1
     }
   }
   ```
2. **24w10a – 24w33a**（`34 <= datapack_version < 49`）：产物改成了 `"id"`
   ```json
   {
     "result": {
       "id": "minecraft:diamond",
       "count": 1
     }
   }
   ```
3. **24w33a 之后**（`datapack_version >= 49`）：`ingredient` 和 `key` 进一步简化为字符串，Tag 直接带 `#` 前缀
   ```json5
   {
     "key": {
       "#": "#minecraft:diamond"
     },
     "ingredient": "minecraft:stick",
     "result": {
       "id": "minecraft:diamond",
       "count": 1
     }
   }
   ```

`RecipeFormatter` 内部实现了一条单向标准化加降级/升级转换链（任意输入格式 -> 24w33a+ / 中间格式 / 24w10a 前旧格式），保证仓库里的配方不管按哪代写法编写，选不同目标版本导出时都能正常生效：

```typescript
class RecipeFormatter {
    public static format(content: string, version): string {
        let recipe: Recipe = JSON.parse(b64tou(content))
        if (version.datapack_version >= 49) {
            recipe = RecipeFormatter.toMore24w33a(recipe)
        } else if (version.datapack_version >= 34) {
            recipe = RecipeFormatter.toBetween24w10aTo24w33a(recipe)
        } else {
            recipe = RecipeFormatter.toLess24w10a(recipe)
        }
        return utob64(JSON.stringify(recipe, null, 4))
    }
}
```

---

### 4. 一键打包为四平台模组

很多玩家习惯把资源包/数据包直接放进 `mods` 文件夹随整合包加载，不用每次新建存档再手动拖一遍。勾选“构建模组”后，`buildModZip()` 会顺手生成四个加载器所需的元数据文件，输出为 `.jar`：

* Forge：`META-INF/mods.toml`（`lowcodefml`）
* NeoForge：`META-INF/neoforge.mods.toml`（`javafml`）
* Fabric：`fabric.mod.json`（声明依赖 `fabric-resource-loader-v0`）
* Quilt：`quilt.mod.json`（声明依赖 `quilt_resource_loader`）

```typescript
class AbstractBuilder {
    public buildModZip(zip: JSZip) {
        const modID = this.config.pack_name.toLowerCase().replace(/[^a-z0-9]/g, '_')
        const license = this.config.license ?? 'All Right Reserved'

        const modsToml = `
modLoader = "lowcodefml"
loaderVersion = "[25,)"
license="${license}"
[[mods]]
modId = "${modID}"
version = "${this.config.version}"
displayName = "${this.config.pack_name}"
description = "${this.config.description}"
logoFile = "pack.png"
authors = "${this.config.author}"`

        const fabricModJson = {
            id: modID,
            version: this.config.version,
            environment: "*",
            depends: {"fabric-resource-loader-v0": "*"}
        }

        const quiltModJson = {
            quilt_loader: {
                depends: [{
                    id: "quilt_resource_loader",
                    versions: "*",
                    unless: "fabric-resource-loader-v0"
                }]
            }
        }

        zip.folder("META-INF")
        zip.file("META-INF/mods.toml", modsToml)
        zip.file("META-INF/neoforge.mods.toml", neoForgeModsToml)
        this.fileToZip(zip, utob64(JSON.stringify(fabricModJson, null, 4)), "fabric.mod.json")
        this.fileToZip(zip, utob64(JSON.stringify(quiltModJson, null, 4)), "quilt.mod.json")
    }
}
```

---

### 5. GitHub API、代理池与离线模式

因为整个工具跑在纯前端，直连 GitHub API 难免会碰到两个现实问题：未登录每小时只有 60 次请求额度，以及国内访问 GitHub 时断时连。

工具里做了几层兜底：

```typescript
export class GithubAPI {
    public static readonly proxies: string[] = [
        "https://gh.llkk.cc/",
        "https://gh-proxy.top/",
        "https://cdn.gh-proxy.org/",
        "https://gh-proxy.org/"
    ]
    public static readonly proxy: string =
        GithubAPI.proxies[Math.floor(Math.random() * GithubAPI.proxies.length)]

    static async getRepoInfo(repo: string, proxy: boolean = false)
    static async getRepoContents(repo: string, path: string = "", proxy: boolean = false)
    static async getRepoReadme(repo: string, proxy: boolean = false)
    static getRepoZip(repo: string, _branch: string = "", proxy: boolean = false)
}
```

* **PAT 鉴权**：支持用户在页面里填自己的 GitHub Personal Access Token（只存在本地 `localStorage` 里），把请求限额从 60 次/小时提到 5000 次/小时。
* **代理开关**：开关状态记在 `localStorage`，开启后自动从镜像池抽一个走代理。
* **离线模式（`file_mode: true`）**：如果项目本身是私有仓库或者文件太多不想狂刷 API，可以在 `config.json` 打开 `file_mode`，改成让用户先下载仓库 ZIP 再拖进网页本地构建。

---

## 工程上的几个细节优化

实际写下来，纯前端按目录递归请求 GitHub API 最怕卡慢和撞限流，这几个小处理作用比较明显：

1. **元数据与文件内容懒加载**：刚打开仓库时只拉 `config.json`、`module.config.json` 和合集配置把界面撑出来，具体贴图、模型和 JSON 直到点“构建”才真正拉取。
2. **`Promise.all` 并发拉取**：模块树、版本模块和图标的请求并发发出，比一个个串行等快不少。
3. **提前按构建类型裁剪目录**：如果用户选的是“仅资源包”，`OnlineBuilder` 递归到 `data/` 目录会直接跳过不去请求；同理选“仅数据包”时跳过 `assets/`，直接省掉一大半无效 API 请求。
4. **Base64 直接转 `ArrayBuffer` 塞进 JSZip**：GitHub Contents API 返回的文本都是 Base64 编码，清掉空白字符解码后直接放进 `Uint8Array` / `ArrayBuffer` 交给 `zip.file()`，省去多余的字符串中转。
5. **URL Hash 分享与默认版本**：加载仓库后把地址写进路由（`/#/owner/repo`），作者直接把带参数的链接贴进帖子或发布页就行，玩家点开就能自动载入仓库和预设的 `suggested_version`。

---

## 配置与使用示例

### 示例 1：基础模块化资源包（权重覆盖）

假设一个叫 `BetterTools` 的资源包包含 `main`、`gold` 和 `diamond` 三个模块，希望玩家同时勾选 `gold` 和 `diamond` 时，钻石材质优先覆盖金质材质：

1. **`config.json`**
   ```json
   {
       "pack_name": "BetterTools",
       "author": "XeKr",
       "description": "Better tools texture",
       "version": "1.0.0",
       "base_path": "./src",
       "main_module": "main",
       "icon": "./icon.png"
   }
   ```

2. **`gold` 模块下的 `module.config.json`**
   ```json
   {
       "module_name": "gold",
       "support_version": "*",
       "weight": 0
   }
   ```

3. **`diamond` 模块下的 `module.config.json`**
   ```json
   {
       "module_name": "diamond",
       "support_version": "*",
       "weight": 1
   }
   ```

玩家在页面里输入仓库地址、勾选 `gold` 和 `diamond` 并选好 MC 版本点击构建，因为 `diamond` 的 `weight` 更高，最终打出来的包里同名工具贴图会以 `diamond` 为准。

### 示例 2：按需组合模块

玩家只需要特定几项功能（例如勾选 `高清材质`、`动态光影`，不勾 `真实物理`）：

1. 打开构建器页面，输入资源包仓库地址并加载；
2. 在模块列表里勾选想要的模块（或者直接选作者配好的预设合集）；
3. 选择目标 Minecraft 版本（如 `1.20.1`），按需切换是否显示快照版；
4. 点击“构建”，浏览器会自动打包并弹出下载。

### 示例 3：维护多版本差异目录

当某几个大版本有无法靠格式转换解决的差异文件时，在 `config.json` 中配置 `version_modules`：

```json
{
  "version_modules": {
    "1.19": {"module": "version_1.19", "strict": false},
    "1.20": {"module": "version_1.20", "strict": true}
  }
}
```

用户选择 `1.19.4` 时会匹配到非严格的 `1.19` 模块；选择 `1.20` 时则会严格命中 `version_1.20`。

### 示例 4：社区贡献新模块（声明互斥）

社区协作者想往仓库里加一个新模块 `fantasy_creatures`，并且它与现有的 `realistic_physics` 不兼容：

1. 在仓库源码目录下新建 `fantasy_creatures` 文件夹放好资源文件；
2. 添加 `module.config.json`：
   ```json
   {
     "module_name": "fantasy_creatures",
     "description": "添加奇幻模型",
     "support_version": "*",
     "weight": 5,
     "breaks": ["realistic_physics"]
   }
   ```
3. 提 PR 合并后，用户刷新页面就能在列表里看到这个新模块，而且勾选它时 UI 会自动把互斥项禁用掉。
