# 第一阶段：协议、链接采集、飞书闭环与 Wiki 实践计划

> 状态：阶段目标已完成。本文件保留为历史执行计划；当前事实、真实验收证据和遗留事项以 [阶段总结（2026-07-23）](phase-1-feishu-loop-poc-summary-20260723.md) 为准。
> 创建日期：2026-07-19  
> 优先级：当前最高  
> 范围：先跑通真实信息入口到可追溯 Raw、召回和实验性 Wiki 的完整闭环；视觉大模型与 ColPali 延后。

### 2026-07-19 检查点

- 当前账号自有 Base `Open Knowledge Studio Raw Pipeline Test` 已创建，20 个字段回读通过；旧共享 Base 不再作为测试写入目标。
- 公开 Anthropic 文章完成 `Base -> Capture Envelope -> Fetch Receipt -> Processing Run -> Raw Bundle v0.2 -> Base 回写`，文本 68 条 evidence，质量为 `partial`。
- 微信 Challenge 样本回写 `需授权 / CHALLENGE_REQUIRED`，没有 Raw 路径和输出 Dataset，验证了诚实失败。
- 单 TXT 附件已完成下载、真实 SHA-256、MarkItDown、Raw v0.2 与 Base 回写；单 PDF 附件已完成 MinerU 路由，固定标记和表格值保留，产生 5 条 evidence。
- W3C 官方 33 页 PDF 直链完成受限下载、内容 SHA-256、MinerU、942 条 evidence、Raw v0.2 与 Base 回写；首次 TLS 瞬时失败诚实记录，显式重试后成功。
- 公开 JavaScript 页面先回写 `JS_RENDER_REQUIRED` 且不生成 Raw，再由受控浏览器保存渲染 HTML、整页截图和 10 项资源清单，最终生成 2 条 evidence 的 Raw v0.2。
- Bilibili 平台视频已走真实 Watch/yt-dlp 路由；服务端返回 HTTP 412，回写 `PLATFORM_EXTRACTOR_FAILED / 可重试失败`，没有生成空 Raw，也没有使用 Cookie 绕过。失败 Run `run-20260719T190439-259bbcc6` 将错误正确归因到 `video` 模态。
- Worker 已加入本机跨进程文件锁、可见 lease owner/expiry、过期回收和 finally 释放；飞书记录确认租约字段已清空。飞书更新接口没有 CAS，因此这不是多主机分布式锁。
- 平台媒体未长期保存时，Capture/Raw 明确采用 `reference + content_hash_status=unavailable`，引用清单哈希不得冒充媒体内容哈希。
- connector 33 项测试、Studio 69 项测试通过；协议与实现保持同一检查点。
- 尚未完成：平台成功样本、404/失效链接、重复/更新真实样本、多主机原子 claim、召回与 Wiki 沙盒。

## 1. 当前判断

### 1.1 本机资源

根据 Windows 系统信息截图：

- CPU：Intel Core Ultra 9 285H；
- 内存：32 GB；
- GPU：Intel Arc Pro 140T 集成显卡，无独立显存；系统显示的共享显存不能等同于独立 GPU VRAM；
- 存储：约 954 GB，当前约使用 438 GB；
- 系统：Windows 11 25H2。

结论：本机适合协议开发、Base Worker、网页采集、RapidOCR、轻量 Office 解析和现有回归；不把 ColPali、重型本地 VLM 或大规模视觉 embedding 作为近期关键路径。视觉能力保留接口，等主流程稳定后再用远程 GPU 或独立硬件验证。

### 1.2 当前优先级

1. 固定四份协议和状态机；
2. 建立链接分类、访问阶梯和诚实失败契约；
3. 用当前账号的本地飞书多维表格跑通完整流程；
4. 接入已经迁移的 raw 解析能力；
5. 让真实 Raw 进入召回和 Wiki 沙盒，在使用中迭代 Wiki；
6. 流程稳定后再做图片 AI 理解和 ColPali 对照实验。

## 2. 最小完整闭环

```text
飞书表单/记录
  -> Base Worker 领取任务
  -> Capture Envelope
  -> URL/附件分类与访问探测
  -> Source Snapshot
  -> oks-connector 已有解析器
  -> Raw Bundle validate
  -> Studio 索引与召回
  -> Knowledge Candidate
  -> Wiki 沙盒人工审核
  -> 使用反馈与问题记录
  -> 回写飞书状态
```

完成标准不是“所有网站都能抓”，而是每种输入都能得到下列三类结果之一：

- `raw_ready`：成功产生可验证、可召回的 Raw；
- `needs_user_action`：需要登录、扫码、验证码、授权或用户手动保存；
- `failed_visible`：失败原因、阶段和重试建议明确，不生成猜测内容。

## 3. 先固定的四份协议

### 3.1 Capture Envelope

- [x] 固定 `capture_id`、来源类型、原始 URL、提交人、提交时间、用户备注和附件。
- [x] 保存来源 URI 与原始用户内容，不能用规范化 URL 覆盖入口事实。
- [x] 附件描述使用稳定 token/ID、文件名、MIME、大小和可选 SHA-256，并参与 Capture 内容哈希。
- [x] 登录 Cookie、飞书 token、浏览器 storage state 不得进入 Envelope 或 Raw Bundle。
- [x] 同一 Base 记录更新附件、正文或 URL 后产生新 `content_hash`；真实附件更新 E2E 仍待执行。

### 3.2 Fetch Receipt

- [x] 固定请求方式、开始/结束时间、最终 URL、重定向链、HTTP 状态和 Content-Type。
- [x] 固定采集模式枚举：`http`、`platform_extractor`、`browser_public`、`browser_authenticated`、`manual_snapshot`。
- [x] 保存 robots 检查状态、认证/挑战页检测和响应样本大小；单链接 probe v0.1 明确记录 robots 未检查，不冒充 crawl 授权。
- [x] 成功时保存 Source Snapshot；失败时保存标准错误码。

### 3.3 Processing Run

- [x] 固定 `run_id`、父 Run、recipe、Job/解析器版本、输入输出 Dataset、逐模态状态和错误。
- [x] Studio 决定重试；采集器和解析器只返回明确结果。
- [x] Base 轮询使用 record ID 与 Capture 内容 hash 形成稳定版本；事件 ID 去重待事件接入时补充。
- [x] Worker 增加带过期时间的本机原子 lease/claim，避免同一机器上的两个进程同时处理同一记录。
- [ ] 多主机部署前引入服务端 CAS、事务队列或单一调度者；当前 Base 更新不能证明分布式原子领取。

### 3.4 Raw Bundle v0.2

- [x] 原件/快照、内容、证据、资产、质量报告和 processing run 全部进入稳定清单与简化 PROV。
- [x] Bundle v0.2 validator 在回写 `Raw就绪` 前必须通过。
- [x] `partial` 与 `failed` 保留为正式状态，不能被 UI 隐藏成成功。

## 4. 链接分类与访问阶梯

### 4.1 输入分类

- [x] 普通公开静态网页；
- [x] JavaScript 渲染网页；
- [x] 直接文件链接：PDF；图片、Office、音视频直链仍待真实样本；
- [x] 平台链接：Bilibili、抖音、YouTube 等已完成识别与提取器路由；Bilibili 412 失败边界已真实验收，成功样本待补。
- [ ] 登录后可见网页；
- [ ] 分享 token 链接；
- [ ] 验证码、Cloudflare Challenge、频控或风控页面；
- [ ] 失效、跳转循环、地域限制、付费墙或无权限链接；
- [ ] 不支持或危险 scheme。

### 4.2 访问阶梯

严格按成本和权限逐级升级，不使用一个“万能爬虫”处理所有链接：

1. **URL 规范化和安全检查**  
   仅允许显式支持的 `http/https`；限制重定向次数、下载大小、超时和目标地址；防止把本机、内网或云元数据地址当作外部采集目标。

2. **直接 HTTP 获取**  
   适合公开 HTML 和直接文件；保存最终 URL、响应头、内容 hash 和快照。

3. **成熟平台提取器**  
   视频/音频平台优先使用现有 Watch Skill/yt-dlp，不重新解析平台协议。

4. **公开浏览器渲染**  
   对必须执行 JavaScript 的公开页面使用 Playwright，等待稳定 DOM 后保存 HTML、Markdown、截图和资源清单。

5. **用户授权的登录态浏览器采集**  
   用户在可见浏览器中完成登录/扫码；按站点使用隔离 profile 或短期 storage state。认证状态放在仓库外、加入忽略规则并限制访问，绝不写入 Raw。

6. **人工动作/手动快照**  
   CAPTCHA、挑战页、付费墙或平台明确禁止自动访问时，停止自动升级，返回 `needs_user_action`。用户可在有权访问的浏览器中手动保存页面、打印 PDF 或上传附件，再进入 Raw 流程。

### 4.3 robots 与反爬原则

- [ ] 批量 crawl、递归发现和站点级抓取必须检查并遵守 `robots.txt`。
- [ ] 单个用户提交链接也记录 robots 结果和站点条款风险，不把 robots 当成授权。
- [ ] 不自动破解 CAPTCHA、Turnstile、登录风控、付费墙或访问控制。
- [ ] 遇到 401/403 不循环伪装重试；先分类为认证缺失、权限禁止或挑战页。
- [ ] 遇到 429 读取 `Retry-After`，进入有上限的退避队列；超过预算后等待人工处理。
- [ ] 浏览器登录状态属于高敏感凭证；不得导出整个浏览器的全站 Cookie 到项目目录。
- [ ] 使用用户账号下载平台内容前提示账号风控风险，并限制速率、并发和批量规模。

### 4.4 标准错误码

第一版至少固定：

| 错误码 | 含义 | 默认处理 |
|---|---|---|
| `INVALID_URL` | URL/scheme 不合法 | 最终失败，用户修正 |
| `DNS_FAILED` | 域名解析失败 | 有限重试 |
| `TLS_FAILED` | TLS/证书失败 | 停止并报告 |
| `ROBOTS_DENIED` | 自动 crawl 被禁止 | 停止自动访问 |
| `AUTH_REQUIRED` | 需要登录 | 用户可见浏览器授权 |
| `FORBIDDEN` | 服务端拒绝访问 | 停止，判断权限/条款 |
| `RATE_LIMITED` | 429 或平台频控 | 按 Retry-After 退避 |
| `CHALLENGE_REQUIRED` | CAPTCHA/Challenge | 人工完成或手动快照 |
| `JS_RENDER_REQUIRED` | 直接 HTTP 无有效正文 | 升级公开浏览器 |
| `PAYWALL_OR_ENTITLEMENT` | 需要订阅/成员权限 | 用户确认合法访问方式 |
| `UNSUPPORTED_MIME` | 当前不支持的格式 | 保留原件，等待能力 |
| `CONTENT_TOO_LARGE` | 超过大小预算 | 用户确认或分段处理 |
| `FETCH_TIMEOUT` | 获取超时 | 有限重试/浏览器升级 |
| `REDIRECT_LOOP` | 跳转循环或超预算 | 停止并报告链路 |
| `EMPTY_CONTENT` | 成功响应但无有效内容 | 浏览器升级或人工快照 |
| `PLATFORM_EXTRACTOR_FAILED` | yt-dlp/平台能力失败 | 保留日志，人工判断 |
| `USER_ACTION_REQUIRED` | 必须扫码/确认/上传 | 暂停任务，不记为失败 |

## 5. 飞书 Base 作为真实控制台

### 5.1 第一版字段

| 字段 | 用途 |
|---|---|
| 标题 | 用户可读名称 |
| 来源链接 | 原始 URL |
| 附件 | 本地文件/页面快照入口 |
| 用户备注 | 为什么保存、想解决什么问题 |
| 请求动作 | 自动/仅采集/仅解析/重新处理 |
| 状态 | 当前主状态 |
| 当前阶段 | fetch/parse/validate/index/wiki |
| run_id | 对应 Processing Run |
| source_hash | 幂等和变更识别 |
| 采集模式 | HTTP/平台/浏览器/手动 |
| 错误码 | 标准错误分类 |
| 错误说明 | 用户可读说明 |
| Raw Bundle | 结果位置或可访问链接 |
| 质量状态 | complete/partial/failed |
| Wiki 状态 | none/candidate/reviewed/promoted/rejected |
| 重试 | 用户显式触发 |
| 更新时间 | 可观察性 |

### 5.2 状态机

```text
submitted
  -> claimed
  -> fetching
  -> fetched
  -> parsing
  -> validating
  -> raw_ready
  -> indexed
  -> candidate_ready
  -> review_pending
  -> promoted | rejected

任意阶段可进入：
needs_user_auth | needs_user_action | partial | failed_retryable | failed_final
```

### 5.3 Worker 实现顺序

- [x] 恢复并固定 `lark-cli` 原生可执行文件路径、版本、登录身份和最小 scopes。
- [x] 使用用户身份创建并回读当前账号自有 Base、数据表和字段；所有 ID 以返回结果为准。
- [x] 完成单次轮询 Worker，验证公开成功与 Challenge 诚实失败；尚未启动常驻服务。
- [ ] 轮询稳定后，再选择飞书长连接或 `drive.file.bitable_record_changed_v1` 记录变更事件。
- [ ] 事件只触发“重新读取记录”，不能把事件 payload 当完整事实来源。
- [x] 附件必须走专用下载能力，下载后计算 hash。
- [x] 回写时只更新 Worker 管理字段，不覆盖用户输入。
- [x] 同机写入以文件锁串行领取同一记录，并保存失败/重试原因。
- [ ] 多机写入冲突需由服务端 CAS、事务队列或单一调度者解决。

### 5.4 第一组端到端样本

至少逐条跑通：

1. [x] 公开静态文章链接；
2. [x] JavaScript 渲染页面；完成 HTTP 停止、受控浏览器快照、截图证据、Raw v0.2 与 Base 回写。
3. [x] 直接 PDF 链接；完成受限 HTTP 下载、原件 hash、MinerU、Raw v0.2 与 Base 回写。
4. [ ] Bilibili/YouTube 等平台链接；已完成 Bilibili 412 诚实失败，仍需一个无需登录且网络可达的成功样本。
5. [ ] 需要当前用户登录的页面；
6. [x] 明确出现挑战页或频控的链接；
7. [ ] 404/过期/错误链接；
8. [x] 只有附件、没有链接；已完成 TXT/MarkItDown 与 PDF/MinerU 两条路径。
9. [ ] 重复提交相同链接；
10. [ ] 同一 URL 内容更新后重新提交。

每跑一条，都必须在 Base 中看到开始、阶段、结果、错误、Raw 和重试入口。

## 6. Wiki 采用“真实使用驱动”

### 6.1 不预设最终 Wiki

- [x] Wiki 结构不一次定稿。
- [ ] 先建立隔离的 Wiki 沙盒或候选目录，不直接写生产 Wiki。
- [ ] Raw 只生成 Knowledge Candidate，不直接晋升。
- [ ] 每处理 5-10 条真实内容，进行一次 Wiki 复盘。
- [ ] 每次复盘只解决已经观察到的问题，不提前增加复杂本体和关系。

### 6.2 Candidate 最小结构

- [ ] 候选标题和类型；
- [ ] 用户保存意图；
- [ ] 来源和 Raw evidence 链接；
- [ ] 候选知识点/主张；
- [ ] 未确认项和抽取局限；
- [ ] 与已有 Wiki 的重复或冲突；
- [ ] 建议链接和放置位置；
- [ ] `approve/edit/reject/defer` 审核记录。

### 6.3 每轮必须记录的问题

- [ ] 内容被提炼过度，原意丢失；
- [ ] 证据不足或定位不到；
- [ ] 同一知识重复出现；
- [ ] 新内容与旧 Wiki 冲突；
- [ ] 层级太深或不知道放哪里；
- [ ] 标签/属性不稳定；
- [ ] Wiki 写入后仍召回不到；
- [ ] 图片、表格或公式信息在晋升时丢失；
- [ ] 用户真正想学的内容没有体现；
- [ ] Wiki 有内容，但没有形成实践或能力。

复盘产物是下一版 Candidate/Wiki 规则，而不是回头修改 Raw 证据。

## 7. 一步步解决的实际执行清单

### Step 0：恢复飞书工具链

- [x] 定位或安装受控版本的 `lark-cli`；
- [x] 固定绝对路径、版本和配置位置；
- [x] 验证当前用户身份能读取测试 Base；
- [x] 输出权限/scope 清单，缺什么再请用户扫码授权。

验收：新终端中不依赖临时 PATH 也能读取 Base 元数据。

### Step 1：冻结协议草案

- [x] 为 Capture Envelope、Fetch Receipt、Processing Run、Raw Bundle v0.2 写 schema 和示例；
- [x] 用静态网页、PDF、登录/挑战页失败三个样例验证协议是否够用；
- [x] 只改协议和 validator，不先改全部解析器。

验收：成功、需人工、明确失败三条路径都能表达。

### Step 2：读取并最小化调整测试 Base

- [x] 读取真实 Base/table/field ID；
- [x] 与本文件字段表做差异；
- [x] 只新增闭环必需字段；
- [ ] 建立“待处理、处理中、需人工、已完成、失败”视图。

验收：用户能在一个 Base 中看到全过程，不依赖终端日志。

### Step 3：只做链接探测器

- [x] 输入 URL，输出分类、重定向、状态、MIME、大小预算和下一步建议；
- [x] 探测器本身不解析正文；
- [ ] 覆盖 15-20 个真实链接和全部标准错误码。

验收：面对链接时先知道“怎么访问/为何不能访问”，而不是盲目换工具重试。

### Step 4：轮询 Worker 与幂等

- [x] 领取一条 Base 记录；
- [x] 写入 run_id、lease owner 和过期时间；同机原子领取、异常后的过期回收及正常释放均已实现。
- [ ] 多主机原子领取需另行引入服务端一致性机制。
- [x] 生成 Capture Envelope；
- [x] 调用链接探测器；
- [x] 回写状态；
- [x] 正常状态下重复轮询不重复处理；用户显式勾选重试或 lease 过期时才会重新运行。

验收：相同记录重复扫描不会产生多个无关 Run。

### Step 5：接入公开 HTTP、文件和平台链接

- [x] 公开 HTML 快照；
- [x] 直接文件下载；已验收 PDF，其他 MIME 仍待样本。
- [x] yt-dlp/Watch Skill 平台路线已复用，未重新开发提取器。
- [x] Bilibili HTTP 412 已按 `PLATFORM_EXTRACTOR_FAILED` 回写并保存失败 Run。
- [ ] 补充一个平台成功样本，验收字幕/ASR、帧、OCR 与引用来源 Raw v0.2。

验收：至少静态文章、PDF、平台视频各成功一条。

### Step 6：浏览器与人工动作路线

- [x] 受控浏览器公开 JS 页面；
- [ ] 可见浏览器登录/扫码；
- [ ] 每站点隔离认证状态；
- [x] CAPTCHA/Challenge 转人工，不自动绕过；
- [x] 支持受控浏览器快照继续处理；用户上传的通用手动快照入口仍待验收。

验收：登录页和挑战页不会被误报为“正文为空”。

### Step 7：接入现有 oks-connector

- [x] Source Snapshot 路由到现有 markitdown/mineru；image/watch 真实样本仍待验收。
- [x] 产生并验证 Raw Bundle；
- [x] 回写 quality 状态和 Bundle 位置；evidence 数量暂在 Run/Bundle 中，Base 独立字段待决定。
- [ ] 跑现有真实样本回归，确保不重新开发解析器。

验收：飞书提交能真实得到可验证 Raw。

### Step 8：召回和 Wiki 沙盒

- [ ] 对 Raw 建立现有文本/OCR 索引；
- [ ] 用用户真实问题召回；
- [ ] 生成 Candidate；
- [ ] 人工批准少量内容进入 Wiki 沙盒；
- [ ] 从新项目中测试 Wiki search 是否能找到；
- [ ] 记录第一轮不足并调整 Candidate/Wiki 规则。

验收：至少 10 条不同来源完整走过，并产生一份基于实际问题的 Wiki 迭代报告。

### Step 9：稳定后再事件化

- [ ] 评估轮询的延迟和成本；
- [ ] 如确有必要，接入飞书长连接/记录变更事件；
- [ ] 保留轮询作为补偿和漏事件恢复机制；
- [ ] 增加任务重放、超时 lease 回收和运行统计。

验收：事件重复、丢失或 Worker 重启不破坏幂等。

### Step 10：视觉能力延期门槛

只有下列条件满足才重启 OCR+VLM+ColPali 实验：

- [ ] 主协议至少稳定两个真实迭代周期；
- [ ] 飞书闭环连续处理至少 30 条真实输入；
- [ ] 有明确数据证明 OCR/文本召回无法回答某类高价值问题；
- [ ] 已准备远程 GPU/独立硬件或可接受的推理服务预算；
- [ ] 已定义图片缓存和 token 成本上限。

## 8. 本阶段不做

- 不在本机强行部署 ColPali 或大 VLM；
- 不为了绕过网站防护而自动破解 CAPTCHA、挑战页或访问控制；
- 不创建一套全新的 PDF、视频、Office 解析器；
- 不先做大规模爬虫；
- 不让 Raw 自动写入正式 Wiki；
- 不在缺少真实使用反馈时提前设计复杂知识本体。

## 9. 官方依据

- Robots Exclusion Protocol：<https://www.rfc-editor.org/rfc/rfc9309.html>
- HTTP Semantics：<https://www.rfc-editor.org/rfc/rfc9110.html>
- Playwright 登录状态与安全警告：<https://playwright.dev/docs/auth>
- Cloudflare Challenge Pages：<https://developers.cloudflare.com/cloudflare-challenges/challenge-types/challenge-pages/>
- yt-dlp Cookie、403、429 FAQ：<https://github.com/yt-dlp/yt-dlp/wiki/FAQ>
- yt-dlp 平台限制与账号风险：<https://github.com/yt-dlp/yt-dlp/wiki/extractors>
- 飞书列出 Base 记录：<https://open.feishu.cn/document/server-docs/docs/bitable-v1/app-table-record/list>
- 飞书订阅云文档事件：<https://open.feishu.cn/document/server-docs/docs/drive-v1/event/subscribe?lang=zh-CN>
- 飞书多维表格记录变更事件：<https://open.feishu.cn/document/ukTMukTMukTM/uYDNxYjL2QTM24iN0EjN/event-list>
- 飞书长连接事件接收：<https://open.feishu.cn/document/server-docs/event-subscription-guide/event-subscription-configure-/request-url-configuration-case>
