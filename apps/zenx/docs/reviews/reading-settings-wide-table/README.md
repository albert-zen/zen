# 阅读设置返回后继续查宽表

云端 Linux Chromium 131.0.6778.0，实际 Zen renderer，离线合成 30 轮对话。基线是 #761 合入的精确 `9e65c3493b668e25d34c3942974716b7360b2e7e`；候选是 11 项本地 UI 调整的合并预览，代码未推。两种 viewport 使用同一份回复和未发草稿。

| 窗口 | #761 从侧栏回到线程（原字号） | 候选从设置返回（大一档） | 候选重新查末列 |
|---|---|---|---|
| 1280 × 800 浅色 | [原图](light-merged-return.png) | [原图](light-stack-return.png) | [原图](light-stack-find.png) |
| 960 × 820 深色 | [原图](dark-merged-return.png) | [原图](dark-stack-return.png) | [原图](dark-stack-find.png) |

先在带两张 14 列表格的回复中查末列，退出搜索并滚动到正文可读处。进入「设置 → 外观」；基线没有单独正文放大，使用左栏回线程；候选选择「大」，用设置顶部返回。候选正文 15→18 px、表格 13→15 px，还是同一条回复；第一段盒子顶部相对阅读区域变化不到 1 px，焦点回输入框，未发草稿没变。字变大后标题本身的边界会变化，不声称全文逐像素锁定。

返回设置前两张表分别已横向滚动，返回线程后两版都从表格最左侧重新开始，**本轮未改跨页面的表格横向位置记忆**。候选重新搜索末列仍为 1/1，命中在真实可见区域（该表横滚 262 / 414 px，窗口不横移，另一表不移）；Escape 恢复输入焦点并保留此时横纵位置和草稿。

参照 [VS Code 官方文档](https://code.visualstudio.com/docs/chat/chat-overview) 中独立的 Chat Markdown 字号与聊天内搜索。它说明这些功能存在，不证明相同返回链路。表格间距的同内容实跑仍见 [Streamdown 原图](https://github.com/albert-zen/zen/tree/2a0fdce764e894fd6d73d1f5b2ff743ecab3e972/apps/zenx/docs/reviews/reply-markdown-table-spacing)；它不含设置返回。无同态原生参考或独立整套评分。
