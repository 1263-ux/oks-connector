# 第一阶段总结：飞书知识自进化主 Loop POC

> 日期：2026-07-23  
> 状态：单条真实测试样本端到端通过  
> 数据定位：当前提交与晋升内容均为测试集，不代表成熟知识；后续知识库进化方向由用户明确提出后再研究和调整。  
> 授权边界：本阶段没有 commit、push、PR、Merge 或 Pages 发布。

## 1. 阶段目标与结论

本阶段的目标不是证明“所有网站都能抓取”，而是用当前账号自有的飞书多维表格跑通一个可追溯、有人类审核门禁、能够进入个人知识库并被再次使用的最小主循环：

```text
飞书表单
  -> Base 记录
  -> Worker 领取与状态回写
  -> Capture Envelope
  -> 平台资源获取
  -> Raw Bundle v0.2
  -> Agent Teach-back Candidate
  -> 飞书个人消息审核
  -> Base 审核结果回写
  -> 个人 Wiki 晋升
  -> 新任务召回
  -> wiki use
```

结论：这条主 Loop 已使用真实 YouTube 输入完整跑通。Raw、Agent 解释、人工意见、Wiki 和实际使用信号保持分层；抽取不完整处以 `partial` 和 `skipped` 诚实保留。

## 2. 飞书入口与控制面

当前账号测试 Base：

- Base：`Open Knowledge Studio Raw Pipeline Test`
- Base token：`STeHbEo5lalFR9soQWIcuZAunxg`
- 采集表：`每日知识采集`
- table ID：`tblTndlsbl4wDXm3`
- 表单入口：<https://ncnopqg1t7jk.feishu.cn/share/base/form/shrcnmwbXO600E8WrpOl1BJIO4e>

表单参考学长的设计，用户可见字段保持低摩擦：

1. 内容；
2. 附件；
3. 思考；
4. 希望解决的问题；
5. 评级；
6. 知识域。

后台表保留 28 个完整控制字段，用于 Run、租约、Raw、质量、Candidate、审核和 Wiki 状态。用户表单字段与 Worker 字段共用同一条记录，不再建立中间转发表。

## 3. 真实样本与运行证据

### 3.1 输入

- Base record ID：`rec27QsVOlfloe`
- 来源：<https://www.youtube.com/watch?v=z4AbijUCoKU>
- 标题：`Give Me 15 Minutes. I'll Teach You 80% of Obsidian`
- 用户思考：这是一条 YouTube 上的 Obsidian 教程，接下来可能会安排时间学习。
- 用户问题：帮我剖析教程，看教程怎么样，我要学到什么程度。

### 3.2 Processing Run

- run ID：`run-20260723T221132-c20adc61`
- recipe：`feishu-platform-video-v0.1`
- capability：`video.watch`
- 全局状态：`partial`
- failure disposition：`none`
- Capture hash：`d10a7ec3c835c81c4b6ebd0e533b2ece672a55a90dd790b34a59135f2729b38b`

逐模态结果：

| 模态 | 状态 | 证据数 | 说明 |
|---|---:|---:|---|
| ASR/字幕 | succeeded | 371 | 采用平台字幕，未经人工逐句校对 |
| 视频帧 | succeeded | 11 | 证据帧已保留 |
| OCR | succeeded | 147 | RapidOCR 结果保留 bbox/证据关系 |
| 文本网页 | skipped | 0 | 平台视频不走普通网页正文 |
| AI 视觉理解 | skipped | 0 | 按当前优先级延期，没有伪装执行 |

总 evidence 数：529。

### 3.3 Raw Bundle

- 路径：`D:\knowledge\oks-personal-knowledge\raw\feishu-intake\feishu-rec27QsVOlfloe-d10a7ec3c8-platform-video`
- bundle ID：`bundle:feishu-rec27QsVOlfloe-d10a7ec3c835:run-20260723T221132-c20adc61`
- schema：`raw-multimodal/v0.2`
- validator：`valid=true`
- processing status：`partial`
- errors：0
- warning：平台字幕未经人工校对
- 原始整段平台媒体：未长期保存
- 来源快照：`reference + content_hash_status=unavailable`

这表示来源引用清单有稳定哈希，但不会把引用文件哈希冒充为整段 YouTube 媒体的内容哈希。

## 4. Candidate、人工审核与 Wiki

Agent 根据 Raw 证据生成候选：

- Candidate ID：`obsidian-80-percent-learning-loop`
- 主题：`Obsidian 入门的最小学习闭环`
- Candidate revision：1
- 审核动作：`accept`
- 审核时间：`2026-07-23 22:20:59`

用户审核意见：

> 需要知道的是目前给你上交的所有数据是测试集，以后的知识库进化，我有方向让你去研究。

Wiki：

- 路径：`D:\knowledge\oks-personal-knowledge\wiki\computing\strategies\20260723-obsidian-80-percent-learning-loop.md`
- Base Wiki 状态：`promoted`
- 知识状态：`provisional`

`provisional` 是正确状态：它只表示本次审核允许测试晋升，不表示已经经过多次真实任务验证。

## 5. 召回与实际使用验收

模拟新任务：

> 如何开始学习 Obsidian，避免插件和目录过度设计？

召回结果：

- Episodic path 能召回平台 Raw 字幕证据；
- Semantic path 第一名为 `Obsidian 入门的最小学习闭环`；
- Wiki relevance：2.51；
- 综合 score：0.70。

随后显式执行一次 `wiki use`：

- slug：`20260723-obsidian-80-percent-learning-loop`
- access count：1
- status：`provisional`

搜索或召回本身不计作使用；只有页面真正被注入或用于任务时才记录 `wiki use`。本次记录证明主 Loop 不止完成“写入”，还完成了“召回并实际使用”的最小验收。

## 6. 本阶段稳定下来的协议

| 协议 | 当前版本 | 状态 |
|---|---|---|
| Capture Envelope | `oks-capture-envelope/v0.2` | 已用于真实 Base 记录；正文、思考、问题和附件变化参与内容哈希 |
| Capability Manifest | `oks-capability-manifest/v0.1` | 解析能力继续自描述；Studio 负责编排 |
| Processing Run | `oks-processing-run/v0.2` | 已记录 Job、Run、Dataset、逐模态状态与错误 |
| Raw Bundle | `raw-multimodal/v0.2` | 已验证稳定清单、来源、证据、质量、Run journal 和简化 PROV |
| Fetch Receipt | `oks-fetch-receipt/v0.1` | 普通 HTTP 与平台委派均有明确获取模式 |

重要边界：

- `oks-connector` 继续是独立解析 CLI，只执行确定性采集和机械抽取；
- Studio 负责 Base 编排、Candidate、审核、晋升和召回；
- Raw 不总结、不纠错、不评分、不自动晋升；
- Agent 解释单独进入 Candidate；
- Wiki 必须经过用户审核；
- `partial`、`failed`、`skipped` 不隐藏。

## 7. 真实运行暴露的问题与修复

### 7.1 平台 URL 被通用 DNS 安全探测提前拦截

现象：本机将 YouTube 的 AAAA 记录解析为 `2001::1`，通用安全探测返回：

```text
INVALID_URL: target resolves to a non-public address: 2001::1
```

判断：平台路由在代码中已经存在，但执行顺序错误；已知平台链接不应先被普通网页 HTTP 探测决定命运。

修复：

- Bilibili、Douyin、YouTube 精确域名在 URL 规范化后直接委派给成熟平台提取器；
- 平台域名匹配改为严格域名边界；
- `evil-youtube.com` 等伪造域名不会误入平台路由；
- Watch/yt-dlp 随后真实获取成功。

### 7.2 v0.2 Bundle 被默认校验摘要显示为 v0.1

现象：`bundle.json` 已是 v0.2，但旧校验摘要只读取 extractor 的 `metadata.json`，显示 `raw-multimodal/v0.1`。

修复：

- 默认 validator 同时验证旧提取层和 v0.2 稳定清单；
- 对外摘要以 `bundle.json` 的 v0.2 合同为准；
- 真实 Bundle 复验为 `raw-multimodal/v0.2 / valid=true / evidence_count=529`。

### 7.3 Candidate 和 Wiki 原本写死到 Studio 源码仓库

风险：流程看似晋升成功，实际污染可复用 Studio 仓库，个人知识库没有得到结果。

修复：

- Worker 增加 `--knowledge-root`；
- Raw 默认进入 `<knowledge-root>/raw/feishu-intake`；
- Candidate 进入 `<knowledge-root>/drafts`；
- accept 后 Wiki 进入 `<knowledge-root>/wiki`；
- 本次实际目标为 `D:\knowledge\oks-personal-knowledge`。

### 7.4 “希望解决的问题”未进入 Capture 内容语义

修复：

- Worker 读取该字段；
- 将“思考”和“希望解决的问题”稳定组合为 Capture `user_note`；
- 问题变化会产生新的 Capture `content_hash`。

### 7.5 飞书独立消息未被识别为审核回复

现象：用户已经发送 `accept + 意见`，但没有使用飞书原生“回复”操作，严格关联器最初返回 `unknown_review_notification`。

本次补偿条件：

- 同一 P2P 私聊；
- 审核人 open ID 匹配；
- 私聊中恰好一个待审 Candidate；
- 用户消息紧接审核提示；
- prompt/reply message ID 均保存；
- 内容中只有一个明确动作 `accept`。

修复：

- 保留原生回复关联为第一优先级；
- 独立消息失败时自动尝试上述严格顺序补偿；
- 多候选、非紧邻、发送人不匹配或动作冲突时继续拒绝猜测。

### 7.6 表单产生两条相似记录

本轮实际看到两条相同链接：

- `rec27QsVOlfloe`：包含“希望解决的问题”，已完成闭环；
- `rec27Qto1r7Cai`：缺少问题，保持未处理。

本阶段没有删除或合并第二条，避免在未确认来源前破坏测试数据。它应在清理阶段作为重复样本单独处理。

## 8. 当前能力边界

已经有真实证据支持：

- 飞书表单与 Base Worker；
- 公开静态网页；
- JavaScript 公开浏览器快照；
- PDF/MinerU；
- Office/MarkItDown；
- 图片/RapidOCR；
- 音视频/Watch、yt-dlp、字幕或 faster-whisper、证据帧和 OCR；
- YouTube 平台成功样本；
- Challenge/平台失败的诚实状态；
- Raw v0.2；
- Candidate、个人消息审核、Base 回写、Wiki 晋升、召回和 `wiki use`。

尚不能宣称：

- 所有 Bilibili、Douyin、YouTube 链接均可获取；
- 已覆盖付费墙、地域限制、复杂登录态或高强度反爬；
- 多主机 Worker 具备分布式原子领取；
- AI 视觉理解或 ColPali 已验收；
- 当前 Wiki 结构已经稳定；
- 一条测试 Wiki 已经成为成熟知识；
- Base 表单重复提交问题已经解决。

## 9. 验收结果

| 验收项 | 结果 |
|---|---|
| 用户从当前账号表单提交真实记录 | 通过 |
| Worker 只处理明确选定记录 | 通过 |
| Capture 包含用户思考和问题 | 通过 |
| 平台视频使用既有能力而非重写解析器 | 通过 |
| Raw Bundle v0.2 校验 | 通过 |
| 逐模态状态诚实 | 通过 |
| Agent Candidate 与 Raw 分层 | 通过 |
| 个人飞书消息审核 | 通过 |
| 用户意见回写 Base | 通过 |
| accept 后进入个人 Wiki | 通过 |
| 新任务自动召回 | 通过 |
| `wiki use` 记录实际使用 | 通过 |
| 当前测试知识保持 provisional | 通过 |
| 无未授权 GitHub/Pages 外部动作 | 通过 |

自动化验证：

- `oks-connector`：33 项相关测试通过；
- Studio Worker、Store、Recall：49 项相关测试通过。

## 10. 当前工作区状态

本地尚未提交的实现：

- `oks-connector/scripts/raw_bundle_adapter.py`
- `oks-connector/scripts/tests/test_raw_bundle_adapter.py`
- `claude-code-knowledge-studios/scripts/feishu_base_worker.py`
- `claude-code-knowledge-studios/scripts/tests/test_feishu_base_worker.py`

个人知识库新增：

- `.oks/` 必要状态与使用信号；
- `raw/feishu-intake/` 本轮 Raw Bundle；
- `wiki/computing/strategies/20260723-obsidian-80-percent-learning-loop.md`。

`oks-connector/README.md` 中已有未归属本轮的修改，本阶段没有覆盖或重写。旧 `.venv-document`、`.venv-pdf`、`.venv-watch` 和模型缓存均未处理。

## 11. 下一阶段建议

### P0：阶段清理与状态固化

1. 用户确认后处理缺少问题的重复 Base 记录；
2. 盘点旧 `review_pending` 与旧 Raw 路径，逐项决定修复、归档或保留；
3. 清理只用于本轮的临时监听日志和 Candidate 中间文件；
4. 保留 Raw、Wiki、审核回执、Processing Run 和 `wiki use` 状态；
5. 本地 diff 审核通过后，再由用户单独决定 commit、远程备份或 PR。

### P1：继续用测试集验证 Loop

1. 分别跑一次 `edit`、`reject` 和 `defer`；
2. 验证附件更新导致新 `content_hash`；
3. 验证相同 URL、内容变化时生成新 Capture；
4. 验证用户从 Obsidian 实际编辑、链接和再次使用 Wiki；
5. 每 5–10 条测试样本复盘一次 Wiki 结构。

### P2：资源获取层

1. 用真实样本建立站点经验表；
2. 公共 HTTP、平台 extractor、公开浏览器、登录态浏览器和人工快照按成本升级；
3. 对登录态、Challenge、频控和地域限制保持显式停止条件；
4. AgentKey 只作为明确付费兜底方案评估，不进入默认路径。

### P3：视觉能力

保持延期。只有主 Loop 连续运行、OCR/文本召回出现高价值缺口、并准备好合适算力或服务预算后，再做 OCR + AI 视觉理解 + ColPali 对照实验。
