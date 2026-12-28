<img src="./assets/profile.svg" width="100%" alt="WJY0319 · Frontend Engineering &amp; Browser Automation">

## About me · 关于我

I build web tools that make hidden details visible, from the requests a website sends to the cost of a longer drive.

我专注于前端工程与浏览器自动化。最近在做网站隐私审计，也开发了网页翻译 SDK 和一款帮无锡车主比较加油成本的应用。

**Try a demo · 直接体验**　 [Privacy · 隐私审计](https://wjy0319.github.io/ai-privacy-auditor/)　·　[Translate · 全球翻译](https://wjy0319.github.io/global-translate-showcase/)　·　[FuelCheck · 油探无锡](https://wjy0319.github.io/fuelcheckwuxi-showcase/)

## Selected projects · 精选项目

<a href="https://github.com/WJY0319/ai-privacy-auditor"><img src="./assets/privacy.svg" width="100%" alt="AI Privacy Auditor · AI 隐私审计"></a>

**Which third parties does a site still contact after you reject cookies?**  
点击「拒绝」后，网站还会向哪些第三方发送请求？

My tool links browser requests to privacy policy clauses so reviewers can compare evidence before and after a fix.

我用 Playwright 记录跨站请求和 Cookie 元数据，逐条对照隐私政策。复核时可以定位原文、比较整改前后的证据，并导出 PDF 报告。

[Live demo · 模拟报告](https://wjy0319.github.io/ai-privacy-auditor/)　/　[Source · 源码](https://github.com/WJY0319/ai-privacy-auditor)　/　[Desktop · 桌面版](https://github.com/WJY0319/ai-privacy-auditor/releases/latest)

<a href="https://github.com/WJY0319/global-translate-showcase"><img src="./assets/translate.svg" width="100%" alt="Global Translate · 全球翻译"></a>

**What happens when a button label has no translation?**  
切换语言时，按钮少了一条译文怎么办？

The SDK falls back to the original label. Add the missing Chinese translation, then switch to Japanese to check that its dictionary is unchanged.

我做了一套可嵌入网页的 SDK，缺少译文时保留原文。在预约页补齐中文后，覆盖数从 4/5 变为 5/5，切到日语仍是 4/5。

[Live demo · 试用](https://wjy0319.github.io/global-translate-showcase/)　/　[Selected code · 精选源码](https://github.com/WJY0319/global-translate-showcase/blob/main/model.mjs)　/　[Tests · 测试](https://github.com/WJY0319/global-translate-showcase/blob/main/test.mjs)

<a href="https://github.com/WJY0319/fuelcheckwuxi-showcase"><img src="./assets/fuel.svg" width="100%" alt="FuelCheck Wuxi · 油探无锡"></a>

**When does cheaper fuel justify a longer drive?**  
油价便宜多少，才值得多开几公里？

My offline-friendly app includes the extra fuel used on a round trip. In the demo, a detour saves ¥4.35 at 40 L. At 10 L, the nearest station wins.

我把额外往返的油费算进了加油总成本。按演示油价和默认油耗，加 40 升时绕路能省 4.35 元，改成 10 升时，最近的油站更划算。

[Live demo · 试用](https://wjy0319.github.io/fuelcheckwuxi-showcase/)　/　[Selected code · 精选源码](https://github.com/WJY0319/fuelcheckwuxi-showcase/blob/main/model.mjs)　/　[Tests · 测试](https://github.com/WJY0319/fuelcheckwuxi-showcase/blob/main/test.mjs)

## Toolbox · 技术栈

| Focus · 方向 | Tools · 工具 |
| --- | --- |
| Frontend · 前端开发 | `JavaScript` `React` `Vue` `PWA` |
| Backend · 服务端 | `Python` `FastAPI` `Node.js` `SQLite` |
| Automation · 自动化 | `Playwright` `GitHub Actions` |

[Recent work · 最近提交](https://github.com/WJY0319/ai-privacy-auditor/commits/)　·　[Releases · 版本发布](https://github.com/WJY0319/ai-privacy-auditor/releases)　·　[All repositories · 全部仓库](https://github.com/WJY0319?tab=repositories)
