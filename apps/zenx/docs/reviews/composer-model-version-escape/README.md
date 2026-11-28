# 选择同名模型，以及 Esc 后继续用键盘

Linux Chromium 131、1×、离线合成目录，实际 Zen App 渲染层，在新会话中先写入未发主草稿。基线是已合并 #761 的精确提交 `9e65c3493b668e25d34c3942974716b7360b2e7e`。另有两个单点对照：移除版本副标签（不是旧版全量构建），或仅修复 Esc 焦点（候选未部署）。无模型、发送或 Host 配置调用。

| 状态 | 1280 × 820 浅色中文 | 960 × 820 深色英文 |
|---|---|---|
| 仅移除版本副标签 | [原图](light-no-version.png) | [原图](dark-no-version.png) |
| #761 显示同名版本 ID | [原图](light-merged-versions.png) | [原图](dark-merged-versions.png) |
| #761 Esc 后焦点丢到页面根部 | [原图](light-merged-escape.png) | [原图](dark-merged-escape.png) |
| 仅修复 Esc，模型按钮焦点环可见 | [原图](light-focus-escape.png) | [原图](dark-focus-escape.png) |

1. 展开同一供应商的模型列表。两条 Text Stable 的能力一样，#761 能同时看到两条完整版本 ID，第三条非重名模型仍无副标签。按方向键仅改变焦点；搜索后缀可定位第二条，只有 Enter 才改变选中项。
2. 键盘移到第二条后按 Esc：三组都关闭且未更换已选项；#761 和去副标签对照把焦点丢到 BODY。焦点候选返回同一模型按钮，可直接 Enter 重开。点菜单外输入框仍保留鼠标点到的焦点，没有强制拉回。
3. 选中同名第二条以后，闭合按钮仍沿用同一个短模型名；重新打开能从副标签和勾选核对确切版本。本候选未改闭合标签或选择语义。草稿始终未发送。

[Cherry Studio #13654](https://github.com/CherryHQ/cherry-studio/pull/13654) 的 [作者原图](https://github.com/user-attachments/assets/95acab82-f238-46c6-92e5-034c7323cc3c) 是相同的辨认任务（真实 Copilot 示例模型名，不是相同合成目录；不证明其 Esc 行为）。Esc 参考 [W3C APG 的菜单键盘规则](https://www.w3.org/WAI/ARIA/apg/patterns/menubar/#keyboard-interaction)，不是同态竞品实跑或新评分。只存证据，没有加入产品代码。
