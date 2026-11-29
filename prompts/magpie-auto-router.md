# 一键让 AI 自动帮你把 Magpie 免费模型拆成「5 维度智能路由组」

> 适用对象：已经通过网页或一键插件把各家免费模型接进本地 **Magpie**（`yetone/magpie`）的用户。  
> 使用方式：把下面整段提示词直接复制发给 **Claude Code / Antigravity / Codex / Muse** 即可自动盘点并配置完成（**不会删除或修改你原有的自定义路由组**）。

---

```text
请帮我把我本机 Magpie 里的所有免费供应商和模型，按「5 维度智能分流」原则自动拆分成结构化路由组并完成实测验证。

严格按以下 5 步执行（不要删改我原有的任何自定义路由组）：

### Step 1：盘点本机 Magpie 真实家底
先在终端找到本机 `magpie` 可执行文件（优先 `which magpie`，找不到则在 `/Applications/magpie.app/Contents/MacOS/magpie` 查找），只读执行：
1. `magpie providers`
2. `magpie models`
3. `magpie groups`
4. `magpie group rule --help`

输出一份简明盘点：共有几家供应商、分别有多少可用模型，并**明确标出哪些渠道里混有非免费/付费模型**（例如 `opencode-zen` 目录下只有 `*-free` 和 `big-pickle` 免费，其余非 `-free` 模型绝不能直接用 `*` 全放进兜底池）。

### Step 2：向我确认 1 件事（临期额度顺序）
把盘点结果列给我，只问我一个问题：
「这些渠道里，哪些是限时活动/快到期的额度（请告诉我到期时间先后顺序），以及有没有不希望发送敏感工作代码的目录？」
（如果我直接回复“按默认/你看着办”，就直接进入 Step 3。）

### Step 3：按 5 个维度创建专业子池 + 1 个总控入口 `group/free-router`
全部使用我本机 `magpie models` 真实存在的模型 ID，创建以下分组（已有同名组则跳过或提醒）：
1. **`burn-first`（临期先烧组，`routing=drain stays=auto`）**：按到期时间从近到远排列快过期的活动额度，优先消耗不浪费。
2. **`heavy-pro`（旗舰攻坚组，`routing=smart stays=session`）**：挑出我池子里最强的旗舰编码/推理模型（如 GLM-5.4/5.3、Qwen4-Max、DeepSeek-V4-Pro、Kimi-K3.1-Pro、AWS Quick smart/advanced 等；如果多厂商有同名聚合 `group/auto-*`，优先使用聚合组做多商互备），用 `stays=session` 锁住同一会话的供应商以保住 Prompt Cache。
3. **`daily-fast`（日常高速主力组，`routing=fast stays=auto`）**：放入多厂商互备的轻量高性价比主力模型（如 DeepSeek-V4.1-Flash、GLM-5.3-Flash、Qwen3.8-Flash/27B 等），绝对不要和旗舰模型混在同一个 `fast` 组里。
4. **`vision-pool`（看图专池，`routing=order`）& `long-ctx`（超长上下文专池，`routing=order stays=session`）**：分别挑出我池子里支持视觉的多模态模型，以及支持 128K~1M 的长文本模型。
5. **`free-fallback`（零元永久兜底组，`routing=drain`）**：只放真正 0 元/无限续杯的免费模型（例如 `opencode-zen/*-free,opencode-zen/big-pickle` 精确过滤，绝不混入收费模型）。
6. **`free-router`（唯一总入口，`routing=order stays=auto`）**：按 `burn-first → daily-fast → heavy-pro → free-fallback → vision-pool → long-ctx` 顺序作为底座。

### Step 4：给 `group/free-router` 挂载 7 条规则与意图分类器
注意 Magpie CLI 的规则顺序要求：**必须先加 `intent=` 规则并在该命令里带上 `classifier=<小模型1>,<小模型2>`**（或同步追加其他规则）：
1. `compact`（对话压缩）→ `use=group/burn-first,group/free-fallback`
2. `when="subagent"`（子 Agent 翻仓库/探索）→ `use=group/daily-fast,group/free-fallback`
3. `images`（带图片请求）→ `use=group/vision-pool`
4. `tokens=128k`（长文本请求）→ `use=group/long-ctx`
5. `effort=high`（高推理要求）→ `use=group/heavy-pro`
6. `intent="complex architecture design, multi-file debugging, or planning" classifier=<我池里两个最稳的轻量模型>` → `use=group/heavy-pro`
7. `intent="quick question, small single-file edit, or shell lookup"` → `use=group/daily-fast`
（如果我指定了敏感工作目录，再给匿名共享免费池挂上 `pause=... folders=...` 护栏。）

### Step 5：真实发请求验货并回报结果
执行 `magpie group free-router` 核验全部规则与分类器生效后，向本机网关 `http://127.0.0.1:3425/v1/chat/completions`（`model: "group/free-router"`）分别发 1 个简单命令问题和 1 个复杂架构设计问题测试响应耗时与返回内容，最后把配置总览与如何切进 Claude Code / Codex / DeepSeek Harness 汇报给我。
```
