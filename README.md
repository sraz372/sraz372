# 宋洪宇 · sraz372

**AI 应用开发 / Python 开发** ｜ 2027 届 ｜ 重庆建筑工程职业学院 · 人工智能技术应用（大专在读）｜ 重庆 / 成都 / 自贡

喜欢把东西真正跑起来：写完之后一定配评测、压测或单测，指标和踩过的坑都写进 README，不写「理论上可以」。

---

## 项目

### [rag-campus-qa](https://github.com/sraz372/rag-campus-qa) — 本地文档 RAG 问答服务

文档解析 → 切片 → 向量化 → 检索 → 带引用作答，检索不到就明确拒答，不让模型自由发挥。

- 自建评测集（17 条可答 + 3 条知识库外问题），一键算 **hit@4 / hit@1 / MRR / 拒答率**：岗位知识库 hit@4 **17/17**、hit@1 **88.2%**、MRR **0.931**，3 条负样本全部正确拒答
- 知识库不是抄的：814 条真实招聘岗位，三轮清洗规则收敛到 145 条，语料从 10 块扩到 **171 块**
- 自己写向量层（NumPy 归一化点积 + npz 落盘，30 行）：系统策略拦截向量库的 grpc DLL 之后换的，零外部依赖
- 定位过「`/health` 秒回、`/ask` 挂满 120s」的假死：根因是国内拉 Embedding 模型超时，把镜像配置前置到统一 config，热调用稳定 **0.88s**

`Python` · `FastAPI` · `sentence-transformers(bge-small-zh)` · `NumPy` · `Streamlit` · `DeepSeek API`

### [llm-gateway](https://github.com/sraz372/llm-gateway) — OpenAI 兼容的多模型统一网关

把 DeepSeek / 通义千问 / Kimi 收进一个 OpenAI 兼容接口，客户端只改 `base_url`。

- 五层可靠性：指数退避重试 → 跨厂商自动降级 → 熔断（连续失败 3 次冷却 60s）→ 每 key 每分钟限流 → SQLite 分次记账
- 6 条单元测试覆盖降级、熔断、不可重试状态码、全部失败、计价与指定厂商，全部通过
- 演练故意配错主 key：`401`（139 ms）后自动切备用厂商 `200`，总耗时 **832 ms**，账本正确记录降级 1 次
- 真实调用计价核对：973 ms、入 17 / 出 19 token、**¥0.000186**，与单价公式逐项一致；自建面板 20s 刷新成功率、降级次数、P95 与当日花费

`Python` · `FastAPI` · `httpx` · `SQLite` · `pytest`

### [boss-auto-apply](https://github.com/sraz372/boss-auto-apply) — BOSS 直聘岗位采集与限速投递流水线

在开源爬取 Skill 框架（MIT）上做本地落地，独立写了投递器，把「采集 → 硬筛匹配 → 材料生成 → 限速投递 → 日志防重复」串成可以反复重跑的流水线。

- 采集：DrissionPage + CDP 驱动真实浏览器，按「关键词 × 城市」分轮采集；遇到 `jobType=1901,1902` 一次传会全部返回空，改成单类型分轮再合并，累计 **3000+ 条**结构化岗位
- 硬筛：标题命中白名单才留；学历只留「不限 / 大专」，经验只留「应届 / 一年内」；销售、外包、合伙人、标注、运维、硬件等黑名单词直接丢弃，不消耗当日沟通额度
- 投递器：优先 attach 已开的调试浏览器（9222），收尾只关标签页不关浏览器，避免 cookie 没落盘被踢登录；110 秒间隔 + 单小时 45 条配额，已沟通自动跳过，命中「今日沟通上限」立刻停
- 材料：按岗位类别生成招呼语 + 本地渲染竖版简历长图，渲染后做尺寸与清晰度校验
- 记账防重：每家投递记录落日志，重复跑自动跳过，不会重复打扰同一个 HR；关键词、城市、门槛、黑名单都在配置文件里可改
- 实际跑量：累计投递 **238** 个岗位，日均 10–20 个

`Python 3.12` · `DrissionPage`（Chrome CDP）· `Pillow` · 本地 JSON 配置与日志 · 自动化流水线

> 架构源于 [zhansan379/boss-crawler-skill](https://github.com/zhansan379/boss-crawler-skill)；投递器、采集分轮、投递闸门、筛选与记账为自写，LICENSE 双署名。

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
`RAG` / `Prompt 设计` / `Embedding 向量检索` / `多模型降级调度` ·
`DrissionPage` / `CDP` 浏览器自动化 ·
`pytest` / `httpx` / `SQLite` · `PyTorch` · `PaddleDetection(PicoDet)` ·
`Pandas` / `NumPy` / `Matplotlib` · `Linux(CentOS)` / `Docker` / `Git`

---

## 联系

邮箱：**3213131989@qq.com** ｜ 简历可私信索取

<!--
想把项目 Pin 到主页：主页右上 "Customize your pins" → 勾选 rag-campus-qa、llm-gateway 与 boss-auto-apply。
-->
