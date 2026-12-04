# product-words：能让产品更好的专家词

> 把产品质感规则收成一张可以直接写进 prompt 的词表。

[English](README.md) | 简体中文

起点是 poteto 的「learn new words. you can only ask for what you can imagine」（[原帖](https://x.com/poteto/status/2128224903812006072)），以及 Emil Kowalski、Jakub Krehel、Tw93 等人关于产品质感的规则。每个词给：中文译名、一句话含义、能向 agent 要什么（中英两版）、出处。定义以一手资料为准（NN/g、web.dev、原作者文章/书）；标「社区词」的没有正式定义。

## TL;DR

- 「让它更好用」「感觉更丝滑」这种话，agent 只能猜。换成 **perceived latency、optimistic UI、layout shift、progressive disclosure、undo over confirm** 这类词，每个词背后都是一条能验证的行为。
- 下面 57 个词分 7 组：**响应与速度感、动效、信息与导航、容错与信任、视觉一致、文案、产品判断**，外加 8 个**会漏到界面上的系统词**。
- 最值钱的 10 个（按「一句话就能改变产物」排序）：perceived latency、optimistic UI、layout shift、frequency-gated motion、progressive disclosure、affordance / signifier、undo over confirm、complete state coverage、pit of success、time to value。
- 用法：写需求前先挑 3–5 个词，把「感觉」改写成「行为 + 验收」。[改写示例](#9-改写示例)。
- 「能向 agent 要什么」中英两版，英文版可以直接贴进英文 prompt。

```mermaid
mindmap
  root((好产品的词))
    快
      perceived latency
      optimistic UI
      Doherty threshold
      skeleton screen
      stale-while-revalidate
    稳
      layout shift
      stable identity
      idempotency
      graceful degradation
    懂
      affordance / signifier
      information scent
      progressive disclosure
      recognition over recall
    不怕错
      undo over confirm
      poka-yoke
      recoverability
      complete state coverage
    值得
      time to value
      pit of success
      paper cuts
      Kano delighter
```

## 1. 响应与速度感

| 词 | 含义 | 能向 agent 要什么 | 出处 |
| --- | --- | --- | --- |
| perceived latency<br>感知延迟 | 用户感觉到的快慢，不等于实测耗时 | 「先优化感知延迟：点击后 100ms 内必须有可见变化」<br>"Optimize perceived latency first: every click must produce a visible change within 100ms." | [MDN Perceived performance](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/Perceived_performance) |
| response time limits (0.1 / 1 / 10s)<br>响应时间三档 | 0.1s 感觉即时；1s 思路不断；10s 注意力流失 | 「按 0.1/1/10s 三档给每个操作定反馈：即时、加载态、进度条+可取消」<br>"Assign feedback to every action by the 0.1/1/10s limits: instant, loading state, progress bar + cancel." | [NN/g](https://www.nngroup.com/articles/response-times-3-important-limits/) |
| Doherty threshold<br>多尔蒂阈值 | 系统响应 <400ms 时人机交互节奏不被打断 | 「主链路每一步 <400ms，超过就先给结果占位」<br>"Every step on the main path must take <400ms; if slower, show a result placeholder first." | [Laws of UX](https://lawsofux.com/doherty-threshold/) |
| optimistic UI<br>乐观更新 | 服务器确认前先显示预期结果，失败再回滚 | 「点赞/重命名/拖拽走乐观更新，失败时回滚并 toast 原因」<br>"Use optimistic updates for likes, renames and drag-and-drop; on failure, roll back and show the reason in a toast." | [Apollo](https://www.apollographql.com/docs/react/performance/optimistic-ui/) |
| skeleton screen<br>骨架屏 | 用内容形状的占位替代 spinner | 「列表首屏用骨架屏，骨架尺寸与真实内容一致，避免替换时跳动」<br>"Use a skeleton screen for the list's first paint, sized exactly like the real content so nothing jumps on swap." | [NN/g](https://www.nngroup.com/articles/skeleton-screens/) |
| stale-while-revalidate<br>先旧后新（过期再验证） | 先给缓存旧数据，后台刷新 | 「打开页面立即显示上次数据，后台刷新，变化时无闪烁替换」<br>"Show the last data immediately on open, refresh in the background, and swap in changes without flicker." | [RFC 5861](https://www.rfc-editor.org/rfc/rfc5861) |
| prefetch on intent<br>意图预取 | 在 hover / 焦点 / 视口内时预取 | 「hover 链接 100ms 后预取目标页数据」<br>"Prefetch the target page's data after a link has been hovered for 100ms." | 社区做法（Next.js Link prefetch、instant.page） |
| animate the result, not the wait<br>动结果，不动等待 | 动画给结果，别给等待 | 「删掉等待动画，把预算花在结果出现那一刻」<br>"Remove waiting animations; spend the motion budget on the moment the result appears." | [@Dingo0x](https://x.com/Dingo0x/status/2118739479032959122)（社区词） |

## 2. 动效

| 词 | 含义 | 能向 agent 要什么 | 出处 |
| --- | --- | --- | --- |
| frequency-gated motion<br>按频率限制动效 | 动画强度按使用频率递减：每天 100+ 次的零动画 | 「快捷键、命令面板零动画；hover ≤150ms 只动 opacity」<br>"No animation on shortcuts or the command palette; hover transitions ≤150ms, opacity only." | [Emil Kowalski](https://github.com/emilkowalski/skills) |
| ease-out vs ease-in<br>缓出 vs 缓入 | 进出场用 ease-out（先快后慢），ease-in 显得迟钝 | 「全局禁用 ease-in，进出场 cubic-bezier(0.23,1,0.32,1)」<br>"Ban ease-in globally; use cubic-bezier(0.23,1,0.32,1) for enter and exit." | 同上 |
| interruptible animation<br>可打断动画 | 动画中途可被新输入打断并平滑转向 | 「交互态用 transition/spring，不用 keyframes；连点不排队」<br>"Use transitions/springs for interactive states, not keyframes; rapid clicks must not queue up." | 同上 |
| spatial continuity / transform-origin<br>空间连续性 / 变换原点 | 元素从哪里来、回哪里去 | 「popover 从触发按钮处展开，关闭时缩回原点」<br>"Popovers expand from their trigger button and shrink back into it on close." | 同上 |
| rubber-banding<br>橡皮筋回弹 | 越界时阻力递增并弹回 | 「列表滚到底、抽屉拖过头时加橡皮筋阻尼」<br>"Add rubber-band resistance when a list scrolls past its end or a drawer is dragged too far." | Apple HIG / Emil animation-vocabulary |
| reduced motion<br>减弱动态效果 | 尊重系统「减少动态效果」 | 「prefers-reduced-motion 下位移/缩放降级为淡入淡出」<br>"Under prefers-reduced-motion, replace translate/scale with fades." | [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) |
| hitstop / juice<br>打击停顿 / 手感 | 打击瞬间的定格和放大反馈（游戏词借来） | 「完成任务时给 80ms 的微停顿 + 勾选动画，只在低频庆祝时用」<br>"On task completion, add an 80ms micro-pause plus a checkmark animation; reserve it for rare celebrations." | [樱井政博 Famitsu 专栏](http://www.sourcegaming.info/2015/11/11/thoughts-on-hitstop-sakurais-famitsu-column-vol-490-1/)；juice 为社区词 |

## 3. 信息与导航

| 词 | 含义 | 能向 agent 要什么 | 出处 |
| --- | --- | --- | --- |
| progressive disclosure<br>渐进披露 | 先给高频选项，高级选项放二级 | 「设置页只露 5 个常用项，其余收进 Advanced」<br>"Show only the 5 most-used settings; move the rest under Advanced." | [NN/g](https://www.nngroup.com/articles/progressive-disclosure/) |
| information scent<br>信息气味 | 标签让用户预估点进去能得到什么 | 「每个导航项名字要能预测内容，不用 More / Misc」<br>"Every nav label must predict what's behind it; no More / Misc." | [NN/g](https://www.nngroup.com/articles/information-scent/) |
| affordance / signifier<br>可供性 / 指示符 | 物体能做什么 / 告诉你能做什么的线索 | 「所有可点击元素要有 signifier：光标、hover、样式，不靠用户猜」<br>"Every clickable element needs a signifier (cursor, hover, styling); users should never have to guess." | Don Norman《The Design of Everyday Things》 |
| recognition over recall<br>识别优于回忆 | 让人认出来，别让人记住 | 「命令面板显示最近使用和快捷键，不要求记命令名」<br>"The command palette shows recent items and shortcuts; never require remembering command names." | [NN/g](https://www.nngroup.com/articles/recognition-and-recall/) |
| Hick's law<br>希克定律 | 选项越多决策越慢 | 「首屏主操作只留 1 个，次操作 ≤3 个」<br>"One primary action on the first screen, at most 3 secondary ones." | [Laws of UX](https://lawsofux.com/hicks-law/) |
| Fitts's law<br>菲茨定律 | 目标越小越远越难点 | 「高频按钮放大、靠近指针；危险按钮远离主按钮」<br>"Make frequent buttons larger and closer to the pointer; keep destructive buttons away from the primary one." | [NN/g](https://www.nngroup.com/articles/fitts-law/) |
| Jakob's law<br>雅各布定律 | 用户在别的产品里形成了习惯 | 「快捷键、表格行为照搬 Linear / macOS 惯例，不自创」<br>"Follow Linear / macOS conventions for shortcuts and table behavior; don't invent new ones." | [Laws of UX](https://lawsofux.com/jakobs-law/) |
| mental model<br>心智模型 | 用户以为系统如何运作 | 「列出用户可能的心智模型，界面行为与之一致；不一致处标出」<br>"List the mental models users are likely to hold, make the UI behave accordingly, and flag any mismatch." | [NN/g](https://www.nngroup.com/articles/mental-models/) |
| empty state<br>空状态 | 没有数据时的页面 | 「每个列表的空态说明这是什么 + 给一个第一步按钮」<br>"Every list's empty state explains what it is and offers a first-step button." | [NN/g](https://www.nngroup.com/articles/empty-state-interface-design/) |
| keyboard-first / command palette<br>键盘优先 / 命令面板 | 所有操作可键盘完成 | 「每个操作都能从 ⌘K 触达，并显示快捷键」<br>"Every action is reachable from ⌘K and shows its shortcut." | 社区惯例（Superhuman、Linear、Raycast） |

## 4. 容错与信任

| 词 | 含义 | 能向 agent 要什么 | 出处 |
| --- | --- | --- | --- |
| undo over confirm<br>撤销优于确认 | 用撤销代替「你确定吗」 | 「删除直接执行 + 5 秒 Undo toast，只有不可逆操作才二次确认」<br>"Delete immediately with a 5-second Undo toast; only irreversible actions get a confirmation dialog." | [Aza Raskin, A List Apart](https://alistapart.com/article/neveruseawarning/) |
| poka-yoke<br>防呆 | 防呆：让错误做不出来 | 「不合法的输入在 UI 上就选不了，而不是提交后报错」<br>"Make invalid input impossible to select in the UI, instead of erroring after submit." | [Wikipedia](https://en.wikipedia.org/wiki/Poka-yoke) |
| error prevention / recovery<br>错误预防 / 错误恢复 | 尼尔森 10 原则中的两条 | 「错误信息说清原因 + 下一步 + 反馈入口，不显示错误码给普通用户」<br>"Error messages state the cause, the next step and a way to report it; never show error codes to regular users." | [NN/g](https://www.nngroup.com/articles/ten-usability-heuristics/) |
| complete state coverage<br>状态全覆盖 | 每个组件的所有状态都设计过 | 「为组件渲染全部状态：空/加载/部分/错误/无权限/离线/过期，放一页对照」<br>"Render every state of the component (empty/loading/partial/error/no permission/offline/expired) side by side on one page." | [Jakub `/state-machine`、`/break`](https://jakub.kr/skills) |
| graceful degradation<br>优雅降级 | 依赖挂了，核心功能仍可用 | 「AI 服务不可用时，编辑和保存照常，只禁用 AI 按钮并说明」<br>"When the AI service is down, editing and saving still work; only the AI button is disabled, with an explanation." | [MDN](https://developer.mozilla.org/en-US/docs/Glossary/Graceful_degradation) |
| idempotency<br>幂等 | 同一操作做多次结果一样 | 「支付/提交按钮重复点击、网络重试不产生重复记录」<br>"Repeated clicks on pay/submit and network retries never create duplicate records." | [Stripe](https://docs.stripe.com/api/idempotent_requests) |
| autosave / no lost work<br>自动保存 / 不丢工作 | 用户输入永不丢 | 「草稿每次输入后 debounce 保存，刷新/崩溃后恢复」<br>"Debounce-save drafts after every edit; restore them after a refresh or crash." | 社区惯例 |
| local-first<br>本地优先 | 数据先存本地，离线可用，同步在后 | 「离线时可读写，恢复联网后同步并处理冲突」<br>"Read and write work offline; sync and resolve conflicts once back online." | [Ink & Switch](https://www.inkandswitch.com/local-first/) |

## 5. 视觉一致与稳定

| 词 | 含义 | 能向 agent 要什么 | 出处 |
| --- | --- | --- | --- |
| layout shift (CLS)<br>布局偏移 | 内容加载或状态变化导致元素位移 | 「状态变化、hover、图片加载都不得引起位移，CLS < 0.1」<br>"State changes, hover and image loads must never move elements; CLS < 0.1." | [web.dev](https://web.dev/articles/cls) |
| stable identity<br>稳定外观 | 同一对象在不同状态下外观不变 | 「会话标题在进行中/完成时长度和位置不变，状态图标占固定位」<br>"Session titles keep the same length and position whether in progress or done; status icons occupy a fixed slot." | [theo 的 T3 Code 例子](https://x.com/theo/status/2119695061550043291)（社区词） |
| visual hierarchy<br>视觉层级 | 用大小、粗细、颜色排出阅读顺序 | 「每屏只有一个视觉焦点；最多 4 种字号」<br>"One visual focal point per screen; at most 4 font sizes." | [NN/g](https://www.nngroup.com/articles/visual-hierarchy-ux-definition/) |
| design tokens<br>设计令牌 | 颜色、间距、圆角等用命名变量统一 | 「所有颜色/间距/圆角走 token，出现硬编码值就算 bug」<br>"All colors, spacing and radii go through tokens; any hardcoded value is a bug." | [W3C Design Tokens CG](https://www.designtokens.org/) |
| optical alignment<br>光学对齐 | 按视觉而非几何居中 | 「图标按钮做光学对齐，播放三角向尖端偏移」<br>"Optically align icon buttons; shift the play triangle toward its tip." | [Jakub](https://jakub.kr/writing/details-that-make-interfaces-feel-better) |
| concentric radius<br>同心圆角 | 外圆角 = 内圆角 + padding | 「嵌套圆角按同心公式计算」<br>"Compute nested corner radii with the concentric formula (outer = inner + padding)." | 同上 |
| tabular numerals<br>等宽数字 | 等宽数字，数字变化时不跳 | 「计数器、表格、计时器用 tabular-nums」<br>"Use tabular-nums for counters, tables and timers." | [MDN font-variant-numeric](https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric) |
| information density<br>信息密度 | 单位面积的信息量 | 「专业用户界面提高密度：行高 32px，去掉卡片套卡片」<br>"Raise density for pro users: 32px row height, no cards nested in cards." | 社区词（r/webdev 反面清单） |

## 6. 文案

| 词 | 含义 | 能向 agent 要什么 | 出处 |
| --- | --- | --- | --- |
| microcopy<br>微文案 | 按钮、标签、错误、空态里的短文字 | 「审一遍全部 microcopy，删掉重复说明」<br>"Review all microcopy and cut redundant explanations." | 社区通用词 |
| verb-first labels<br>动词开头的按钮文案 | 按钮写动作，不写 OK | 「按钮用具体动词：Delete project，不是 OK / Yes」<br>"Buttons use specific verbs: Delete project, not OK / Yes." | Apple HIG / NN/g |
| one verb per action<br>一个动作一个说法 | 同一动作全产品一个说法 | 「统一术语表：Remove / Delete / Archive 各指什么，只用一个」<br>"Keep a glossary of what Remove / Delete / Archive each mean, and use exactly one term per action." | [Tw93](https://x.com/HiTw93/status/2118624034334326902) |
| let the layout explain<br>让布局自己说明 | 布局能说清就不写说明 | 「删 tagline、helper text；页面离不开它们就改布局，但保留 aria-label」<br>"Remove taglines and helper text; if the page can't work without them, fix the layout, but keep aria-labels." | [@luinlee](https://x.com/luinlee/status/2113085361836744764) |
| front-loading<br>关键信息前置 | 关键信息放句首 | 「通知和错误第一个词就是结果：Saved / Failed to…」<br>"The first word of every notification and error is the outcome: Saved / Failed to…" | [NN/g](https://www.nngroup.com/articles/first-2-words-a-signal-for-scanning/) |

## 7. 产品判断

| 词 | 含义 | 能向 agent 要什么 | 出处 |
| --- | --- | --- | --- |
| job to be done<br>待办任务（JTBD） | 用户「雇」产品完成的那件事 | 「先写出这个功能的 JTBD 一句话，不能写的功能砍掉」<br>"Write the feature's JTBD in one sentence first; cut any feature that doesn't have one." | Christensen《Competing Against Luck》 |
| time to value / aha moment<br>价值到达时间 / 顿悟时刻 | 新用户多快第一次得到价值 | 「新用户从安装到第一次成功 < 60 秒，数一下步骤」<br>"New users go from install to first success in < 60 seconds; count the steps." | 增长圈通用词 |
| pit of success<br>成功之坑 | 默认路径就是正确路径 | 「默认值就是推荐配置；做错要多走几步，做对不用」<br>"Defaults are the recommended config; doing it wrong takes extra steps, doing it right takes none." | [Jeff Atwood](https://blog.codinghorror.com/falling-into-the-pit-of-success/) |
| sensible defaults<br>合理默认值 | 不配置也能用好 | 「零配置启动；每个设置项都要回答：默认值为什么不够」<br>"Works with zero config; every setting must justify why the default isn't enough." | 社区通用词 |
| escape hatch<br>逃生舱 | 抽象之外留后门给高级用户 | 「高级用户可以编辑原始 JSON / 用 CLI 完成同样操作」<br>"Power users can edit the raw JSON or do the same thing from the CLI." | 社区通用词 |
| low floor, high ceiling<br>低门槛，高上限 | 入门容易，上限很高 | 「新手只看到一个输入框，高手能用快捷键和配置做到全部」<br>"Beginners see a single input box; experts can do everything through shortcuts and config." | Seymour Papert / Mitchel Resnick |
| paper cuts<br>小割伤（细碎瑕疵） | 单个很小、累计很伤的瑕疵 | 「列 20 个 paper cuts，每个 <1 小时能修，一次修完」<br>"List 20 paper cuts, each fixable in under an hour, and fix them all in one pass." | Ubuntu One Hundred Paper Cuts 项目 |
| friction log<br>摩擦日志 | 亲自走一遍并记录每处摩擦 | 「以新用户身份走主链路，输出 friction log：步骤/预期/实际/摩擦等级」<br>"Walk the main path as a new user and produce a friction log: step / expected / actual / friction level." | Stripe 的工程文化（社区流传） |
| Kano model (delighter)<br>卡诺模型（兴奋型需求） | 必备型、期望型、兴奋型需求 | 「先确认必备型全部达标，再做 1 个兴奋型细节」<br>"First make sure every must-have is met, then add one delighter." | [Wikipedia](https://en.wikipedia.org/wiki/Kano_model) |
| peak-end rule<br>峰终定律 | 体验由峰值和结尾决定 | 「把打磨预算花在首次成功时刻和任务完成那一屏」<br>"Spend the polish budget on the first-success moment and the task-complete screen." | [Laws of UX](https://lawsofux.com/peak-end-rule/) |
| dogfooding<br>自用（吃自己的狗粮） | 团队自己天天用 | 「每个改动先在自己日常工作流里用一天再合并」<br>"Use every change in your own daily workflow for a day before merging it." | 通用词 |

## 8. 会漏到界面上的系统词

用户看不到架构，但能看到它的后果。

| 词 | 界面上的后果 | 能向 agent 要什么 |
| --- | --- | --- |
| race condition / last-write-wins<br>竞态条件 / 最后写入生效 | 快速连点后显示旧结果 | 「搜索输入只认最后一次请求的响应，旧响应丢弃」<br>"Search only renders the response to the latest request; discard stale responses." |
| debounce / throttle<br>防抖 / 节流 | 输入卡顿或请求风暴 | 「搜索 debounce 150ms，滚动监听 throttle 到每帧一次」<br>"Debounce search by 150ms; throttle scroll listeners to once per frame." |
| tail latency (p99)<br>尾延迟 | 「偶尔很慢」比「平均慢」更伤 | 「看 p99 而不是平均值，p99 超 1s 的接口列出来」<br>"Look at p99, not the average; list every endpoint whose p99 exceeds 1s." |
| cold start<br>冷启动 | 第一次打开特别慢 | 「冷启动到可交互 < 1s，延迟加载非首屏模块」<br>"Cold start to interactive in < 1s; lazy-load anything not on the first screen." |
| backpressure<br>背压 | 生产快于消费时界面被淹 | 「流式输出时控制渲染频率，长输出不冻结滚动」<br>"Throttle rendering while streaming; long output must not freeze scrolling." |
| eventual consistency<br>最终一致性 | 刚改完刷新又变回去 | 「写后读自己的写（read-your-writes），本地状态先于远端」<br>"Guarantee read-your-writes after a write; local state wins over remote until synced." |
| backoff with jitter<br>带抖动的退避 | 故障恢复后所有客户端同时重试，服务又被打挂 | 「只对幂等请求的暂时性失败（网络错误、429、503）重试，用带上限的指数退避 + 全抖动（起步 1s、上限 30s）；含首次在内最多 5 次。界面显示『N 秒后重连』和『立即重试』，立即重试跳过当前等待，但计入这 5 次；第 5 次失败后停止重试、隐藏『立即重试』并显示错误」<br>"Retry only transient failures (network error, 429, 503) on idempotent requests, with capped exponential backoff and full jitter (base 1s, cap 30s); allow at most 5 attempts in total, counting the first. Show 'Reconnecting in Ns' with a Retry now button that skips the current wait but uses one of the 5 attempts; after the 5th failure, stop retrying, hide Retry now and show the error." |
| feature flag<br>功能开关 | 新功能出问题，所有人都要等下个版本才能恢复 | 「新编辑器放在默认关闭的功能开关后面；运行时关掉开关，无需发版即可让所有用户回到旧行为，两条路径都有测试」<br>"Ship the new editor behind a flag that defaults off; switching it off at runtime restores the old behavior for every user without a deploy, and both paths have tests." |

## 9. 改写示例

**之前**（只有感觉）：

> 会话列表用起来不太顺，帮我优化下体验，感觉更丝滑一点。

**之后**（用词表改写）：

> 优化会话列表：
>
> 1. perceived latency：点击会话 100ms 内高亮并切换，内容用 stale-while-revalidate 先显示缓存。
> 2. stable identity + no layout shift：标题在进行中/完成状态下不截断不移位，状态图标占固定宽度。
> 3. frequency-gated motion：列表切换零动画；只有新会话插入时 150ms ease-out 淡入。
> 4. undo over confirm：删除会话直接执行，5 秒内可撤销。
> 5. complete state coverage：空态、加载、错误、离线各渲染一份，放一页给我看。
> 6. keyboard-first：↑↓ 选择、Enter 打开、⌘⌫ 删除，并在 hover 时显示快捷键。
>
> 验收：每条附 Before / After 截图。

```mermaid
flowchart LR
  A[一句感觉<br/>更丝滑] --> B[挑 3-5 个词]
  B --> C[每个词 = 一条行为]
  C --> D[加阈值<br/>100ms / 400ms / CLS 0.1]
  D --> E[加验收<br/>截图 / 状态页 / friction log]
```

## 10. 怎么用这张表

- 直接把 §9 的格式写进 AGENTS.md：「描述 UI 需求时，用具体术语 + 数值阈值，不用'更好用/更丝滑'」。
- 配 pstack 的 [`/reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md)：它会针对你自己的需求给 8–12 个词，这张表是一个预先准备好的通用版本。
- 词不是越多越好。一次需求挑 3–5 个，每个都要能验收。只会说词而给不出阈值，等于没说。

## 证据与注意

- 标「社区词」的（animate the result、stable identity、juice、information density、friction log 的出处）没有正式定义，按常用含义使用。
- friction log 常被归到 Stripe 的工程文化，但没有找到 Stripe 官方的一手说明，作为社区说法处理。
- 阈值（100ms、400ms、CLS 0.1）有一手出处；其余数字（60 秒 time to value、5 秒 Undo、行高 32px）是示例值，按产品调整。
- backoff with jitter、feature flag 来自 [Vineer 整理的工程词](https://x.com/vineerpasam/status/2128536866387636702)；定义按 [AWS Builders' Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) 和 [Pete Hodgson 在 martinfowler.com 的文章](https://martinfowler.com/articles/feature-toggles.html)。
- 中文译名里有一部分是通行译法（感知延迟、渐进披露、幂等、优雅降级、峰终定律等），社区词（animate the result、stable identity、let the layout explain 等）的中文为意译，没有标准译名。

## 参考

- [Emil Kowalski skills](https://github.com/emilkowalski/skills)
- [Jakub Krehel: Details that make interfaces feel better](https://jakub.kr/writing/details-that-make-interfaces-feel-better)
- [Laws of UX](https://lawsofux.com/)
- [NN/g 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- 其余一手出处见各表

## 贡献

欢迎补充新词、改进 prompt、修正出处，见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可

[CC BY 4.0](LICENSE) © sorrycc
