# 你好，我是 WJY0319 👋

我做 Web 开发，最近在研究如何用浏览器自动化核对网站的隐私声明。这里有三个我做过的项目，分别从一个具体问题出发。

## [AI Privacy Auditor · AI 隐私审计](https://github.com/WJY0319/ai-privacy-auditor)

**点击「拒绝」后，网站还会向哪些第三方发送请求？**

我用 Playwright 在隔离的浏览器里记录跨站请求和 Cookie 元数据，再把观察结果与隐私政策原文逐项对照。复核时可以回到对应条款，比较整改前后的变化，并导出 PDF 报告。

[体验交互演示](https://wjy0319.github.io/ai-privacy-auditor/) · [查看源码](https://github.com/WJY0319/ai-privacy-auditor) · [下载桌面版](https://github.com/WJY0319/ai-privacy-auditor/releases/latest)

> 演示使用模拟数据。试试切换电商、SaaS 工作区和企业官网，看看每条发现背后的证据。

## FuelCheck Wuxi · 油探无锡

**为了更低的油价多开几公里，划算吗？**

我做了一个可离线使用的手机网页应用。选好油号和搜索范围后，输入车辆油耗和计划加油量，就能看到扣除绕路油费后能省多少钱，以及至少加多少升才划算。

`PWA` · `SQLite` · 原型使用演示油价，源码暂未公开

## Global Translate · 全球翻译

**已有多语言译文，怎样让现有网站用上它们？**

我把语言切换功能做成了可嵌入网页的 JavaScript SDK。访客切换语言时，页面加载网站预先配置的译文，缺少翻译的部分保留原文。我还准备了 React 和 Vue 接入示例，方便开发者在自己的页面上验证效果。

`JavaScript` · `React` · `Vue` · 离线测试版，源码暂未公开
