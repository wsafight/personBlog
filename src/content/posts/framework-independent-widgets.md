---
title: 把复杂微件做成可复用的交互引擎
published: 2026-12-01
description: 从富文本编辑器和拖拽器出发，聊复杂前端微件如何拆分为领域核心、浏览器接入层和框架封装层，以及 API、性能与测试边界。
tags: [前端, 架构]
category: 前端工程
draft: false
---

开发一个富文本编辑器、拖拽排序器或节点画布时，最耗时间的通常不是工具栏或弹窗，而是模型和交互规则：一次编辑怎么改动文档，撤销怎么恢复选区，拖拽经过嵌套滚动容器时怎么算落点，输入法组合期间怎么避免光标跑偏。等这些问题陆续解决，代码往往已经和 React Hook、Vue 响应式对象、组件生命周期绑在了一起。

换一个框架接入时，原本只是想换一层视图，结果不得不把同一批交互问题重新处理一遍。

这类微件更适合做成独立的交互引擎：**把领域模型和交互规则放在纯 JavaScript / TypeScript 核心里，再向上提供共享的浏览器接入层和轻量的框架封装。** React、Vue、Svelte 和不使用框架的页面共用同一套引擎；不同项目可以各自定制工具栏、菜单和样式，同时复用编辑、拖拽、撤销、校验这些底层能力。

## 为什么复杂微件值得这样拆

组件库里常用的 Foundation / Adapter 模式，已经把逻辑层和组件层分开了。对于按钮、弹窗、选择器这类基础组件，两层结构通常够用。但放到富文本编辑器、拖拽器或节点画布上，两层往往划得还不够细——因为浏览器本身就带着一套复杂的有状态机制（`contenteditable`、输入法、原生选区、指针捕获、Canvas 绘制）。

### 基础组件和复杂微件的差别

| 维度 | 基础组件（Button / Select / Modal） | 复杂交互微件（富文本 / 拖拽 / 节点画布） |
| --- | --- | --- |
| 核心状态 | 开关、选中值、展开态等离散状态 | 结构化文档树、历史栈、空间几何索引、连续会话状态 |
| DOM 归属 | 交由 React / Vue 声明式渲染 | 包含 `contenteditable`、原生选区、Canvas/SVG 等受控区域 |
| 事件频率与时序 | 离散事件（click、change、keydown） | 高频连续事件（60–120fps pointermove）、IME 组合时序、DOM 变更校正 |
| 主要维护成本 | 样式变体、可访问性属性 | 边界条件、跨浏览器差异、数据结构与性能 |
| 绑定框架的代价 | 换框架重写成本可控 | 维护成本随接入框架数量成倍增加，行为也容易分叉 |

把复杂微件直接绑在某个 UI 框架上，后期会遇到两个实际问题：

- **行为分叉**：React 版修了一个「拖入折叠分组时的落点计算」边界条件，Vue 版还要单独同步；时间一长，两边的交互细节就会对不上。
- **调度冲突**：React 的并发渲染和 Vue 的深度响应式代理，都不是为 `contenteditable` 或 120fps 指针拖拽设计的。把高频交互状态直接放进框架状态管理，很容易引发光标跳动、输入法中断或不必要的整树 diff。

把规则集中到共享引擎后，改一次文档变换或命中规则，所有接入层都能拿到同样的行为。框架之间的差异仍然存在，但基本收敛在挂载、订阅、销毁和外围界面渲染上。

## 把边界划成三层

对于以浏览器为主要目标的复杂微件，可以先拆成三层：

```mermaid
flowchart TB
    subgraph Frameworks["框架封装层"]
        R["React 封装<br/>Hook / Portal / Toolbar"]
        V["Vue 封装<br/>Composable / Teleport"]
        S["Svelte / 原生 JS 接入"]
    end

    subgraph Runtime["浏览器接入层"]
        B["Browser Runtime / View<br/>DOM 映射 · IME · Selection · Pointer · Layout · AutoScroll"]
    end

    subgraph Core["领域核心层"]
        C["Interaction Engine<br/>领域模型 · 命令 · 事务 · 历史 · 状态机 · 校验"]
    end

    T["单元测试 / 模糊测试 / Node 文档处理"] -. "直接调用" .-> C

    R -->|"挂载视图 / 桥接自定义节点"| B
    V -->|"挂载视图 / 桥接自定义节点"| B
    S -->|"挂载视图"| B

    R -->|"dispatch / subscribe"| C
    V -->|"dispatch / subscribe"| C
    S -->|"dispatch / subscribe"| C

    B -->|"输入意图 / 几何事实"| C
    C -->|"快照 / 变更信息"| B
```

这里的「原生 JS 接入」指不依赖 UI 框架、直接调用浏览器 JS API。如果以后要跑在小程序、React Native 等非浏览器环境，可以复用领域核心层，再按目标端的能力补一层对应的运行时接入。

| 层 | 负责的内容 | 应避免的依赖 |
| --- | --- | --- |
| 领域核心 | 文档/图/列表模型、逻辑选区、命令、事务、Schema 校验、撤销重做、状态机、纯算法 | React、Vue、DOM 节点、`window`/`document`、浏览器事件对象 |
| 浏览器接入层 | DOM 与模型映射、输入法时序、指针捕获、焦点、布局测量与缓存、自动滚动、局部绘制 | 某个 UI 框架的状态容器、生命周期或虚拟 DOM |
| 框架封装 | 容器挂载与卸载、状态订阅桥接、工具栏与浮层、框架自定义节点 | 再写一份领域规则，或直接修改接入层管理的 DOM |

### 为什么浏览器接入层要单独拆出来

有些团队做框架无关组件时，习惯只拆两层：纯逻辑核心 + 各框架自己写视图。按钮或下拉框这样做没问题，但在复杂微件上会多出大量重复工作。React 和 Vue 都运行在浏览器里，没必要各写一套中文输入法处理、DOM 选区映射和指针监听。

把浏览器接入层独立出来后，它本身就是一个完整可用的浏览器视图。React 和 Vue 只需要提供一个挂载容器，把交互主体交给视图管理，自己用各自的组件体系去写工具栏、气泡菜单和业务卡片。

### 明确 DOM 的归属

三层结构能不能跑稳，很大程度上看 DOM 归属划得清不清楚：**同一片 DOM 子树，只能由一个管理者负责更新。**

- **视图托管区**（如编辑器的 `contenteditable` 主体、画布主舞台）：由浏览器接入层全权创建、更新和清理。框架只负责渲染最外层的挂载容器 `<div ref={hostRef} />`，不介入内部节点 diff。
- **框架接管区**（如工具栏、悬浮菜单、以及通过 Portal/Teleport 挂进去的自定义节点内部）：由 React 或 Vue 正常渲染，通过 `dispatch` 和 `subscribe` 和引擎通信。

这样既保留了框架写外围 UI 的效率，也不会让虚拟 DOM 的更新去打断底层编辑或拖拽过程。

## 富文本编辑器：文档模型与浏览器视图分离

富文本编辑器里最值得长期沉淀的，是文档模型、事务规则，以及针对浏览器编辑行为的视图层。

### 领域核心：文档、逻辑选区与事务

在核心层里，文档是一棵受 Schema 约束的结构化树，选区用纯数值的逻辑坐标表示，不涉及 DOM `Range`。每次修改都封装成一笔事务（Transaction），记录变更步（Step）、新选区和元信息。

```ts
// 逻辑选区与 DOM 节点解耦，可在 Node.js 里直接构造和断言
export interface LogicalSelection {
    anchor: number; // 选区起点偏移
    head: number;   // 选区终点（光标所在端）偏移
}

// 原子文档变换步：支持正向应用、生成逆操作、映射旧位置到新位置
export interface Step {
    apply(doc: DocNode): StepResult;
    invert(doc: DocNode): Step;
    /** 计算变更前的逻辑位置在变更后的新坐标，用于同步选区、批注或协同游标 */
    mapPosition(pos: number, assoc?: -1 | 1): number;
}

export interface Transaction {
    readonly steps: readonly Step[];
    readonly selection: LogicalSelection;
    readonly meta: Readonly<Record<string, unknown>>; // 例如 { addToHistory: false, source: 'ime' }
}
```

执行「删除选中内容」时：
1. 命令根据当前状态生成包含 `ReplaceStep` 的事务。
2. 核心校验 Schema，应用变更得到新文档，并通过 `mapPosition` 算出新的逻辑选区。
3. 历史模块根据事务元信息和时间间隔，决定是合并进上一条记录还是压入新的撤销栈；撤销时按逆序应用 `step.invert()` 并恢复选区。

因为整条链路不依赖框架和 DOM，快捷键、工具栏按钮、外部脚本甚至协同编辑的远端消息，都可以从同一个 `dispatch` 入口进来，行为是一致的。

### 浏览器接入层：输入法与选区映射

富文本不能只靠监听 `keydown` 来做。中文/日文/韩文输入法组合、移动端软键盘联想、拼写纠正、拖拽文本和粘贴富文本，都会直接改写 DOM，不同浏览器对 `beforeinput` 和组合事件的触发顺序也有差异。

以中文输入法（IME）组合为例，浏览器接入层需要按时序配合浏览器：

```mermaid
sequenceDiagram
    participant User as 用户 / 输入法
    participant Browser as 浏览器 DOM (contenteditable)
    participant View as 浏览器接入层 (EditorView)
    participant Core as 领域核心 (EditorEngine)

    User->>Browser: 输入拼音 "ni"
    Browser->>View: compositionstart
    View->>View: 标记 composing = true，暂停外部 DOM 同步
    Browser->>View: compositionupdate ("ni") / DOM 临时变更
    Note over View: 允许浏览器维护临时拼音和下划线，不强行覆盖 DOM
    User->>Browser: 按空格选词 "你"
    Browser->>View: compositionend ("你")
    View->>View: 对比 DOM 变化与当前模型（MutationObserver / DOM 读取）
    View->>Core: dispatch(InsertTextCommand("你", { source: 'ime' }))
    Core-->>View: 返回新 EditorSnapshot 与 LogicalSelection
    View->>Browser: 增量同步 DOM，并将逻辑选区映射回原生 Selection
```

如果此时 React 或 Vue 因为受控 `value` 变化去重渲染了这片 DOM，浏览器的组合态会被打断，常见表现就是拼音直接上屏或光标跳到行首。这也是可编辑区域必须交由专门 DOM 视图托管的原因。

### 扩展拆分：模型扩展和视图扩展

编辑器通常需要自定义节点（如附件卡片、代码块、提及标签 `@User`、图表）。扩展协议需要把数据和界面拆开：

- **模型扩展（Core 层）**：定义节点类型、属性 Schema、序列化规则（HTML / Markdown）和领域命令。模型里不存 JSX、Vue 组件实例或 DOM 引用。
- **视图扩展（NodeView，DOM / 框架层）**：定义这个节点在页面上怎么显示、哪些区域可编辑、哪些内部事件需要阻止冒泡给编辑器。

```ts
// Core 层：纯数据定义，可在服务端做文档校验或导出
export const attachmentNodeSpec = {
    type: 'attachment',
    attrs: {
        id: { default: '' },
        fileName: { default: '' },
        status: { default: 'uploading' as 'uploading' | 'ready' | 'error' },
        progress: { default: 0 },
    },
};

// DOM 层：NodeView 协议，框架封装层可以通过 Portal 实现它
export interface NodeView {
    dom: HTMLElement;                  // 挂入编辑器 DOM 树的外壳容器
    contentDOM?: HTMLElement;          // 如果内部仍允许富文本编辑，指定内容挂载点
    update?(node: DocNode): boolean;   // 返回 true 表示自行更新，无需销毁重建
    stopEvent?(event: Event): boolean; // 阻止编辑器截获卡片内部按钮的交互事件
    destroy?(): void;
}
```

外部上传任务完成后，业务代码只需派发一条命令：
`engine.dispatch({ type: 'updateNodeAttrs', id: 'att_1', attrs: { status: 'ready', progress: 100 } })`。
核心更新快照，对应的 `NodeView.update` 刷新进度条或预览态，数据流向保持单向。

### 业界参考

ProseMirror 将 `model`、`state`、`transform`、`view` 拆成了四个模块：前三个专注文档结构、状态管理和位置映射，`view` 负责浏览器 DOM 渲染和输入处理。CodeMirror 6 也是类似的做法，将 `@codemirror/state` 和 `@codemirror/view` 分开。这类项目说明，「框架无关的编辑器」并不意味着放弃浏览器视图，而是把浏览器视图做成独立的一层。

## 拖拽器：会话状态机与多源接入

拖拽排序、看板跨列移动、画布元素拖动，本质上都是一次跨多帧的交互会话。

### 用状态机描述拖动会话

把拖拽建模成有限状态机，比维护一堆 `isMouseDown`、`isDragging`、`hasMoved` 布尔值清晰得多：

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Pending: "pointerdown / 键盘拾取准备"
    Pending --> Dragging: "位移超过阈值(如 4px) 或 触摸长按达标"
    Pending --> Idle: "提前释放 / pointercancel / Esc"
    Dragging --> Committing: "pointerup / 键盘确认放置"
    Dragging --> Cancelling: "按 Esc / pointercancel / 窗口失焦"
    Committing --> Idle: "输出 DropResult 并交由业务提交"
    Cancelling --> Idle: "恢复预览与占位状态"
```

在这个拆分里：
- **核心层**负责启动阈值、可放置规则（`canDrop`）、嵌套目标优先级排序、轴向约束、吸附、排序计算，以及提交和取消语义。
- **浏览器接入层**负责指针捕获（`setPointerCapture`）、触摸滚动控制（`touch-action`）、拖拽预览绘制、边缘自动滚动和几何测量。

### 统一坐标系

拖拽里很多错位问题来自坐标系混用。浏览器中常见的坐标有四种：

| 坐标系 | 来源 | 容易忽略的问题 |
| --- | --- | --- |
| 视口坐标（Viewport） | `clientX / clientY`、`getBoundingClientRect()` | 页面或容器滚动后会变化 |
| 文档坐标（Document） | `pageX / pageY` | 不包含内部滚动容器的滚动偏移 |
| 容器坐标（Container） | 相对滚动容器内容区的偏移 | 嵌套滚动时要逐层累加滚动量 |
| 画布坐标（World） | 经过 `scale` / `translate` 变换后的空间 | 没除以缩放比例会导致拖动不跟手 |

比较稳妥的约定是：核心只认一种统一的逻辑坐标系（例如容器坐标或画布坐标），由浏览器接入层在采集指针和元素矩形时统一换算，再交给核心做命中计算。

### 单帧更新与测量缓存

一次移动在单帧内通常走四步：

1. **采集几何事实**：接入层在一帧内读取最新指针位置，从缓存中取目标矩形；如果发生了滚动或尺寸变化，先使受影响的缓存失效并重新测量。
2. **核心计算**：核心计算命中目标、约束后的预览位置和当前放置意图（`DragPreviewState`）。
3. **更新预览**：接入层用 `transform: translate3d(...)` 更新预览元素，并高亮目标或插入线。
4. **结束提交**：松手后，核心输出一次结构化的 `DropResult`（如 `sourceId`、`targetContainerId`、`targetIndex`），业务据此更新列表或画布数据。

拖动中的预览态和业务持久数据最好分开。大多数场景不需要在每次指针移动时重写整张列表；如果产品确实需要实时重排，也可以作为明确的模式选项来开启。

遇到虚拟列表时，还没滚进视口的项目在 DOM 里并不存在，不能只靠查询 DOM 拿矩形。核心可以开放一个 `GeometryProvider` 接口，由业务或虚拟列表层按逻辑索引和预估高度提供虚拟目标的位置。

### 键盘拖拽与可访问性

核心抽离了「拾取 → 移动一步 / 切换容器 → 提交或取消」的规则后，键盘拖拽可以直接复用同一套提交和排序逻辑。接入层需要补上键盘指令映射和屏幕阅读器反馈——比如维护一个隐藏的 `aria-live="assertive"` 区域，在拾取、移动和放置时播报当前位置和结果。只提供指针 API 是覆盖不了可访问交互的。

### 按交互来源划分接入层

浏览器里常见的拖拽机制有三种：
- **Pointer Events 拖拽**：控制力强，适合画布、精细排序和自定义预览。
- **HTML5 原生拖放**：适合跨标签页、跨窗口拖拽。
- **外部拖入**：来自系统文件管理器或其他应用的 `DataTransfer`。

这三种机制的底层能力不同，没必要强行抹平。Atlassian 的 Pragmatic drag and drop 提供了一个很好的思路：核心是纯 TypeScript 的原生 JS 包，适配入口则按交互来源拆成元素、文本选区和外部拖入等模块，而不是先按 React、Vue 来拆。不同交互来源共用目标注册和放置结果模型，各自保留原生能力。

## 其他复杂微件怎么套用

只要微件同时具备「状态模型复杂」和「浏览器交互密集」两个特征，三层结构基本都能直接套用：

| 微件类型 | 领域核心（Core） | 浏览器接入层（Runtime / View） | 框架封装层（Adapter） |
| --- | --- | --- | --- |
| 节点画布（Flow / 白板） | 图模型（节点/边/分组）、自动布局、框选命中、连线校验、Undo/Redo | Canvas / SVG / DOM 混合渲染、视口缩放平移、空间索引（R-Tree） | 节点内部业务卡片、右侧属性面板、小地图、工具栏 |
| 视频 / 动画时间轴 | 轨道与片段模型、磁吸对齐、帧率与时间码换算、裁剪分割事务 | 时间标尺绘制、播放头拖动、横纵联动滚动、波形渲染 | 轨道头控制区、素材面板、快捷键提示 |
| 电子表格 / 多维表格 | 单元格矩阵、公式依赖图与重算、选区与填充、排序筛选、粘贴解析 | 虚拟滚动网格、Canvas/DOM 混合绘制、内联编辑浮层定位 | 自定义列渲染器、表头筛选弹窗、外部数据状态 |

即使底层渲染从 DOM 换成 Canvas 或 WebGL，核心层和框架封装层的交互方式依然是一样的。

## 对外 API 与执行时序

核心层的对外接口应当直接围绕领域操作来设计：插入内容、切换格式、开始拖拽、取消会话、读取快照、订阅变化。

### 面向领域操作的接口

下面用 TypeScript 示意一种常见的引擎与视图接口（类型仅作结构说明）：

```ts
export type DispatchResult =
    | { ok: true; changed: boolean; transaction: Transaction }
    | { ok: false; reason: 'invalid_command' | 'schema_violation' | 'destroyed'; message?: string };

export interface EditorEngine {
    /** 返回当前不可变快照；状态未变更时必须返回相同引用（Object.is） */
    getSnapshot(): EditorSnapshot;

    /** 同步执行命令并返回结果 */
    dispatch(command: EditorCommand): DispatchResult;

    /** 订阅变化并返回取消函数；支持按主题缩小通知范围 */
    subscribe(listener: () => void, options?: { topics?: Array<'doc' | 'selection' | 'history'> }): () => void;

    /** 释放核心持有的订阅、插件和会话资源；重复调用安全 */
    destroy(): void;
}

export interface EditorView {
    focus(): void;
    scrollToSelection(): void;
    /** 卸载 DOM、解绑监听、停止 Observer 和帧任务 */
    destroy(): void;
}
```

### 执行时序与重入保护

接口写出来不难，容易出问题的是执行时序：
- 订阅回调里再次调用 `engine.dispatch(...)` 怎么办？
- 命令不合法时是静默跳过、抛异常，还是返回失败原因？

一种比较稳妥的做法是**同步提交 + 队列处理重入**：命令同步完成一笔事务后再通知订阅者；如果某个订阅者在回调里又发起了新命令，先入队，等当前通知发完再按顺序执行，避免递归修改正在发布的状态。

```ts
class BaseEngine<TSnapshot, TCommand> {
    private snapshot: TSnapshot;
    private listeners = new Set<() => void>();
    private isDispatching = false;
    private pendingQueue: TCommand[] = [];
    private destroyed = false;

    dispatch(command: TCommand): DispatchResult {
        if (this.destroyed) {
            return { ok: false, reason: 'destroyed' };
        }

        // 通知期间发生重入调用时先排队，等当前事务发布完毕再处理
        if (this.isDispatching) {
            this.pendingQueue.push(command);
            return { ok: true, changed: false, transaction: EMPTY_TX };
        }

        this.isDispatching = true;
        try {
            const result = this.applyCommand(command);
            if (result.ok && result.changed) {
                this.notifyListeners();
            }
            while (this.pendingQueue.length > 0 && !this.destroyed) {
                const nextCmd = this.pendingQueue.shift()!;
                const nextRes = this.applyCommand(nextCmd);
                if (nextRes.ok && nextRes.changed) {
                    this.notifyListeners();
                }
            }
            return result;
        } finally {
            this.isDispatching = false;
        }
    }

    private notifyListeners() {
        // 遍历浅拷贝，避免回调内取消订阅影响迭代
        for (const listener of [...this.listeners]) {
            if (this.destroyed) break;
            listener();
        }
    }
}
```

### 异步任务与过期校验

引擎内部尽量保持同步、可预测。耗时的异步操作（文件上传、图片处理、远程校验）放在外部做，拿到结果后再派发新命令。

需要注意的是，异步结果回来时，用户可能已经删掉了那个节点，或者切到了另一篇文档。命令里可以带上 `targetNodeId` 或 `expectedVersion`，核心在执行时先校验目标是否仍然有效，避免把过期结果写回当前文档。

### 快照身份与内部结构

公开快照需要保持引用稳定：状态没变时，多次调用 `getSnapshot()` 返回同一个引用；有新事务提交后，发布新引用。开发环境下可以对公开快照做浅层冻结，防止外部误改。

对外暴露不可变快照，不代表内部必须每次深拷贝整份数据。核心内部可以按规模使用结构共享树、Piece Table、Gap Buffer 或空间索引，只要在提交时生成一个新快照对象即可。

### 资源归属与销毁

清理规则遵循「谁创建，谁销毁」：
- `view.destroy()` 清理视图创建的事件监听、`MutationObserver`、`ResizeObserver`、`requestAnimationFrame` 任务和 DOM 引用。
- `engine.destroy()` 清理核心的订阅集合、插件状态和会话资源。

销毁函数应当是幂等的，重复调用不报错；取消订阅后不再收到通知；销毁后残留的异步回调也应直接忽略。

## 框架封装：原生 JS、React、Vue 与 Svelte

核心和浏览器视图立住之后，各框架的封装层可以做得很薄，主要处理挂载、订阅和框架生命周期的边界情况。

### 原生 JavaScript

原生 JS 接入不需要任何框架依赖，也适合用来验证核心与视图的边界是否干净：

```ts
import { createEditor } from '@example/editor-core';
import { mountEditor } from '@example/editor-dom';

const engine = createEditor({ document: initialDocument });
const view = mountEditor(document.getElementById('editor-host')!, { engine });

const unsubscribe = engine.subscribe(
    () => renderToolbar(engine.getSnapshot()),
    { topics: ['selection', 'doc'] }
);

renderToolbar(engine.getSnapshot());
engine.dispatch({ type: 'toggleMark', mark: 'bold' });
view.focus();

function dispose() {
    unsubscribe();
    view.destroy();
    engine.destroy();
}
```

### React

React 封装重点处理三件事：
1. **Strict Mode 重复挂载**：开发模式下 React 会多跑一次 `mount → cleanup → mount`。`mountEditor` 和 `view.destroy()` 必须支持完整清理后再次挂载，而且组件卸载时只销毁视图，不要误销毁外部传入的 `engine`。
2. **用 `useSyncExternalStore` 订阅**：避免并发渲染下不同组件读到不一致的快照，同时通过第三个参数处理 SSR 初始快照。
3. **带 selector 的缓存**：防止每次输入都触发无关的外围组件重渲染。

```tsx
import { useEffect, useRef, useSyncExternalStore } from 'react';
import { mountEditor } from '@example/editor-dom';
import type { EditorEngine, EditorSnapshot } from '@example/editor-core';

// 组件只负责视图挂载，引擎实例由外部持有并保持稳定
export function EditorSurface({ engine }: { engine: EditorEngine }) {
    const hostRef = useRef<HTMLDivElement>(null);

    useEffect(() => {
        const host = hostRef.current;
        if (!host) return;

        const view = mountEditor(host, { engine });
        return () => view.destroy();
    }, [engine]);

    return <div ref={hostRef} className="editor-surface" />;
}

export function useEditorSelector<T>(
    engine: EditorEngine,
    selector: (snapshot: EditorSnapshot) => T,
    isEqual: (a: T, b: T) => boolean = Object.is
): T {
    const cacheRef = useRef<{ snapshot: EditorSnapshot; value: T } | null>(null);

    const getSelection = () => {
        const nextSnapshot = engine.getSnapshot();
        if (cacheRef.current && Object.is(cacheRef.current.snapshot, nextSnapshot)) {
            return cacheRef.current.value;
        }
        const nextValue = selector(nextSnapshot);
        if (cacheRef.current && isEqual(cacheRef.current.value, nextValue)) {
            cacheRef.current.snapshot = nextSnapshot;
            return cacheRef.current.value;
        }
        cacheRef.current = { snapshot: nextSnapshot, value: nextValue };
        return nextValue;
    };

    return useSyncExternalStore(
        (cb) => engine.subscribe(cb),
        getSelection,
        () => selector(engine.getSnapshot())
    );
}
```

### Vue

Vue 封装要注意不要把 `engine` 或整个文档树放进 `reactive()`。深度 Proxy 既会带来额外的响应式开销，也可能破坏私有字段（`#field`）、`WeakMap` 缓存和引用相等判断。

引擎实例用 `markRaw` 跳过代理，外部状态用 `shallowRef` 承接快照或派生值即可：

```ts
import { onMounted, onBeforeUnmount, shallowRef, type Ref, type ShallowRef } from 'vue';
import { mountEditor } from '@example/editor-dom';
import type { EditorEngine, EditorSnapshot, EditorView } from '@example/editor-core';

export function useEditorMount(hostRef: Ref<HTMLElement | null>, engine: EditorEngine) {
    let view: EditorView | null = null;

    onMounted(() => {
        if (hostRef.value) {
            view = mountEditor(hostRef.value, { engine });
        }
    });

    onBeforeUnmount(() => {
        view?.destroy();
        view = null;
    });
}

export function useEditorSelector<T>(
    engine: EditorEngine,
    selector: (snapshot: EditorSnapshot) => T
): Readonly<ShallowRef<T>> {
    const state = shallowRef<T>(selector(engine.getSnapshot()));

    const unsubscribe = engine.subscribe(() => {
        const next = selector(engine.getSnapshot());
        if (!Object.is(state.value, next)) {
            state.value = next;
        }
    });

    onBeforeUnmount(unsubscribe);
    return state;
}
```

### Svelte

在 Svelte 里，挂载可以做成 `use:editorView` Action，订阅直接包成只读 Store：

```ts
import { readable } from 'svelte/store';
import { mountEditor } from '@example/editor-dom';
import type { EditorEngine, EditorSnapshot } from '@example/editor-core';

export function editorView(node: HTMLElement, engine: EditorEngine) {
    let view = mountEditor(node, { engine });
    return {
        update(nextEngine: EditorEngine) {
            if (nextEngine !== engine) {
                view.destroy();
                engine = nextEngine;
                view = mountEditor(node, { engine });
            }
        },
        destroy() {
            view.destroy();
        },
    };
}

export function editorStore<T>(engine: EditorEngine, selector: (s: EditorSnapshot) => T) {
    return readable(selector(engine.getSnapshot()), (set) => {
        return engine.subscribe(() => set(selector(engine.getSnapshot())));
    });
}
```

### 在引擎 DOM 里渲染框架组件

如果需要在编辑器里嵌入一个带交互的 React / Vue 组件（比如附件卡片或审批块），可以在不破坏 DOM 归属的前提下用 **DOM 占位 + Portal / Teleport** 实现：

1. 浏览器接入层在文档流中创建一个标记为 `contenteditable="false"` 的空容器 `dom`。
2. 框架层的 `NodeView` 工厂不另起独立的 `createRoot`（那样会丢失外层的 Theme、Router、i18n 等上下文），而是把 `{ id, container: dom, node }` 注册到外层框架组件的 Portal 列表中。
3. 外层 React 组件用 `createPortal(<AttachmentCard node={node} />, container)`（Vue 用 `<Teleport :to="container">`）把业务组件挂到对应占位容器里。
4. 节点被删除时，`NodeView.destroy()` 通知外层移除这一项，释放组件。

### 外部数据同步

表单组件常用的 `<Input value={text} onChange={setText} />` 受控模式，直接套在富文本编辑器或画布上往往会出问题：每次按键把整份文档传给父组件，父组件再写回编辑器，不仅开销大，在异步渲染或输入法组合期间还容易造成光标跳动和撤销栈错乱。

更合适的做法是分开处理两种场景：
- **持续编辑期间**：由引擎持有即时的文档、选区和历史；业务通过订阅或事务回调接收变更，用于草稿保存或同步。
- **外部主动替换文档**：调用显式命令（如 `engine.dispatch({ type: 'replaceDocument', doc, resetHistory: true })`），并明确约定这次替换对历史和选区的影响，而不是靠比对 `props.value` 隐式覆盖。

## 性能预算围绕单次交互安排

分层确实会多出一些对象和函数调用，但复杂微件的性能瓶颈通常不在这些调用上，而在文档变换、布局测量、DOM 更新、绘制和订阅通知范围上。性能预算应该围绕单次交互（60fps 下 16.6ms，120fps 下 8.3ms）来分配。

### 合并事务

一次语义操作（比如删除选中段落、合并列表、更新选区、写入历史）尽量打包成一笔事务提交，对外只发布一次快照变更，避免视图看到中间状态并重复渲染。

### 缩小订阅范围

工具栏按钮关心当前格式，字数统计关心纯文本，自动保存关心文档版本。通过 `topics` 通道过滤加上 `selector` 比较，可以让移动光标或拖动指针时，大部分外围业务组件不触发重渲染。

### 区分瞬态预览和持久数据

拖拽过程中指针频率可以到 60–120Hz。预览坐标这类瞬态数据留在浏览器接入层的帧循环里消费，只用 `transform` 移动预览层；命中目标或插入位置变化时再更新占位，松手后再把最终结果交给业务层。

### 批量测量与空间索引

在循环里交替调用 `getBoundingClientRect()`（读布局）和修改样式（写布局），会触发浏览器反复强制同步回流。更稳妥的做法是批量测量并缓存结果，在滚动、尺寸变化或内容变更时让对应缓存失效。如果画布节点或可放置目标达到几百上千个，可以用空间网格或 R-Tree 替代线性遍历。

### 区分关键路径和旁路任务

富文本的输入事务、输入法校正和选区同步必须紧跟浏览器时序，不能为了省开销随意防抖延后，否则模型和 DOM 会不同步。字数统计、大纲提取、语法高亮和远程保存这类旁路工作，则可以放到 `requestIdleCallback`、防抖回调或 Web Worker 里异步处理。

这些优化都和数据规模有关，最终还是要拿长文档、大列表、嵌套滚动和连续输入做实测。

## 分包、运行环境与测试

架构边界如果只靠约定，迭代久了很容易被随手引入的依赖打破。分包结构、导出入口和测试体系最好沿着同一条边界组织。

### 包结构与入口隔离

```mermaid
flowchart LR
    React["@acme/editor-react<br/>peerDep: react"] --> DOM["@acme/editor-dom<br/>浏览器视图与输入"]
    Vue["@acme/editor-vue<br/>peerDep: vue"] --> DOM
    React --> Core["@acme/editor-core<br/>纯 TS · 无 UI 依赖"]
    Vue --> Core
    DOM --> Core
```

项目初期如果不想维护多个 npm 包，也可以先放在同一个包里，通过 `package.json` 的 `exports` 划清入口：

```json
{
  "name": "@acme/editor",
  "sideEffects": false,
  "exports": {
    "./core": "./dist/core/index.js",
    "./dom": "./dist/dom/index.js",
    "./react": "./dist/react/index.js",
    "./vue": "./dist/vue/index.js"
  },
  "peerDependencies": {
    "react": ">=18",
    "vue": ">=3"
  },
  "peerDependenciesMeta": {
    "react": { "optional": true },
    "vue": { "optional": true }
  }
}
```

检验入口隔离是否干净，可以看两条：导入 `./core` 时不会在模块顶层访问 `window` 或 `document`；导入 `./dom` 时不会顺带拉进 React 或 Vue。

### 框架无关和运行环境无关

这两件事容易混为一谈，实际上是两个维度：

| 模块 | 框架无关 | 运行环境无关 | 适用场景 |
| --- | --- | --- | --- |
| `editor-core` | 是 | 是（纯 JS/TS） | 浏览器、Node.js SSR、Web Worker、Edge、服务端文档处理 |
| `editor-dom` | 是 | 否（依赖浏览器 DOM） | 所有浏览器环境（React / Vue / Svelte / 原生 JS） |
| `editor-react` | 否 | 需考虑 SSR 水合 | React Web 应用 |

### 沿边界安排测试

分层之后，测试也可以按运行成本和覆盖重点分开安排：

| 测试层 | 运行环境 | 重点验证内容 | 常用做法 |
| --- | --- | --- | --- |
| 核心规则 | Node.js | 文档变换、选区映射、撤销重做、拖动阈值、命中与取消、非法命令、重入队列 | 单元测试 + 属性模糊测试（随机生成上万步编辑与撤销，断言撤销到底回到初始文档） |
| 浏览器接入 | 真实浏览器（Playwright） | 中文输入法、粘贴、DOM 选区、指针取消、触摸、嵌套自动滚动 | 覆盖 Chromium / WebKit / Firefox |
| 框架封装 | JSDOM / 真实浏览器 | 挂载卸载、Strict Mode 重复挂载、切换 `engine`、Portal 清理、订阅防泄漏 | 写一套共享契约测试，React / Vue / Svelte 封装都要通过 |
| 性能与内存 | 真实浏览器 | 长文档连续输入、大量拖拽目标命中、反复挂载卸载后的内存释放 | 定时跑 Benchmark 和堆快照检查 |

## 落地顺序与取舍

### 从一个领域开始

落地时没必要一开始就规划一套覆盖所有微件的大框架，按下面的顺序推进风险更小：

1. **先选定一个具体领域**（例如编辑器或拖拽器），把核心模型、命令、事务和清理协议定清楚。
2. **先跑通 Core + DOM + 原生 JS**，不借助任何 UI 框架把主交互跑顺，这一步最容易发现不该写在视图层的规则。
3. **接入第一个框架（如 React）**，把订阅、Strict Mode、自定义节点和外部同步打通。
4. **用第二个框架（如 Vue 或 Svelte）验证边界**：如果第二个框架不需要复制交互逻辑，只需要几百行生命周期和 Portal 桥接，说明分层是有效的。
5. **再抽离共享原语**：等做完两三个微件后，把确实重复的订阅器、资源清理器、坐标系和几何测量工具抽出来复用，比提前设计一个通用微件基类更容易保持接口清晰。

### 容易踩的坑

| 常见做法 | 带来的问题 | 更稳妥的替代方案 |
| --- | --- | --- |
| 把 JSX / Vue 组件放进 Core 状态树 | 核心层和框架耦合，无法序列化，也没法在 Node.js 里测试 | Core 只存纯数据和 ID，视图交由 NodeView / Portal |
| 用 Vue `reactive()` 包裹 Engine | 破坏私有字段和引用相等判断，引入不必要的深度代理开销 | `markRaw(engine)` + `shallowRef` 订阅快照 |
| 照搬 `<input>` 的全量受控 `value` | 每次按键引发整树更新，容易打断 IME 或导致光标跳动 | 编辑期由引擎持有状态，外部重置走显式命令 |
| 框架和引擎同时改同一片 DOM | 虚拟 DOM diff 和引擎/浏览器修改冲突，节点错乱 | 明确 DOM 归属，框架只管最外层容器和 Portal 内部 |
| 过早抽象通用微件基类 | 编辑器事务语义和拖拽会话语义不同，抽象层很快变得臃肿 | 各领域独立建模，只复用小型基础工具 |

### 什么时候没必要这样做

三层设计有额外的类型、协议和前期开发成本，并不是所有前端组件都适合套用：

- **简单展示或常规表单组件**：直接用框架组件或两层 Foundation / Adapter 成本更低。
- **一次性活动页或短期原型**：生命周期短，没有跨框架和长期维护需求。
- **团队锁定单一框架且交互不复杂**：比如普通的列表拖拽，直接用成熟现成库通常比自建三层引擎更划算。

只有当这个微件交互规则复杂、需要长期演进，并且会被不同技术栈或不同产品反复接入时，把它做成独立的交互引擎，前期的分层投入才会在后续维护里真正收回成本。

## 参考资料

- [ProseMirror Guide](https://prosemirror.net/docs/guide/)：文档模型、不可变状态、事务变换、位置映射与独立浏览器视图的职责划分。
- [CodeMirror 6 System Guide](https://codemirror.net/docs/guide/)：不可变状态、Facet 扩展机制与浏览器视图分离的设计。
- [Pragmatic drag and drop — Core package](https://atlassian.design/components/pragmatic-drag-and-drop/core-package/)：纯 JS 拖拽核心与按交互来源划分适配入口的实践。
- [React — `useSyncExternalStore`](https://react.dev/reference/react/useSyncExternalStore)：外部状态订阅、稳定快照、清理与 SSR 水合约定。
- [Semi Design — Foundation & Adapter 架构](https://semi.design/zh-CN/other/architecture)：面向跨框架组件库的逻辑层与适配层解耦思路。
- [Zag.js — Finite State Machines for UI](https://zagjs.com/)：使用有限状态机建模跨框架 UI 交互逻辑的参考实现。
