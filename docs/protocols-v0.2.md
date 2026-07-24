# OKS 采集与 Raw 处理协议

状态：`v0.2 baseline`。从 2026-07-19 起，新增 Source Adapter、解析能力和 Raw Bundle 必须遵循本文及 `schemas/` 下的机器可读 Schema。旧 `raw-multimodal/v0.1` 产物继续可读，但不得伪装成 v0.2。

## 四份核心协议

### A. Capture Envelope

回答“用户提交了什么”。Schema：`schemas/capture-envelope.schema.json`。

`content_hash` 是规范化 Capture 内容的 SHA-256，而不是 URL 哈希：

1. 将 `source_type`、`source_uri`、`content`、`user_note`、`attachments`、可选 `source_snapshot` 组成对象；
2. 附件项至少纳入 `source_token/name/size/mime_type/sha256`；
3. 对键排序、UTF-8、无多余空白的 JSON 求 SHA-256；
4. 公网文件或浏览器页面取得快照后，`source_snapshot` 纳入最终 URL、MIME、大小和原件 SHA-256，再重新计算最终 Capture hash；
5. 不纳入 `capture_id/captured_at/submitted_by/capture_adapter` 等运行元数据。

平台流媒体没有被长期保留时，`source_snapshot.kind=reference` 且 `content_hash_status=unavailable`。此时 `sha256` 只校验平台来源引用清单，绝不能宣称它是整段媒体的内容哈希。若确实保存了原媒体，才允许使用 `kind=content` 与 `content_hash_status=verified`。

因此，同一条飞书记录只要正文、备注、附件列表/附件内容或同 URL 的实际快照内容发生变化，就会产生新的 `content_hash`。URL 相同不能视为同一 Capture。

### B. Capability Manifest

回答“当前安装了哪些解析 Job、接受什么、如何运行、产出什么”。Schema：`schemas/capability-manifest.schema.json`。

Studio 只读取 Manifest 构建确定性路由；Prompt 可以解释选择，但不是能力注册表。`command` 是参数模板，不得包含密钥。`required_environment` 只声明环境和依赖，不携带凭据值。

### C. Processing Run

回答“某个解析 Job 的一次实际执行发生了什么”。Schema：`schemas/processing-run.schema.json`。

- Job：`job.namespace + job.name + job.version`；
- Run：独立 `run_id`、开始/结束时间、全局状态；
- Dataset：输入 Capture/文件与输出 Bundle/文件；
- Modalities：逐模态 `pending/running/succeeded/partial/failed/skipped`；
- 血缘：Run 记录 `inputs` 与 `outputs`，Bundle 再保存简化 PROV 关系。

全局 `complete` 仅表示声明的必需模态全部成功；部分成功必须写 `partial`，不得用“生成了某些文件”代替完整性判断。

### D. Raw Bundle v0.2

回答“可追溯的机械抽取产物是什么”。Schema：`schemas/raw-bundle-v0.2.schema.json`，清单文件名固定为 `bundle.json`。

```text
bundle.json
source/
content.md
evidence.jsonl
assets/
derived/
quality-report.json
processing-runs.jsonl
```

`derived/` 可保存 OCR、ASR 和可选 AI observation；AI observation 必须标注模型、输入证据、成本/时间和 `unreviewed/reviewed`，不能覆盖机械抽取正文。

溯源采用简化 W3C PROV：原件和输出是 Entity，实际解析是 Activity，解析器及版本是 Software Agent；至少记录 `used`、`wasGeneratedBy`、`wasDerivedFrom`，原件标记 `primary_source=true`。

## 配套协议：Fetch Receipt

`schemas/fetch-receipt.schema.json` 记录链接实际如何访问、重定向、HTTP/Challenge/登录失败及建议下一步。`http_probe` 只分类和取样；`http_snapshot` 受大小、超时、重定向和公网地址限制并记录下载 SHA-256。探测成功不等于 Raw 成功。

公开页面若返回 `JS_RENDER_REQUIRED`，HTTP 路线必须先停止且不得生成 Raw；随后由 `web.browser-snapshot` 保存渲染后 HTML、整页截图和资源清单，再作为新的 Processing Run 继续处理。

## 真实性规则

- 只有 `bundle.json` 通过 Schema、必需文件存在且 `quality-report.json` 一致时，Base 才能写 `Raw就绪`。
- CAPTCHA、登录墙或访问限制写 `needs_user_action/需授权`，不绕过、不伪造正文。
- 平台提取器遇到 412、403、登录或地域限制时保留失败 Run；在未取得合规内容前不创建空 Raw Bundle，也不自动注入浏览器 Cookie。
- Raw 就绪不等于进入 Wiki；Wiki 晋升始终需要独立候选与人工审核。
