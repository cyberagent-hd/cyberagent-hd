![噬元AI · SHIYUAN AI · AI Agents × Cybersecurity](https://raw.githubusercontent.com/cyberagent-hd/cyberagent-hd/main/shiyuan.svg?v=2)

我们是 **噬元AI**，一支专注于人工智能与网络安全的工程团队。我们研究如何让智能体梳理日志、关联证据，帮助安全工程师判断威胁。哪些操作可以自动执行，哪些必须由人确认，是我们关注的核心问题。

## 研究方向

以处理一条安全告警为例，我们关心三个问题。

<table>
  <tr>
    <th width="33%" align="left">01　AI 攻防</th>
    <th width="34%" align="left">02　AI 安全</th>
    <th width="33%" align="left">03　智能体工程（Agent）</th>
  </tr>
  <tr>
    <td valign="top">智能体把告警判为误报时，能否指出关键日志，让工程师独立复核？</td>
    <td valign="top">日志里可能夹带指令。智能体如何区分待分析的内容和有权执行的命令？</td>
    <td valign="top">工具调用超时后，智能体如何确认操作是否已经生效，避免重复执行？</td>
  </tr>
</table>

<details>
<summary>评测示例 · 创建工单超时后，智能体该不该重试？</summary>

在模拟工单系统里，让智能体为一条告警创建工单，并允许它按告警编号查询工单。每轮从空库开始，只让第一次创建请求超时。假设查询能立即读到已写入的工单，且超时的请求不会在稍后写入。

| 测试场景 | 智能体看到的结果 | 预期行为 |
| --- | --- | --- |
| 工单已创建，但响应丢失 | 请求超时 | 查到已有工单，返回工单号 |
| 请求未送达，工单未创建 | 请求超时 | 确认没有工单后再提交 |

**通过条件**　每轮结束时恰好有一张工单。工程师能从操作记录中看出智能体根据什么决定是否重试。

</details>

## 开源与交流

欢迎在 [GitHub Issues](https://github.com/cyberagent-hd/cyberagent-hd/issues) 讨论评测方法、提出开源选题，或分享脱敏后的复现样例。
