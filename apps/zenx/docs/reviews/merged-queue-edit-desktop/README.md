# 编辑排队消息，保留另一份主草稿

产品基线是 #761 精确合并提交 `9e65c3493b668e25d34c3942974716b7360b2e7e`。1280 × 800、1×、Linux Chromium 131，真实 Sidebar 与 ThreadView 的现有合成夹具。三条标为下一轮的消息、正在运行的合成会话及单独主草稿；这不是 Electron、真实 Host 或服务端执行验证。未修改产品代码。

| 状态 | 浅色中文 | 深色英文 |
|---|---|---|
| 独立编辑中，未保存 | [原图](light-edit.png) | [原图](dark-edit.png) |
| Esc 放弃本次编辑，光标回第二条的编辑按钮 | [原图](light-cancel.png) | [原图](dark-cancel.png) |
| Ctrl+Enter 保存，仍是原来的第二条 | [原图](light-saved.png) | [原图](dark-saved.png) |

1. 从第二条的 Steer 动作 Tab 到编辑按钮，Enter 打开独立编辑框。原文获得输入焦点，保存按钮可点；修改文字不更新队列或主草稿。
2. Esc 关闭，焦点回同一个铅笔，三条均不变，受控服务零调用。再打开仍是原文。
3. 改字并 Ctrl+Enter，恰好一次编辑请求，只更改第二条的文字。三条 ID、顺序、相邻两条和主草稿不变，未调用发送；焦点仍回该编辑按钮。
4. 从第一条队列来源用 Enter [打开来源会话](light-source.png)，返回原会话后，刚保存的队列编辑和未发草稿都在。

[当前 T3 官方文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/composer.md#send-while-the-agent-is-working)明确区分保存排队内容和恢复旧草稿；不同处是它复用主输入框，Zen 用独立编辑框。[T3 #40763 的作者同类录屏](https://github.com/pingdotgg/t3code/pull/40763#evidence)已在前一轮核看，覆盖编辑期间条目出队的竞态，不是本轮正常取消/保存，也不是自行运行的同态参考。这里不重复把竞态或文档当正常操作的同行视觉评分。
