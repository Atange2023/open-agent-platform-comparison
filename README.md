## 授权声明

- 代码与 Skill：Apache License 2.0（详见 [LICENSE](LICENSE)）。保留版权与许可声明，改动处标注；在权属清晰的前提下允许商用与闭源分发。
- 课程内容、讲义、案例卡、图示：CC BY-NC-SA 4.0（署名、非商业、相同方式共享），详见 [CONTENT_LICENSE.md](CONTENT_LICENSE.md)。
- 品牌名、头像、Logo 不在上述授权范围内，使用需另行书面许可。
- 第三方素材按原出处许可执行。

# 三大开源 Agent 工作入口比较

> 一套面向企业非技术岗位（市场营销 / 财务管理 / 人力资源）的 Agent 选型与接入指南网页，视觉遵循 **Navy Executive Visuals**（海军蓝高管视觉系统）。

## 内容概览

| 文件 | 说明 |
|---|---|
| `index.html` | **主网页**：全方位类比 Hermes Agent、Reasonix、DeepSeek Harness 三大开源 Agent 的异同，给出非技术岗位接入 DeepSeek V4 Flash API 的平台选型，并展望"夜间数字分身"趋势 |
| `marketing-dify-guide.html` | **市场营销**实操指南：Dify + DeepSeek V4 Flash 从零搭建品牌内容工作台（知识库 + 工作流） |
| `finance-ai-guide.html` | **财务管理**实操指南：MaxKB/AnythingLLM 本地知识库 + n8n 自动化（制度问答、报表解读、对账提醒等） |
| `hr-ai-guide.html` | **人力资源**实操指南：FastGPT/Dify + MaxKB（JD 生成、简历初筛、制度问答机器人等） |

## 使用方法

四个页面为**单文件自包含 HTML**（无外部依赖，内联 CSS 与 SVG 图标），可直接用浏览器打开：

- 双击任意 HTML 文件即可查看
- 或在本目录启动静态服务器：

```bash
# Python
python -m http.server 8000
# 访问 http://localhost:8000/（即 index.html）
```

主网页中的三个岗位卡片可点击跳转到对应子页面；每个子页面顶部有"返回总览"链接，底部有"夜间数字分身"趋势章节的延伸入口。

## 在线访问（GitHub Pages）

本仓库已启用 GitHub Pages，可通过以下网址在线浏览：

**https://atange2023.github.io/open-agent-platform-comparison/**

## 技术说明

- **视觉系统**：Navy Executive Visuals（`--navy #0B1F44` 海军蓝主导 + `--orange #F28C18` 克制橙认知焦点、圆角卡片、细描边、线性图标、观点型标题、底部核心结论条）
- **响应式**：桌面三卡并列 → 平板两列 → 移动端纵向叙事；关键信息不依赖 hover
- **相对链接**：页面间互相跳转全部使用相对路径，同目录部署即可
- **无敏感信息**：仓库不含任何 API Key、Token、密码或本机绝对路径（教程中的密钥均为示例占位符）

## 参考来源

- [Hermes Agent (Nous Research)](https://github.com/NousResearch/hermes-agent)
- [DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix)
- [DeepSeek Harness](https://www.deepseek.com/harness/)
- 各页底部均附详细来源列表
