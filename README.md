# 高考提分工具箱 · Gaokao Toolkit

> 为高考生做的提分工具箱：把「还差多少分」拆到每一科，把单词复习排成不欠账的节奏，把晚自习 90 分钟排成能执行的时间表。
>
> A study toolkit for China's Gaokao (college entrance exam) students: break a target score down by subject, generate a rolling vocabulary review schedule, and plan a 90-minute evening study session.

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
- 自动计算距离高考天数（次年 6 月 7 日）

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

## 使用方法 / Usage

无需安装、无需联网，任选其一：

1. **直接打开**：下载 `index.html`，用任意浏览器打开即可
2. **在线使用**：访问上方在线预览链接（GitHub Pages）
3. **手机使用**：把文件发到手机，用浏览器打开；界面已做移动端适配

所有计算均在本地浏览器完成，不上传、不收集任何数据。

## 技术栈 / Tech Stack

- 原生 HTML / CSS / JavaScript，单文件，零依赖
- CSS 变量 + Grid/Flex 布局，响应式适配手机与桌面
- 提分拆解算法：以「剩余空间占比」的幂函数为权重分配提分任务
- 复习计划模拟：逐日叠加间隔复习量，计算峰值负担

## 为什么做这个 / Why

备考最难的不是努力，而是不知道力气该往哪使：总分差 100 分，到底哪科提、提多少？
单词背了又忘，是节奏问题还是量的问题？晚自习 90 分钟，怎么分才不浪费？
这个工具把这三个问题变成可以算的数——先算账，再决定。

## 声明 / Disclaimer

提分拆解与复习节奏为估算参考，不构成对成绩的承诺；请结合学校老师的建议调整计划。

## License

MIT
