# 高考提分工具箱 · Gaokao Toolkit

> 为高考生做的提分工具箱：把「还差多少分」拆到每一科，把单词复习排成不欠账的节奏，把晚自习 90 分钟排成能执行的时间表——再用闯关和错题本，把计划变成每天的行动。
>
> A study toolkit for China's Gaokao (college entrance exam) students: break a target score down by subject, generate a rolling vocabulary review schedule, plan a 90-minute evening study session — then turn the plan into daily action with a quest map and a mistake notebook.

**在线预览 / Live demo:** （部署 GitHub Pages 后填入链接 / link to be added after enabling GitHub Pages）

![纯本地计算](https://img.shields.io/badge/privacy-100%25%20local-brightgreen)
![单文件](https://img.shields.io/badge/single--file-HTML-blue)
![无依赖](https://img.shields.io/badge/dependencies-none-lightgrey)

---

## 功能 / Features

### 1. 📊 总分计算器 / Score Calculator
- 输入六科当前分数与目标总分，自动计算差距
- 按各科得分率与剩余提分空间加权拆解：弱科分到更多提分任务，强科以守住为主
- 单科目标封顶满分的 92%，避免不切实际的假设
- 给出「平均每周需涨多少分」，把大目标拆成可执行的周节奏
- 自动计算距离高考天数（次年 6 月 7 日）；输入自动保存，刷新不丢

### 2. 🔤 英语单词滚动复习计划 / Vocabulary Review Planner
- 输入生词总数与计划天数，生成每日新词量
- 「一背四复习」节奏：初背后按 +1 / +3 / +7 / +15 天滚动复习
- 模拟每一天的真实负担（新词 + 叠加复习），提前标出峰值日
- 按碎片时段拆分（如 54 词拆成 3 次 × 18），估算峰值日耗时

### 3. ⏱ 晚自习 90 分钟分配器 / Evening Study Planner
- 按主攻科目自动排时间表：主攻 55% / 英语阅读 33% / 收尾 12%
- 支持作文日模式（阅读减 1 篇 + 作文仿写）
- 主攻为英语时自动合并阅读与单词复习
- 生成带具体钟点的可执行时间表

### 4. 🗺️ 提分闯关模式 / Score Quest Mode
- 12 关地图：摸清家底 → 单词开局 → 错题建档 → … → 决战高考，关卡顺序解锁
- 每关 3 个可执行任务，勾选完成后按完成质量领星（勉强 ⭐ / 达标 ⭐⭐ / 优秀 ⭐⭐⭐）
- 累计星星（满分 36）对应称号：新手 → 青铜 → 白银 → 黄金 → 钻石 → 王者
- 地图节点、星级与进度保存在 localStorage，可重置重打

### 5. 📕 错题收集本 / Mistake Notebook
- 增删查改：科目 + 错因（概念不清/计算失误/审题漏条件…）+ 题目 + 正确思路
- 一键标记掌握，统计总数 / 已掌握 / 掌握率
- 按关键词、科目、掌握状态三重筛选
- 一键导出为文本并复制，方便粘贴到笔记软件
- 全部数据只存本机浏览器，不上传

## 使用方法 / Usage

无需安装、无需联网，任选其一：

1. **直接打开**：下载 `index.html`，用任意浏览器打开即可
2. **在线使用**：访问上方在线预览链接（GitHub Pages）
3. **手机使用**：把文件发到手机，用浏览器打开；界面已做移动端适配

所有计算与进度（输入、闯关星级、错题本）均保存在本地浏览器（localStorage），不上传、不收集任何数据。

## 技术栈 / Tech Stack

- 原生 HTML / CSS / JavaScript，单文件，零依赖
- CSS 变量 + Grid/Flex 布局，响应式适配手机与桌面
- 提分拆解算法：以「剩余空间占比」的幂函数为权重分配提分任务
- 复习计划模拟：逐日叠加间隔复习量，计算峰值负担
- 闯关与错题本状态机 + localStorage 持久化

## 为什么做这个 / Why

备考最难的不是努力，而是不知道力气该往哪使：总分差 100 分，到底哪科提、提多少？
单词背了又忘，是节奏问题还是量的问题？晚自习 90 分钟，怎么分才不浪费？
计划做出来了，又怎么保证每天真的执行、错题真的清账？
这个工具把这些问题变成可以算的数、可以打的关、可以清的账——先算账，再决定，然后一天一天打下去。

## 声明 / Disclaimer

提分拆解与复习节奏为估算参考，不构成对成绩的承诺；请结合学校老师的建议调整计划。

## License

MIT
