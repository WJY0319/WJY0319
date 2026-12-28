# 你好，我是 WJY0319 👋

我做 Web 开发，最近在研究如何用浏览器自动化核对网站的隐私声明。下面三个项目都可以直接在浏览器里体验。

## [AI Privacy Auditor · AI 隐私审计](https://github.com/WJY0319/ai-privacy-auditor)

**点击「拒绝」后，网站还会向哪些第三方发送请求？**

我用 Playwright 在隔离的浏览器里记录跨站请求和 Cookie 元数据，再把观察结果与隐私政策原文逐项对照。复核时可以回到对应条款，比较整改前后的变化，并导出 PDF 报告。

[体验交互演示](https://wjy0319.github.io/ai-privacy-auditor/) · [查看源码](https://github.com/WJY0319/ai-privacy-auditor) · [下载桌面版](https://github.com/WJY0319/ai-privacy-auditor/releases/latest)

> 演示使用模拟数据。试试切换电商、SaaS 工作区和企业官网，看看每条发现背后的证据。

## [Global Translate · 全球翻译](https://github.com/WJY0319/global-translate-showcase)

**切换语言时，缺少译文的按钮会怎样？**

我做了一套可嵌入网页的 JavaScript SDK，并提供 React 和 Vue 接入示例。展示版用预约页演示原文回退和词典差异比较。试着补齐最后一条中文译文，再切换到日语，看看两份词典如何独立更新。

[体验交互演示](https://wjy0319.github.io/global-translate-showcase/) · [项目介绍与精选源码](https://github.com/WJY0319/global-translate-showcase) · [查看测试](https://github.com/WJY0319/global-translate-showcase/blob/main/test.mjs)

## [FuelCheck Wuxi · 油探无锡](https://github.com/WJY0319/fuelcheckwuxi-showcase)

**为了更低的油价多开几公里，划算吗？**

我做了一款支持离线使用的油价比价 PWA，用 SQLite 管理油站和价格记录。展示版用三座模拟油站计算绕路成本。把加油量从 40 L 调到 10 L，看看为什么推荐会从湖畔站变成近邻站。

[体验交互演示](https://wjy0319.github.io/fuelcheckwuxi-showcase/) · [项目介绍与精选源码](https://github.com/WJY0319/fuelcheckwuxi-showcase) · [查看测试](https://github.com/WJY0319/fuelcheckwuxi-showcase/blob/main/test.mjs)
