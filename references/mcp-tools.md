# MCP工具调用参考

## Stage 1: Teams会议记录

### 查找会议
```
mcp__sap-msteams__teams_web_conversations
  search: "AI Incubation Weekly Sync"
  limit: 5
```
返回会议列表，找到本周的会议conversationId。

### 获取会议消息
```
mcp__sap-msteams__teams_web_messages
  conversationId: {从上一步获取}
  since: {本周一 ISO datetime, e.g. "2026-04-14T00:00:00"}
  limit: 30
```
关键信息在from="Lu, Lucas"的消息中 — Lucas通常会发布结构化的会议总结。
会议总结格式: 分条列出各项目讨论要点，含参会人、决策、action items。

### 获取会议转录（如需更多细节）
```
mcp__sap-msteams__teams_web_meeting_recordings
  conversationId: {会议conversationId}
```
返回录音和转录URL。如需要可调用:
```
mcp__sap-msteams__teams_web_transcript
  url: {transcriptUrl from above}
```

## Stage 2: Teams频道消息

### AI Incubation Team频道
```
mcp__sap-msteams__teams_web_messages
  conversationId: "19:5B02S0vyFyChjz3PZr0_P6LiKHG761ppAWB9rmCJjzg1@thread.tacv2"
  since: {本周一 ISO datetime}
  limit: 30
```

注意:
- from="Workflows"的消息是系统发送的adaptive card，内容显示为"Card - access it on..."，无法直接读取文本内容
- 人类发送的消息（from="Zhang, Steve"等）包含正常文本
- 重点关注人类消息中的讨论和分享

## Stage 3: TeamMind项目数据

### 获取所有项目
```
mcp__TeamMind__query_projects
```
返回所有项目的完整信息，包括:
- name, description, status, priority, owner
- actionItems (含completed状态)
- comments (含日期和commenter)

### 获取本周变更历史
```
mcp__TeamMind__query_project_history
  start_datetime: {本周一 ISO datetime, e.g. "2026-04-14T00:00:00.000Z"}
```
返回本周所有项目的field-level变更记录。

### 项目分类映射

**客户侧项目:**
| TeamMind项目名 | 周报客户名 |
|---------------|----------|
| Lenovo Case1 TRD to Rule Table Conversion | 联想 |
| Hisense Finance AI Agents | 海信 |
| XCMG AI Solutions | 徐工 |
| Alibaba Wukong Platform Cooperation | 阿里/曼森 |
| FOTILE CAD-BOM Matching | 方太 |

**能力建设项目:**
| TeamMind项目名 | 周报工具名 |
|---------------|----------|
| AI Use Case Evaluation Tool | 高价值场景评估工具 |
| TeamMind Hub | AI Team项目管理工具 |
| AI Gateway | AI Gateway |
| Magic HTML Tool | Magic HTML Tool |
| Digital Assistant Program | 数字分身/Digital Assistant |
| Harness engineering sharing | Harness Engineering分享 |
| Research Tool (Skill) | Research Tool |
| Styling For AI Generated Materials | AI生成材料风格 |

## Stage 4: Outlook邮件

### 搜索Han Yu的邮件
```
mcp__sap-outlook__outlook_list_messages
  search: "yu.han03 update"
  limit: 10
```

### 搜索本周相关邮件
```
mcp__sap-outlook__outlook_list_messages
  search: "AI Incubation"
  limit: 10
```

### 获取邮件详情
```
mcp__sap-outlook__outlook_get_message
  messageId: {from list results}
```

### 本周日历事件（补充上下文）
```
mcp__sap-outlook__outlook_list_events
  startDateTime: {本周一 ISO datetime}
  endDateTime: {本周日 ISO datetime}
```
日历事件可以帮助确认本周有哪些客户会议、内部会议发生。

## 日期计算

周报使用`YYMMwN`格式:
- 计算当前日期所在月份的第几周
- 周一为一周的开始
- 示例: 2026-04-14 (周一) → 2604w3 (4月第3周)

ISO datetime格式: `YYYY-MM-DDTHH:mm:ss.000Z` (UTC)
本地时间为 CST (UTC+8)
