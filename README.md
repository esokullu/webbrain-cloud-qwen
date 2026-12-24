# WebBrain Cloud for Qwen Code

读取云浏览器的当前标签页、查看工作流参数、重放已保存的工作流并核对结果。

Read the active tab in an existing cloud browser, inspect saved workflows and replay one when requested.

## 安装与授权 · Installation

在终端中运行以下命令。 Run this command in a terminal.

```sh
qwen extensions install https://github.com/esokullu/webbrain-cloud-qwen/releases/download/v1.0.0/webbrain-cloud-qwen.zip
```

[GitHub](https://github.com/esokullu/webbrain-cloud-qwen) · [v1.0.0 ZIP](https://github.com/esokullu/webbrain-cloud-qwen/releases/download/v1.0.0/webbrain-cloud-qwen.zip) · [Skill](skills/cloud-browser/SKILL.md)

重启 Qwen Code，输入 `/mcp`，按提示在浏览器中完成授权。请使用同一台电脑完成 WebBrain Cloud 的 OAuth 授权。无需提供 API 密钥。先试试“列出我在 WebBrain Cloud 中保存的工作流及其参数，暂不执行”。

Restart Qwen Code and open `/mcp`. Follow the browser authorization prompt. Complete WebBrain Cloud OAuth on the same computer. No API key is needed. Try “List my saved WebBrain Cloud workflows and their inputs without running them.”

## 权限与费用 · Access and costs

`webbrain.read` 允许读取账户标识、浏览器列表、工作流及运行结果。`webbrain.run` 允许启动和停止任务。提问和重放需要就绪的云浏览器，可能消耗额度。页面内容可能会发送给配置的模型。重放可能修改网站数据，请先确认目标及输入，不要提交密码或密钥。

`webbrain.read` reads your account ID, browsers, workflows and results. `webbrain.run` starts and stops runs. Questions and replays require a ready cloud browser and may use credit. Your configured model can receive page content. Confirm the target and inputs before replaying a workflow that can change website data. Keep credentials out of chat and tasks.

[WebBrain Cloud](https://webbrain.cloud/) · [取消授权 · Disconnect](https://webbrain.cloud/oauth/connections) · [支持 · Support](https://webbrain.cloud/plugin/support) · [隐私 · Privacy](https://webbrain.cloud/plugin/privacy) · [条款 · Terms](https://webbrain.cloud/plugin/terms)

## 许可 · License

Copyright © 2026 WebBrain. [GPL-3.0-or-later](LICENSE) 仅适用于本仓库中的插件文件。商标、标志及云平台不在授权范围内。

The license covers the plugin files in this repository. It grants no rights to WebBrain trademarks or logos. The hosted platform and its server source code are separate.
