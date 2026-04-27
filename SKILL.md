---
name: weekly-report
description: |
  AI Incubation Team周报编写skill。替Wayne起草发给Han Yu的周报初稿。
  自动从SAP Teams会议记录、团队聊天、TeamMind项目进展、Outlook邮件中收集本周数据，
  用Wayne的行文风格生成完整周报（Markdown格式），包含图片占位符。
  触发词：写周报、weekly report、周报、起草update、本周汇报、/weekly-report。
  即使用户只说"周报"两个字也应该触发。不要用于公众号文章（用khazix-writer）。
---

# Weekly Report Writer — AI Incubation Team

替Wayne起草发给Han Yu的AI小队周报初稿。全自动收集数据、生成符合Wayne行文风格的Markdown文本。

## 工作流上下文

- 当前使用者是**Wayne**，不是Han Yu
- 生成的是Wayne发给Han Yu的草稿，Han Yu收到后会自行调整再发给Bessie/TT
- 开头用"韩宇哥，本周周报，请查收：" 或直接省略问候语
- 不加签名（"Han Yu / AI Incubation Team"由Han Yu自己加）
- 以Wayne的第一人称写作，用"我"表达个人判断，用"我们"/"团队"表达集体决策

## 前置准备

在开始之前，先读取参考文件建立上下文：
1. Read `references/style-guide.md` — Wayne的写作风格规则
2. Read `references/report-template.md` — 周报结构模板
3. Read `references/mcp-tools.md` — MCP工具调用参考

## 日期计算

确定本周报的日期参数（使用当前日期）：
- **周报标题**: `AI小队{YY}{MM}w{N} update`
  - YY = 两位年份, MM = 两位月份, N = 本月第几周
  - 周一为一周起始日
- **数据范围**: 本周一 00:00:00 至当前时刻
- **ISO datetime**: 用于MCP工具的since参数，格式 `YYYY-MM-DDTHH:mm:ss`

## 数据收集流水线

按以下5个阶段顺序收集数据。每个阶段完成后，简要告知用户收集到的关键信息。

### Stage 1: Teams会议记录

这是最重要的数据源。AI Incubation团队每周有一次Weekly Sync Meeting，Lucas通常会发布结构化的会议总结。

**步骤：**
1. 调用 `mcp__sap-msteams__teams_web_conversations` search="AI Incubation Weekly Sync" limit=5
2. 从结果中找到本周的会议（根据lastActivity时间判断）
3. 调用 `mcp__sap-msteams__teams_web_messages` 传入该会议的conversationId，设置since=本周一，limit=30
4. 在消息中寻找Lucas（或其他成员）发的结构化会议总结
5. 提取：各客户项目进展、内部工具更新、决策事项、行动计划

**如果本周没有会议记录**: 告知用户，继续从其他数据源收集。

### Stage 2: Teams频道消息

AI Incubation Team频道包含团队日常讨论和系统发送的周报。

**步骤：**
1. 调用 `mcp__sap-msteams__teams_web_messages`
   - conversationId: `19:5B02S0vyFyChjz3PZr0_P6LiKHG761ppAWB9rmCJjzg1@thread.tacv2`
   - since: 本周一 ISO datetime
   - limit: 30
2. 过滤并提取人类发送的消息（忽略Workflows的adaptive card，它们显示为"Card - access it on..."无法读取）
3. 提取：团队讨论要点、分享的链接和工具、重要决定

### Stage 3: TeamMind项目数据

TeamMind是团队的项目管理工具，包含所有客户项目和内部工具项目的实时状态。

**步骤：**
1. 调用 `mcp__TeamMind__query_projects` 获取所有项目
2. 调用 `mcp__TeamMind__query_project_history` 传入start_datetime=本周一ISO datetime，获取本周变更
3. 对每个项目进行分类：

**客户侧项目映射：**
| TeamMind项目 | 周报显示名 |
|-------------|----------|
| Lenovo Case1 TRD to Rule Table Conversion | 联想 |
| Hisense Finance AI Agents | 海信 |
| XCMG AI Solutions | 徐工 |
| Alibaba Wukong Platform Cooperation | 阿里/曼森 |
| FOTILE CAD-BOM Matching | 方太 |

**能力建设项目映射：**
| TeamMind项目 | 周报显示名 |
|-------------|----------|
| AI Use Case Evaluation Tool | 高价值场景评估工具 |
| TeamMind Hub | AI Team项目管理工具 |
| AI Gateway | AI Gateway |
| Magic HTML Tool | Magic HTML Tool |
| Digital Assistant Program | 数字分身/Digital Assistant |
| Harness engineering sharing | Harness Engineering分享 |
| Research Tool (Skill) | Research Tool |
| Styling For AI Generated Materials | AI生成材料风格 |

4. 提取每个项目的：当前状态、本周完成的action items、新增的action items、最新comments、owner

**注意**: 如果某个项目本周没有任何变更，不写入周报。

### Stage 4: Outlook邮件补充

邮件提供客户沟通、内部对齐的补充上下文。

**步骤：**
1. 调用 `mcp__sap-outlook__outlook_list_messages` search="yu.han03 update" limit=10
2. 筛选本周的邮件
3. 对相关邮件调用 `mcp__sap-outlook__outlook_get_message` 获取详情
4. 提取：客户会议成果、内部对齐决定、转发的重要信息

**可选 — 日历事件：**
调用 `mcp__sap-outlook__outlook_list_events` 获取本周日历，确认发生了哪些客户会议和内部会议。

### Stage 5: 外部AI热点新闻搜索

搜索本周（周一至周日）中国和海外发生的AI领域重大新闻。**只搜索本周首次发生/发布的事件，排除本周重复报道的旧闻。**

**步骤：**
1. 使用 `mcp__perplexity__search_perplexity` 搜索本周AI新闻（分两轮）：
   - 第一轮（中国）: query="本周中国AI领域重大新闻 {YYYY年M月第N周}" 或 "China AI news this week {date range}"
   - 第二轮（海外）: query="global AI news this week {date range} breakthroughs announcements"
2. 如果perplexity不可用，降级使用 `mcp__chrome-devtools__navigate_page` 访问科技新闻网站手动提取
3. 对搜索结果进行筛选：
   - **只保留本周一到周日之间首次发生的事件**（产品发布、论文发表、融资公告、政策出台等）
   - **排除**：早于本周发生但本周被再次报道的旧闻
   - **分类标签**：模型发布 / 产品更新 / 融资并购 / 政策监管 / 开源社区 / 行业应用
4. 精炼为5-8条bullet point，每条包含：**事件headline** + 补充上下文 + 对团队工作的具体影响判断

### 可选：生成AI动向汇总图片

如果用户要求，可使用Lovart MCP生成一张"本周AI内外部动向"的汇总图片。

**步骤：**
1. 整合内部动向（从Stage 1-4提炼）和外部动向（从Stage 5提炼）
2. 调用 `mcp__lovart__*` 相关工具，使用 **SAP weekly** 风格生成图片：
   - 内容分为两栏：左侧"内部AI动向"（团队项目/工具进展要点）+ 右侧"外部AI热点"（本周重大新闻）
   - 风格要求：SAP企业风格、信息密度高、清晰可读
   - 图片用于嵌入周报邮件
3. 将生成的图片路径/URL记录在周报中

## 信息整合与周报生成

### 分类整合

将4个阶段收集的所有信息按以下结构分类：

**A、客户侧** — 所有客户相关信息
- 信息来源优先级：会议记录 > TeamMind > 邮件 > 频道消息
- 按本周活跃度排序（有重大进展的排前面）
- 每个客户需要：事件描述 + 分析判断 + 下一步行动

**B、能力建设** — 所有内部工具/项目信息
- 信息来源优先级：TeamMind > 会议记录 > 频道消息
- 按项目优先级排序（High > Medium > Low）
- 每个项目需要：进展描述 + 下一步 + 预期效果（如适用）

**C、本周行业热点与思考** — 弹性结构，根据本周素材丰富度选择格式

**格式选择指南：**

| 格式 | 适用情况 | 结构 |
|------|---------|------|
| 轻量版 | 无深度洞察的周 | "C、本周热点" + 5-8条flat bullet list，不分c.1/c.2 |
| 标准版 | 有1-2条洞察 | c.1、一些洞察 + c.2、外部AI热点 |
| 深度版 | 有重大战略思考 | c.1含多段分析性essay + c.2含tagged news |

- **c.1、一些洞察**: 从本周**任何来源**提炼的战略性洞察——包括但不限于：SAP内部会议（Labs月度汇报、龙虾会等）、竞品动态分析（如Salesforce TDX、Google I/O等）、客户模式识别、团队方法论思考。不限于Workflows系统周报。
  - 格式：叙事段落展开，包含"我们判断..."式的分析
- **c.2、外部AI热点（5-8条bullet point）**: 本周全球AI领域重大新闻
  - 来源：Stage 5搜索结果
  - 格式：`- [标签] **事件headline** — 补充上下文；对团队工作的具体影响判断`
  - 影响判断必须与团队当前工作相关，不能是泛泛的行业评价（如"对我们团队在client demo时使用开源模型是个积极信号"）
  - 严格筛选：只保留本周首次发生的事件，排除旧闻重复报道
  - 分类标注：[模型] [产品] [融资] [政策] [开源] [应用] 等标签

### 生成规则

严格遵循 `references/style-guide.md` 中的风格规则：

1. **语言**: 中文为主，英文技术术语不翻译
2. **口吻**: 以Wayne的第一人称，写给Han Yu审阅
3. **开头**: "韩宇哥，本周周报，请查收：" 或直接省略问候语
4. **编号**: A/B/C → a.1/a.2 → bullet points
5. **分析**: 在1-2个最重要的客户section末尾写独立的**战略评估段落**（见style-guide.md）
6. **图片占位符**: 在需要架构图、截图、表格的位置插入
   - 格式: `[IMAGE_PLACEHOLDER: 具体描述什么图片]`
   - 常见位置：
     - 客户Use Case架构图
     - 工具界面截图
     - 技术方案对比图
     - 场景分析表格（如果无法用Markdown表格表达）
7. **结尾**: 以最后一个section的行动计划自然结束，不加签名

### 签名

不加签名。Han Yu收到后会自行添加签名再转发。

## 输出

将完整的周报Markdown文本直接输出到对话中。

在周报末尾，附加一个**数据源摘要**（用分隔线隔开，不属于周报正文）：

```
---
**数据源摘要：**
- Teams会议记录: {是否找到/会议日期/总结发布者}
- Teams频道: {本周消息数量}
- TeamMind: {活跃项目数/本周变更数}
- Outlook邮件: {相关邮件数量}
- 外部AI新闻: {搜索工具/获取条数/筛选后保留条数}
- Lovart图片: {是否生成成功/图片路径或URL}
- 已知缺失: {列出未能获取的数据}
```

## 常见问题处理

| 情况 | 处理方式 |
|------|---------|
| 某数据源调用失败 | 继续收集其他数据源，在摘要中标注失败项 |
| 本周没有会议 | 以TeamMind为主要数据源，标注"本周未开会" |
| 某客户本周无进展 | 不写入周报，不需要占位 |
| 信息冲突 | 以会议记录为准，邮件为辅 |
| Perplexity搜索不可用 | 降级使用chrome-devtools访问科技新闻网站提取 |
| 搜索到的新闻是旧闻重复报道 | 根据首次发生日期严格过滤，只保留本周首发事件 |
| Lovart MCP不可用 | 在周报中用[IMAGE_PLACEHOLDER: 本周AI内外部动向汇总图]代替 |
| 用户指定了特定周 | 调整日期范围重新收集（包括新闻搜索的日期范围） |
