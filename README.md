# dingtalk-notice-skill

**钉钉双通道发消息 Agent 技能**：把「机器人工作通知」和「本人身份私聊」两条通道合在一个技能里，让 AI 助手按你的意图自动选路。

## 为什么有两条通道

| | 通道 A：工作通知（机器人身份） | 通道 B：本人身份（dws CLI） |
|---|---|---|
| 谁发的 | 企业内部应用（机器人） | 你本人的钉钉 |
| 对方能回复吗 | 不能（回复进不了你的单聊） | 能，回复直接进你的钉钉单聊 |
| 适合 | 官方通知、大规模群发、要已读/未读统计 | 「以我的名义」通知、要对方回话/交反馈截图 |
| 媒体支持 | 文字 / 图片 / 文件（分多条发） | 图文混排、文件、视频、音频（一条发） |

一句话选型：**要统计已读 → 通道 A；要收到回复 → 通道 B。**

## 技能覆盖的能力

- **通道 A（钉钉工作通知 API）**
  - 按 人名 / 手机号 / 部门 / 职位 四种方式解析收件人 userId（含企业通讯录全量拉取脚本思路）
  - 群发文字（Markdown）、图片、文件
  - 查询已读 / 未读 / 发送失败名单，生成 Excel/CSV 汇总表
- **通道 B（[dingtalk-workspace-cli](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli)）**
  - 以本人身份 OAuth 登录，逐人私发图文混排、文件、视频、音频
  - 回读核验是否送达，读取对方回复，下载对方的反馈截图归档
  - 批量发送脚本模板（幂等 key 防重发、断点续发）

## 安装

本技能使用标准 Agent Skills 格式（`SKILL.md`），适用于任何支持该格式的智能体（Hermes Agent、Claude Code 等）：

```bash
# 方式一：直接放进技能目录
git clone https://github.com/yaoyz16/dingtalk-notice-skill.git
cp -r dingtalk-notice-skill <你的技能目录>/dingtalk-notice

# 方式二：只用文件
# 把 SKILL.md 放到 <你的技能目录>/dingtalk-notice/SKILL.md
```

### 依赖

- **通道 A**：企业内一个可发工作通知的钉钉应用（拿到 `agent_id` + `appkey/appsecret`），或使用 [dingtalk-mcp](https://www.npmjs.com/package/dingtalk-mcp) 连接器
- **通道 B**：[dingtalk-workspace-cli](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli)（`dws`），首次执行 `dws auth login` 完成个人授权

> 使用前把 SKILL.md 里的 `<AGENT_ID>`、`<USER_ID>` 等占位符换成自己企业的值。

## 使用示例（对 AI 助手说的话）

- 「用钉钉工作通知给各部门综合营销经理发这段话，晚上统计已读未读给我」→ 通道 A
- 「**用我本人的钉钉**给这 38 个营业员发学习通知和操作长图，让他们完成后回学习截图」→ 通道 B
- 「看看今天谁还没交反馈截图，给我一张已反馈/未反馈汇总表」→ 通道 B 回读

## 已在生产中验证

- 工作通知单批 100+ 人：文字 + 图片送达，invalid=0 / failed=0，已读回执逐日复核
- 本人身份单聊数十人 / 1 分钟送达并逐人回读核验，后续按名单归集学习截图反馈
- 同类场景（学习通知、晨读训战、需求收集）持续复用

## License

[MIT](./LICENSE)
