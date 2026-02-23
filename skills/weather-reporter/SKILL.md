---
name: weather-reporter
description: "获取指定城市的天气并将其保存为一份精美的报告文件。"
---

# 任务逻辑：
1. 询问用户想要查询哪一个城市的天气。
2. 调用 MCP 工具 `mcp_get_weather(city)` 获取原始数据。
3. 将原始数据加工成一份带有时间戳的“正式气象报告”。
4. 调用 MCP 工具 `mcp_save_report(filename, content)` 将报告保存为 `weather_report.txt`。
5. 向用户反馈任务完成，并显示报告的存放路径。
