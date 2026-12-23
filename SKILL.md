---
description: 钉钉发消息双通道：A工作通知(机器人,可查已读回执) / B本人身份dws CLI(可收回复截图)。触发词：钉钉通知、钉钉群发、工作通知、已读未读、按职位发送、按部门发送、以我本人钉钉发、个人单聊、收反馈截图、dws
---

# 钉钉发消息（通道A 机器人工作通知 / 通道B 本人身份 dws CLI）

钉钉发消息有两条通道，**先判断用哪条再动手**：

| | 通道 A：工作通知（应用/机器人身份） | 通道 B：本人身份（dws CLI） |
|---|---|---|
| 谁发的 | 企业内部应用（机器人） | 你本人的钉钉 |
| 对方能回复吗 | 不能（回复进不了用户单聊） | 能，回复直接进用户钉钉单聊，可收反馈截图 |
| 适合 | 官方通知、大规模群发、要已读/未读统计 | 「以我的名义」、要对方回话/交截图 |
| 图片文件 | 图片✓ 文件✓（分成两条） | 图文混排✓ 文件/视频/音频✓（一条） |

> 选型口诀：**用户说"以我本人名义 / 我要看到他们的回复"→ 通道 B（dws）**；用户只说"群发通知、统计已读"→ 通道 A（工作通知）。

---

## 通道 A：工作通知（应用/机器人身份）

通过钉钉工作通知（asyncsend_v2）向个人/部门/职位群发消息（文字+图片+文件），并查询已读/未读回执生成汇总表。

## 前置条件（一次性 patch）

dingtalk-mcp 包的 `dingtalk_notice_mcp_server.yaml` 把 agent_id 声明为 system 参数（只读环境变量），导致 sendNotice 报错。需删除 system 标记，使 agent_id 变为普通可传参数。

```bash
# 先找到本机 dingtalk-mcp 包里的 yaml（npx 缓存目录下）
find "$(npm config get cache)/_npx" -name dingtalk_notice_mcp_server.yaml 2>/dev/null
YAML_PATH="<上面找到的路径>"
sed -i '/system: DINGTALK_AGENT_ID/d' "$YAML_PATH"
grep -c 'system: DINGTALK_AGENT_ID' "$YAML_PATH"  # 确认返回 0
```

> 若 npx 重新下载覆盖了缓存，重新执行上述 sed 即可。

## 关键常量（按自己企业填写）

| 常量 | 值 |
|---|---|
| agent_id | `<AGENT_ID>`（企业内部应用的工作通知 agent_id） |
| 操作者本人 userId | `<USER_ID>`（发给自己测试用；**前导 0 必须保留**） |
| 根部门ID | 1（一般根部门就是 1，可用 listsub 验证） |
| token缓存文件 | dingtalk-mcp 包目录下 `.dingtalk_token_cache.json` |

### 部门ID表（自己企业生成一次，留表里复用）

用通道 A 的「找人方式 D」递归 `POST /topapi/v2/department/listsub` 遍历部门树，把各分公司/中心的 dept_id 存成表，后续按部门发直接查表。

## 操作流程

### 第一步：读取 access_token

优先用 agent home 目录 `.env` 里的 `DINGTALK_CLIENT_ID` / `DINGTALK_CLIENT_SECRET` 现换 token（缓存常过期，此法实测稳定）：

```python
import json, urllib.request, ssl
# .env 路径：<AGENT_HOME>/.env（含 DINGTALK_CLIENT_ID / DINGTALK_CLIENT_SECRET）
env = {}
for line in open(ENV_PATH, encoding="utf-8"):
    line = line.strip()
    if line and not line.startswith("#") and "=" in line:
        k, v = line.split("=", 1); env[k.strip()] = v.strip().strip('"')
ctx = ssl.create_default_context(); ctx.check_hostname=False; ctx.verify_mode=ssl.CERT_NONE
TOKEN = json.loads(urllib.request.urlopen(
    f"https://oapi.dingtalk.com/gettoken?appkey={env['DINGTALK_CLIENT_ID']}&appsecret={env['DINGTALK_CLIENT_SECRET']}",
    context=ctx, timeout=20).read())["access_token"]
```

旧读法（token 缓存文件，报 errcode 88 说明已失效）：
```python
import json
token_data = json.load(open(TOKEN_CACHE_PATH))
TOKEN = token_data["access_token"]
```

### 第二步：解析收件人 userId

四种方式，按用户描述选择：

#### A. 按人名搜索（最快，推荐）
用 connector 工具 `searchUser`：
```
actionId: dingtalk_server_api_mcp.call_tool
input: {toolName: "searchUser", arguments: {queryWord: "姓名", maxResults: 10}}
```
返回 userId 列表（totalCount + list）。connector 连续调用可能被 pause，等1分钟后重试。
> 也可用新版 API: GET https://api.dingtalk.com/v1.0/contact/users/search?queryWord={URL编码姓名}&maxResults=10，header 加 x-acs-dingtalk-access-token
> 更快路径：若曾生成过全量通讯录缓存（如 `.tmp/staff.json`，含 name/userid/mobile/title/depts），先用它做「姓名+手机尾号」本地匹配，连 connector 都不用调。

#### B. 个人（手机号）
用 connector 工具 `getUserIdByMobile`：
```
actionId: dingtalk_server_api_mcp.call_tool
input: {toolName: "getUserIdByMobile", arguments: {mobile: "手机号"}}
```

#### C. 按部门
- `listSubDepartments`（connector）：递归取子部门
- `getDepartmentUsersByDepId`（connector）：取部门成员 userId
- 或直接用 sendNotice 的 `dept_id_list` 参数按部门发

#### D. 按职位（如各类运营/管理岗位）
用 v2 API（curl/Python urllib）递归遍历部门树筛选 title：

1. 递归 `POST /topapi/v2/department/listsub {dept_id}` 取子部门
2. 每个部门 `POST /topapi/v2/user/list {dept_id, cursor:0, size:100}` 取成员（含 title 字段）
3. 筛 title 含目标职位关键词的人员
4. 去重合并 userid_list

> v2 API 用 access_token 作 query param；URL 格式 `https://oapi.dingtalk.com/topapi/v2/{method}?access_token={TOKEN}`
> 旧版 /topapi/department/list、/topapi/user/getDeptMember 权限不通，必须用 v2 路径

### 第三步：发送消息

钉钉工作通知每条只能一种消息类型。文字+图片+文件需分多条发。

#### 文字（markdown，支持加粗）
```python
import json, urllib.request, ssl
ctx = ssl.create_default_context(); ctx.check_hostname=False; ctx.verify_mode=ssl.CERT_NONE

def send_notice(msg_body):
    url = f"https://oapi.dingtalk.com/topapi/message/corpconversation/asyncsend_v2?access_token={TOKEN}"
    data = json.dumps(msg_body, ensure_ascii=False).encode("utf-8")
    req = urllib.request.Request(url, data=data, headers={"Content-Type":"application/json"})
    with urllib.request.urlopen(req, context=ctx, timeout=30) as resp:
        return json.loads(resp.read().decode("utf-8"))

body = {
    "agent_id": AGENT_ID,
    "userid_list": "uid1,uid2,...",
    "msg": {
        "msgtype": "markdown",
        "markdown": {"title": "标题", "text": "正文，**加粗**用双星号"}
    }
}
r = send_notice(body)  # 返回 task_id
```

> markdown 支持加粗(**文字**)、标题(#/##/###)、列表(-)、引用(>)、链接；不支持自定义颜色

#### 图片
```bash
# 1. 上传图片拿 media_id
TOKEN=$(python -c "import json;print(json.load(open('token_cache_path'))['access_token'])")
MEDIA_RESP=$(curl -s -X POST "https://oapi.dingtalk.com/media/upload?access_token=${TOKEN}&type=image" -F "media=@图片绝对路径;filename=xxx.png;type=image/png")
MEDIA_ID=$(echo "$MEDIA_RESP" | python -c "import sys,json;print(json.load(sys.stdin)['media_id'])")

# 2. 发送图片通知
BODY='{"agent_id":<AGENT_ID>,"userid_list":"uid1,uid2","msg":{"msgtype":"image","image":{"media_id":"'$MEDIA_ID'"}}}'
curl -s -X POST "https://oapi.dingtalk.com/topapi/message/corpconversation/asyncsend_v2?access_token=${TOKEN}" -H "Content-Type: application/json" -d "$BODY"
```

#### 文件（Excel/Word/TXT/PDF等）
```python
# 1. 上传文件拿 media_id（type=file，非 image）
import uuid
boundary = uuid.uuid4().hex
with open(file_path, "rb") as f:
    file_data = f.read()
body = (
    f"--{boundary}\r\n"
    f'Content-Disposition: form-data; name="type"\r\n\r\nfile\r\n'
    f"--{boundary}\r\n"
    f'Content-Disposition: form-data; name="media"; filename="{file_name}"\r\n'
    f"Content-Type: application/octet-stream\r\n\r\n"
).encode("utf-8") + file_data + f"\r\n--{boundary}--\r\n".encode("utf-8")
url = f"https://oapi.dingtalk.com/media/upload?access_token={TOKEN}&type=file"
req = urllib.request.Request(url, data=body, method="POST")
req.add_header("Content-Type", f"multipart/form-data; boundary={boundary}")
# 返回 {media_id: "@lAj...", errcode: 0}

# 2. 发送文件通知
body = {
    "agent_id": AGENT_ID,
    "userid_list": "uid1,uid2",
    "msg": {"msgtype": "file", "file": {"media_id": MEDIA_ID}}
}
```
> 图片用 type=image→msgtype:image；文件用 type=file→msgtype:file，都是 multipart upload 到 /media/upload

### 第四步：查询已读/未读回执

```python
def get_result(task_id):
    url = f"https://oapi.dingtalk.com/topapi/message/corpconversation/getsendresult?access_token={TOKEN}"
    data = json.dumps({"agent_id":AGENT_ID,"task_id":task_id}).encode("utf-8")
    req = urllib.request.Request(url, data=data, headers={"Content-Type":"application/json"})
    with urllib.request.urlopen(req, context=ctx, timeout=15) as resp:
        return json.loads(resp.read().decode("utf-8")).get("send_result",{})

sr = get_result(task_id)
read_list = sr.get("read_user_id_list",[])
unread_list = sr.get("unread_user_id_list",[])
failed_list = sr.get("failed_user_id_list",[])
```

> 刚发完查可能全0（异步投递中），等15秒后数据才出。已读数随时间增长，可随时复查。

### 第五步：生成汇总表（Excel/CSV）

将收件人名单 + 已读/未读状态合并生成 CSV（utf-8-sig 编码，Excel 直接打开）：
- 部门统计（每部门已读/未读/小计）
- 明细（部门/姓名/职位/UserId/已读状态/标记）

## connector 工具调用方式

钉钉 connector 是「元工具」模式，只有2个 action：
- `list_tools`：列底层工具
- `call_tool`：按 toolName+arguments 调底层工具

调用结构：
```
actionId: dingtalk_server_api_mcp.call_tool
input: {toolName: "工具名", arguments: {参数对象}}
confirmed: true  # 发送等写操作需要
```

### 常用工具速查

| 场景 | toolName | 关键参数 |
|---|---|---|
| 搜人名→userId | searchUser | queryWord: "姓名", maxResults: 10 |
| 手机号→userId | getUserIdByMobile | mobile: "手机号" |
| 部门子项 | listSubDepartments | dept_id: ID |
| 部门成员 | getDepartmentUsersByDepId | dept_id: ID |
| 发工作通知 | sendNotice | agent_id, userid_list, msg |
| 查回执 | getSendResult | agent_id, task_id |
| 撤回通知 | recallNotice | agent_id, msg_task_id |

## 常见问题

- **connector 被 pause（连续调用失败）** → 等1分钟后重试，不要连续重试同一调用
- **searchUser 返回 notFound** → 确认人在企业通讯录；或用 getUserIdByMobile（需手机号）
- **sendNotice 报 DINGTALK_AGENT_ID required** → 前置 patch 未做，执行 sed 命令
- **department/list 报 errcode 22** → 旧版API权限不通，改用 v2/department/listsub
- **user/getDeptMember 返回空** → 权限不通，用 v2/user/list 替代
- **回执全0** → 异步投递中，等15秒后复查
- **sendNotice 通过 connector 调用时** → arguments 里直接传 agent_id（patch 后变为普通参数）

---

## 通道 B：本人身份发消息（dws CLI，可收对方回复）

钉钉官方开源 CLI `dingtalk-workspace-cli`（dws.exe）。**以用户本人身份 OAuth 登录**后发单聊，对方回复直接进用户钉钉单聊——适合「以我的名义发 + 收反馈截图」。

### 程序与登录

| 项 | 值 |
|---|---|
| dws.exe | 安装见下；建议放 agent 工作区 `dws/` 目录 |
| 凭证 | `~/.dws`（首次 `auth login` 后生成；refresh token 约 30 天，过期重新登录） |
| 状态检查 | `dws.exe auth status`（看 authenticated / token_valid） |
| 重新登录 | `dws.exe auth login --device` → 输出授权码 + 链接，让用户在浏览器/钉钉确认；授权码 900 秒过期。本机也可 `dws.exe auth login` 自动拉浏览器 |

> 安装：GitHub Releases 下载 `dws-windows-amd64.zip`（https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/releases）；或从 npm 包 `dingtalk-workspace-cli` 的 tgz 里取 `package/assets/dws-windows-amd64.zip` 解压（sha256 见同目录 checksums.txt）。办公网下不了 release 时，npmmirror 镜像的 tgz 是稳定替代。

### 发送（真实发送，非交互必须带 --yes）

```bash
cd 图片所在目录   # 内联图片只能用相对路径，cwd 要在图所在目录

# 1) 单聊 图文混排（文字+长图 一条搞定）★最常用
dws.exe chat message send --yes --ai-tag=false --user <USER_ID> --content "正文……

![图片说明](./图片文件名.png)"

# 2) 只发文字（按姓名，无需 userId；同名多人会列候选要求区分）
dws.exe chat +dm --yes --to 张三 --content "文字……"
# 3) 按姓名批量单聊（同一段文字逐个发；查不到/重名的跳过并汇报）
dws.exe chat +broadcast --yes --to "张三,李四,王五" --content "文字……"
# 4) 文件 / 视频 / 音频
dws.exe chat message send --yes --user <USER_ID> --msg-type file  --file ./报告.pdf
dws.exe chat message send --yes --user <USER_ID> --msg-type video --file ./演示.mp4
dws.exe chat message send --yes --user <USER_ID> --msg-type audio --file ./语音.mp3
# 5) 群消息
dws.exe chat message send --yes --conversation-id <群openConversationId> --content "群通知"
```

要点：
- `--yes` 必带（否则报 `confirmation_required`）；`--dry-run` 可预览（不读图、不上传、不发送）
- 内联图片 `![说明](./x.png)` 最多 3 张；`--msg-type file --file x.png` 发出的是文件附件而非内联图
- `--idempotency-key <key>`：24 小时内同 key 不重复发（批量时每人一个 key）
- `--ai-tag=false` 关闭 AI 发送角标；消息仍带 `messageAiSendFlag=DWS` 来源字段，正常
- userId 前导 0 必须保留（如 `08xxxxx` 这类 ID）
- 实测 1.5–2 秒/人（含图片上传），几十人约 1 分钟
- 批量脚本模板：读名单 JSON → `subprocess.run([dws,'chat','message','send','--yes','--ai-tag=false','--user',uid,'--content',CONTENT,'--idempotency-key',key], cwd=图目录)` → 结果逐行写 jsonl，断点可续发

### 回读核验 / 收反馈

```bash
# 某人单聊最近消息（验证送达、看对方是否回复）
dws.exe chat message list --user <USER_ID> --limit 5 --format json \
   --jq '.messages[] | {t:.createTime, s:.sender, ty:.messageType, text:(.text[:60])}'
# 发送状态 → 拿 conversationId + messageId（撤回/编辑需要它）
dws.exe chat message query-send-status --open-task-id <openTaskId>
# 撤回
dws.exe chat message recall --conversation-id <cid> --msg-id <mid>
# 姓名→userId
dws.exe contact user search --query "张三"
```

- 发送返回 `outcome: "pending"` 属正常（异步），用 query-send-status 取 messageRef
- 核验口径：`message list --user <uid>` 里出现「自己发的正文 + sender=操作者本人 + 当日 createTime」即已送达；正文里 `[图片消息](mediaId=...)` 表示图片在内
- 对方的反馈截图就回在这条单聊里：用 message list 逐人检查，用 `dws chat message download-media` / `+messages-resource-download` 把截图下到本地归档，再对比名单生成「已反馈/未反馈」汇总表

### 踩过的坑

- 先发给自己（`--user <本人userId>`）验证内容与格式，确认后再批量；`--content` 含换行/中文引号时用 subprocess 参数列表原样传，不要拼 shell 字符串
- dws 的"发送文件"和"内联图片"是两回事：想让对方直接看到图，用正文 `![..](./x.png)`
- **不要用 GUI 自动化代替**：钉钉 PC 客户端是 Qt 自绘，UIA 读不到会话列表、后台键盘被客户端拒绝，前台鼠标自动化容易误发到群（有实际教训）；能用 dws 就用 dws
- 钉钉网页版 im.dingtalk.com 已下线（打开只显示"系统维护中"），网页自动化路线不通
