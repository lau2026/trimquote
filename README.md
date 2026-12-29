# TrimQuote

**Check print files, estimate artwork fixes and send clients a clear revision request.** TrimQuote reads PDFs, JPGs and PNGs in the browser. Your files stay on your device.

**[Try the English demo](https://lau2026.github.io/trimquote/en/)** · [中文版](https://lau2026.github.io/trimquote/zh/) · [How to check PDF bleed](https://lau2026.github.io/trimquote/en/pdf-bleed-checker/)

[Watch the 20-second demo](https://lau2026.github.io/trimquote/media/TrimQuote-demo-en.mp4) · [Research report in Chinese](https://lau2026.github.io/trimquote/research/) · [Source data (CSV)](research/evidence.csv)

[![TrimQuote showing the A5 Flower Market flyer with insufficient bleed and text near the cut](preview-en.png)](https://lau2026.github.io/trimquote/en/)

## Try it with the sample flyer

1. Open the demo. The artwork ends at the A5 trim edge, but this job calls for 3 mm of bleed on each side. Two pieces of text are also too close to the cut.
2. Switch between **Guides** and **Trim preview**. A clean trim preview can still hide a bleed problem. Check all four edges.
3. Edit the estimated minutes or uncheck an issue. The sample suggests 8 minutes for bleed and 5 for text. Your shop sets its own rates, free minutes, rounding interval and minimum fee.
4. Choose **Create client proof**. Turn off **Offer fixes** to request a new file, or include a revision quote. Save a PNG or copy the text. The proof language can differ from the interface.

## Using a real file

Set your rates and confirm the print order first. Open one file up to 60 MB. For multi-page PDFs, review and quote one page at a time. Changing pages, files or print specifications resets the current estimates and notes. Changing the interface language keeps your work in place.

The tool checks trim size, bleed, extractable text margins and effective resolution for measurable images. It can flag possible white edges. Inspect those by eye. Review fonts, outlined text, overprint, colors, masks and production proofs separately. TrimQuote never edits the original or collects payments.

**Privacy.** The browser loads the application from GitHub Pages. File processing runs locally. Only language preferences and saved shop settings use browser storage. The link button copies the public sample URL. Exported proofs can contain identifying details, so review them before sharing.

## Try it locally

Download this repository, serve its directory with a local static web server and open the English or Chinese entry. All PDF resources are included. The app uses Mozilla PDF.js 5.6.205 with a worker change to read PDF page boxes. See the in-app help for third-party licenses.

To report a problem, [open an issue](https://github.com/lau2026/trimquote/issues) with your browser, steps and expected result. Use the sample or a synthetic file. Please keep client documents and contact details private.

## 中文版

[打开中文检稿台](https://lau2026.github.io/trimquote/zh/)。用内置 A5 传单试试「辅助线」与「裁后效果」，调整修稿工时后生成客户确认单。界面与确认单可分别选语言。示例费率只用于体验，正式报价前请在「计价设置」保存门店费率。

[打开交互式调研报告](https://lau2026.github.io/trimquote/research/) · [查看 34 条公开线索](research/evidence.csv) · [观看 20 秒英文演示](https://lau2026.github.io/trimquote/media/TrimQuote-demo-en.mp4)

研究覆盖 2026 年 11 月 30 日至 12 月 29 日。线索来自 Reddit、GitHub、Hacker News 和 𝕏，包含求助、功能需求及相邻问题。34 条线索不等同于 34 位付费客户。报告可按平台和主题筛选，并导出 CSV。
