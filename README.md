# WebBrain Cloud for Qwen Code

**保存一次，并行重放。** 将 WebBrain 浏览器扩展中保存的工作流导入云端，或把一次成功的 Cloud Act 任务保存为工作流。在 2 至 10 个已就绪的独立云浏览器中同时重放，分别传入参数、查看结果。也可以用同一个问题对比各浏览器当前标签页的内容。

**Save once. Replay in parallel.** Import a workflow from the WebBrain browser extension into Cloud or save a successful Cloud Act task as a workflow. Replay it across 2–10 independent, ready cloud browsers with separate inputs and results. You can also ask one question across all their active tabs.

## 安装与授权 · Installation

在终端中运行以下命令。 Run this command in a terminal.

```sh
qwen extensions install https://github.com/esokullu/webbrain-cloud-qwen/releases/download/v1.1.0/webbrain-cloud-qwen.zip
```

[GitHub](https://github.com/esokullu/webbrain-cloud-qwen) · [v1.1.0 ZIP](https://github.com/esokullu/webbrain-cloud-qwen/releases/download/v1.1.0/webbrain-cloud-qwen.zip) · [Skill](skills/cloud-browser/SKILL.md)

重启 Qwen Code，输入 `/mcp`，按提示在浏览器中完成授权。请使用同一台电脑完成 WebBrain Cloud 的 OAuth 授权。无需提供 API 密钥。先试试“列出我在 WebBrain Cloud 中保存的工作流及其参数，暂不执行”。

Restart Qwen Code and open `/mcp`. Follow the browser authorization prompt. Complete WebBrain Cloud OAuth on the same computer. No API key is needed. Try “List my saved WebBrain Cloud workflows and their inputs without running them.”

## 试一试 · Try it

- “将已成功的 Cloud Act 任务 `<run_id>` 保存为‘查看运费’。先不要运行。”
- “等我确认账户和参数后，在‘零售’和‘批发’两个浏览器中并行重放‘查看运费’，分别报告结果。”
- “Save successful Cloud Act run `<run_id>` as Check shipping. Leave the browsers unchanged.”
- “After I confirm both targets and inputs, replay Check shipping in Retail and Wholesale and report each result.”

## 权限与费用 · Access and costs

`webbrain.read` 用于读取账户标识、浏览器、工作流和结果。提问与重放还需要 `webbrain.run`，保存工作流则需要 `webbrain.workflows.write`。原浏览器必须保留任务记录。如果之前未授予写入权限，请重新连接并授权。

`webbrain.read` covers your account ID, browsers, workflows and results. Questions and replays also need `webbrain.run`. Saving a workflow requires `webbrain.read` and `webbrain.workflows.write`. The original browser must still have the task trace. Reconnect to grant the new permission if needed.

每次运行都可能消耗额度。浏览器配置的模型可能会收到页面内容。重放可能修改网站数据，请先逐一核对账户、起始页面和参数。请勿提供密码或密钥。逐个检查结果，避免自动重试造成重复操作。

Each run may use credit. The browser’s configured model can receive page content. Replays can change website data. Confirm the account, starting page and inputs for every browser first. Keep credentials out of requests. Check each result separately and avoid automatic retries.

[WebBrain Cloud](https://webbrain.cloud/) · [取消授权 · Disconnect](https://webbrain.cloud/oauth/connections) · [支持 · Support](https://webbrain.cloud/plugin/support) · [隐私 · Privacy](https://webbrain.cloud/plugin/privacy) · [条款 · Terms](https://webbrain.cloud/plugin/terms)

## 许可 · License

Copyright © 2026 WebBrain. [GPL-3.0-or-later](LICENSE) 仅适用于本仓库中的插件文件。商标、标志及云平台不在授权范围内。

The license covers the plugin files in this repository. It grants no rights to WebBrain trademarks or logos. The hosted platform and its server source code are separate.
