# 前端 Build 了一个寂寞？

> **主题：从 Next.js + TypeScript 源代码，到浏览器最终执行的页面**
>
> 核心问题： 1. 浏览器为什么能够运行我们编写的 Next.js + TypeScript
> 代码？ 2. `next build` 到底做了什么？每一步处理了什么，最终产生什么？

------------------------------------------------------------------------

## 一、前端有哪些东西

我们日常编写的前端项目通常包含多种内容：

-   TypeScript：类型声明、类型注解、泛型等。
-   JSX / TSX。
-   React：组件、Hooks、事件处理和状态管理。
-   CSS / Sass。
-   图片、字体、SVG 等静态资源。
-   npm 依赖：React、UI 组件库、工具库等。
-   Next.js 

**浏览器并不需要理解 Next.js，也不能直接执行 TypeScript 类型语法或
JSX。** 浏览器最终处理的是标准 Web 资源，主要包括
HTML、CSS、JavaScript、图片、字体等。

Build
的工作，就是把项目中的源文件和依赖，经过分析、转换、组织和优化，生成适合部署和运行的产物。

``` text
开发者编写的项目
  TS / TSX / JSX / CSS / 图片 / npm 依赖
                  |
                  v
          Next.js Build
                  |
       分析、编译、打包、优化
        页面预渲染、资源生成
                  |
                  v
             Build Output
       HTML / CSS / JavaScript / Assets
                  |
                  v
       Web Server / CDN / Browser
                  |
                  v
        解析、渲染、执行、交互
```

  ------------------------------------------------------------------------------------
  主要解决的问题
  ----------------------------------- ------------------------------------------------
  编译（Compilation / Transpilation） 把 TS、JSX 等源代码语法转换成目标 JavaScript

  打包（Bundling）                    分析模块依赖，并组织成浏览器需要加载的资源文件

------------------------------------------------------------------------

## 二、浏览器为什么不能直接运行我们的源码？

### 2.1 TypeScript 类型不会在浏览器中运行



**重点：TypeScript
类型通常会在编译转换阶段被擦除，不会变成浏览器运行时需要执行的代码。**

注意：把 TypeScript 转成
JavaScript，与进行完整类型检查不是一回事。Next.js
构建过程中会根据版本和配置执行相关类型检查，但底层转换工具也可能只负责转换语法。

### 2.2 JSX / TSX 不是浏览器原生语法


### 2.3 浏览器能理解部分现代 JavaScript，但仍需要兼容和组织

浏览器已经原生支持很多 JavaScript 现代语法，例如
`const`、箭头函数、`import` / `export` 等。不能简单地说"浏览器不认识 ES
Module"。

但项目仍然需要构建处理，例如：

-   根据目标浏览器和项目配置转换某些较新的语法。
-   处理模块之间的依赖。
-   决定哪些代码放在同一个资源文件、哪些需要拆分。
-   处理 CSS、图片、字体等非 JavaScript 资源。
-   优化产物，减少下载和执行成本。

因此，Build
的目的不只是让浏览器"看懂语法"，还包括让资源更适合生产环境加载和运行。

------------------------------------------------------------------------

## 三、`next build` 到底做了什么？

可以把它理解为一个生产环境构建流程

### 3.1 编译转换（Compilation / Transpilation）

把开发者使用的源代码语法转换成后续工具和运行环境能够处理的形式。

常见处理包括：

  输入                       处理
  -------------------------- --------------------------------------------
  TypeScript 类型语法        擦除类型声明和类型注解
  JSX / TSX                  转换成 React JSX Runtime 对应的 JavaScript
  部分现代 JavaScript 语法   根据构建目标进行必要转换
  CSS 相关语法               交给相应 CSS 工具处理

Next.js 使用 SWC 等工具处理大量 JavaScript / TypeScript
编译转换工作

**要点：转换后的 JavaScript 才是浏览器能够执行的代码；TypeScript
类型主要服务于开发阶段，不会在浏览器运行时保留。**

### 3.2 模块依赖分析与打包（Module Graph & Bundling）

构建工具会沿着 import 关系分析依赖，形成模块依赖图（Module
Graph），再根据页面入口、运行环境和加载边界组织输出资源。

打包的目的包括：

-   确定一个页面依赖哪些模块。
-   处理模块之间的引用关系。
-   组织浏览器需要下载的 JavaScript 资源。
-   为不同页面或功能生成合适的代码块。
-   处理第三方 npm 依赖。

**不是把整个项目简单合并成一个 JS 文件。** 现代 Next.js
会根据路由、共享依赖和加载边界生成多个资源文件。

### 3.3 代码优化（Optimization）

生产环境构建通常会对代码和资源进行优化，常见概念如下。

#### A. Tree Shaking：移除未使用的代码

假设一个模块导出了多个函数：

``` ts
export function add(a: number, b: number) {
  return a + b;
}

export function subtract(a: number, b: number) {
  return a - b;
}
```

如果项目只使用 `add`，在满足静态分析等条件时，构建工具可能移除未使用的
`subtract`。

注意：Tree Shaking
是否生效，受模块写法、副作用声明和依赖包结构等因素影响，不是所有未调用代码都一定能被删除。

#### B. Minification：代码压缩

作用：减少文件体积，降低网络传输成本。真实压缩还可能包括去掉注释、空白、缩短局部变量名以及其他安全的代码简化。

#### C. Code Splitting：代码分割

假设应用有订单、客户、报表等多个页面。

用户访问订单页时，不一定需要立即下载报表页面独有的全部
JavaScript。构建工具可以根据路由、动态导入和依赖关系拆分代码，让浏览器按需加载相关资源。

#### D. CSS 与静态资源处理

### 3.4 类型检查、Lint 和测试

## 四、浏览器如何识别并运行这些产物？

浏览器不认识 Next.js 项目结构，也不会去读取开发者的 `.tsx`
源文件。它通过 HTTP 获取部署后的资源，并依据 HTML 标签、资源 URL、MIME
类型和 Web 标准处理这些文件。

### 5.1 第一步：浏览器请求页面 HTML

用户访问：

``` text
https://example.com/orders/
```

浏览器向服务器发送 HTTP 请求。服务器 返回 HTML 响应。

响应通常会包含合适的 `Content-Type`，例如 HTML 对应 `text/html`。

### 5.2 第二步：HTML Parser 解析 HTML

浏览器解析 HTML，构建 DOM Tree（DOM 树）。

浏览器就会根据这些引用继续请求 CSS 和 JavaScript 资源。

### 5.3 第三步：CSS Parser 解析 CSS

浏览器下载并解析 CSS，构建 CSSOM（CSS Object Model）。

DOM 描述页面有什么元素，CSSOM 描述这些元素应该如何呈现。

浏览器结合 DOM 和 CSSOM 等信息，计算样式和布局，再进行绘制与合成。

### 5.4 第四步：浏览器加载并执行 JavaScript

浏览器根据 HTML 中的 `<script>` 引用，或模块加载关系，下载 JavaScript。

## 五、把完整过程串起来

``` text
[开发阶段]
Next.js + TypeScript 源代码
  - .ts / .tsx
  - React Components / Hooks
  - CSS / Images / Fonts
  - npm Dependencies
          |
          v
[Build 阶段]
1. 读取配置和分析路由
2. 分析模块依赖
3. 编译转换 TS / JSX
4. 打包模块和组织资源
5. Tree Shaking / Minification
6. Code Splitting
7. CSS 和静态资源处理
8. 页面预渲染 / 生成相关数据
          |
          v
[构建产物]
HTML / CSS / JavaScript / Images / Fonts / RSC 相关资源
          |
          v
[部署阶段]
Web Server / Object Storage / CDN
          |
          v
[浏览器阶段]
1. HTTP 请求并接收 HTML
2. HTML Parser -> DOM
3. CSS Parser -> CSSOM
4. 样式计算、布局、绘制、合成
5. 下载并执行 JavaScript
6. React Hydration（适用时）
          |
          v
[最终结果]
用户看到页面，并可以进行交互
```