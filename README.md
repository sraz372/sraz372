# 宋洪宇 · sraz372

**AI 应用开发 / Python 开发** ｜ 2027 届 ｜ 重庆建筑工程职业学院 · 人工智能技术应用（大专在读）｜ 重庆 / 成都 / 自贡

喜欢把东西真正跑起来：写完之后一定配评测、压测或单测，指标和踩过的坑都写进 README，不写「理论上可以」。

---

## 项目

### [job-agent](https://github.com/sraz372/job-agent) — 求职岗位助手：ReAct 单智能体 + LangGraph 多智能体

用 Function Calling 让模型自己决定「调哪个工具、调几次」，多步完成「找岗位 → 按薪资筛 → 查任职要求」，回答全部引自本地真实采集数据，可溯源到源文件。同一套工具给了两种编排：`react_agent.py` 单 Agent 循环，`langgraph_agent.py` 用 LangGraph 的 Supervisor 调度三个专职 Agent。

- ReAct 版：3 个工具自主调度（岗位列表 / 薪资筛选 / 知识库检索），接入 **121 条**真实采集岗位（成都 56 / 重庆 47 / 自贡 13 / 泸州 5），经本地网关接入智谱 GLM 与 DeepSeek，带重试与降级
- LangGraph 版：Supervisor 拆子问题路由 → 岗位检索 / 薪资筛选 / JD 解读三个 Agent 各持一个工具 → Synthesize 只按 evidence 写答案；State 用 `Annotated[list, operator.add]` 累积证据，routes 去重防转圈，支持 `LG_FAKE=1` 干跑单测
- 采集器两套对照：DrissionPage（CDP 直连）与 Playwright（自动等待 + storage_state 登录态），产物同格式；命中验证页直接失败不硬刷
- 在工具层兜住轻量模型的三类不稳定行为：薪资字段复述丢失后按「公司+岗位」回查补全、无效方向参数自动忽略（漏检 8 条 → 13 条）、重复调用拦截与伪工具调用抑制

<img src="assets/job-agent-demo.png" alt="job-agent 真实运行：三轮追问" width="820">

> 真实运行：自贡岗位查询 → 5K 以上筛选 → 换城市追问任职要求（自动切工具），全过程可复现
>
> 演示时使用完整本地环境（网关 + RAG 服务 + 数据集），仓库内的精简版可直接跑

`Python` · `OpenAI Function Calling` · `ReAct` · `LangGraph`（Supervisor 多 Agent）· `Playwright` · `多轮上下文`

### [rag-campus-qa](https://github.com/sraz372/rag-campus-qa) — 本地文档 RAG 问答服务

文档解析 → 切片 → 向量化 → 检索 → 带引用作答，检索不到就明确拒答，不让模型自由发挥。

- 自建评测集（17 条可答 + 3 条知识库外问题），一键算 **hit@4 / hit@1 / MRR / 拒答率**：岗位知识库 hit@4 **17/17**、hit@1 **88.2%**、MRR **0.931**，3 条负样本全部正确拒答
- 知识库不是抄的：814 条真实招聘岗位，三轮清洗规则收敛到 145 条，语料从 10 块扩到 **171 块**
- 自己写向量层（NumPy 归一化点积 + npz 落盘，30 行）：系统策略拦截向量库的 grpc DLL 之后换的，零外部依赖
- 定位过「`/health` 秒回、`/ask` 挂满 120s」的假死：根因是国内拉 Embedding 模型超时，把镜像配置前置到统一 config，热调用稳定 **0.88s**

`Python` · `FastAPI` · `sentence-transformers(bge-small-zh)` · `NumPy` · `Streamlit` · `DeepSeek API`

### [llm-gateway](https://github.com/sraz372/llm-gateway) — OpenAI 兼容的多模型统一网关

把 DeepSeek / 通义千问 / Kimi 收进一个 OpenAI 兼容接口，客户端只改 `base_url`。

- 五层可靠性：指数退避重试 → 跨厂商自动降级 → 熔断（连续失败 3 次冷却 60s）→ 每 key **Redis 滑动窗口限流**（ZSET + Lua 原子，多副本共享计数）→ SQLite 分次记账
- **11 条单元测试**覆盖降级、熔断、不可重试状态码、全部失败、计价与指定厂商，以及限流命中、窗口滑动、20 线程抢 5 配额只过 5、Redis 掉线自动降级；Redis 起不来时自动退回进程内令牌桶，服务不中断
- 演练故意配错主 key：`401`（139 ms）后自动切备用厂商 `200`，总耗时 **832 ms**，账本正确记录降级 1 次
- 真实调用计价核对：973 ms、入 17 / 出 19 token、**¥0.000186**，与单价公式逐项一致；自建面板 20s 刷新成功率、降级次数、P95 与当日花费

`Python` · `FastAPI` · `httpx` · `SQLite` · `pytest`

### [boss-auto-apply](https://github.com/sraz372/boss-auto-apply) — BOSS 直聘岗位采集与限速投递流水线

本地运行的求职自动化流水线：**采集岗位 → 学历/经验/黑名单硬筛 → 生成招呼语与简历长图 → 限速投递 → 日志防重复**。Python + DrissionPage，经 Chrome CDP 连接本机浏览器，简历资料不出本机。

- 采集：DrissionPage + CDP 驱动真实浏览器，按「关键词 × 城市」分轮采集，结构化入库并记录原始/滤除/入库数量
- 硬筛：标题命中白名单、排除黑名单词与行业；学历只留「不限 / 大专 / 中专及以下」，经验只留「不限 / 应届 / 一年内」；已投公司跨运行目录去重，按关键词/实习/Python/偏好城市打分，过门槛才入选
- 投递：attach 已开的调试浏览器（9222），110 秒间隔、单小时硬上限 ≤30 条；已沟通自动跳过，命中「今日沟通上限」立刻停
- 材料：按岗位标题套招呼语，用 `profile.json` 资料本地渲染竖版简历长图，渲染后校验尺寸与清晰度
- 记账：投递记录写 `apply_send_log.jsonl`，一家一行，重复跑自动跳过，不重复打扰同一 HR

`Python 3.12` · `DrissionPage`（Chrome CDP）· `Pillow` · 本地 JSON 配置与日志

---

## 其他做过的东西

| 项目 | 一句话 |
|---|---|
| AI 虚拟主播「大肥鱼」 | 基于 Open-LLM-VTuber 接 Live2D 与 LLM 对话链路，本地部署 Breeze-TTS-2（GGUF 量化 + audio.cpp），解决推理时的音色漂移 |
| 毕业设计：交通标志检测 | 自建 4 类 880 张数据集，PicoDet-s 轻量网络，mAP@0.5 **0.892**、mAP@0.5:0.95 0.669、单图 **47.95 FPS** |
| 中文分词模型 | 字符级词表 + BIOES 标签体系，PyTorch BiLSTM 完成训练、评估与完整推理流程 |
| Linux 与 Docker 运维 | CentOS 系统配置、yum 仓库、mount、Docker 安装与容器操作，常见报错独立排查 |

---

## 技能

`Python`（熟练）· `Shell`（基础）· `FastAPI` / `RESTful` / `uvicorn` ·
`RAG` / `Prompt 设计` / `Embedding 向量检索` / `多模型降级调度` / `Function Calling` / `ReAct` 工具调度 ·
`LangGraph`（Supervisor 多 Agent 编排）· `Redis`（ZSET 滑动窗口限流 + Lua）·
`DrissionPage` / `Playwright` / `CDP` 浏览器自动化 ·
`pytest` / `httpx` / `SQLite` · `PyTorch` · `PaddleDetection(PicoDet)` ·
`Pandas` / `NumPy` / `Matplotlib` · `Linux(CentOS)` / `Docker` / `Git`

---

## 联系

邮箱：**3213131989@qq.com** ｜ 简历可私信索取

<!--
想把项目 Pin 到主页：主页右上 "Customize your pins" → 勾选 rag-campus-qa、llm-gateway 与 boss-auto-apply。
-->
