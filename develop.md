1. 对话处理主流程（agent 层）
目录：agent/ 或 rag/flow/pipeline.py

改动点：

在对话 pipeline 中，增加 动态记忆模块：

维护一个“业务意图图谱”（graph），记录对话中提到的关键实体、关系、意图。

在拼接上下文时，不是简单拼接最近 N 轮，而是通过 注意力机制选择最相关的节点和历史信息。

可以新增一个文件：agent/memory_manager.py，专门管理 短期记忆（最近几轮）+ 长期记忆（意图图谱）。
2. 干扰信息过滤模块
目录：plugin/ 或 agent/filters/

改动点：

在 task_executor 里，文档分块前已经有过滤逻辑；但在 对话场景，需要新增一个 闲聊/无关信息过滤器。

可以实现一个轻量分类器（规则 + LLM），判断一句话是否与业务相关。

在 pipeline.py 里调用过滤器，把无关内容丢掉。

3. 动态记忆与注意力机制
目录：agentic_reasoning/ 或 rag/context_selector.py

改动点：

在这里实现 context_selector，根据注意力权重选择上下文：

输入：当前 query + 历史对话（存储在 memory graph）。

输出：最相关的 K 条上下文。

可以用简单的 TF-IDF/embedding 相似度，或者更复杂的 transformer 注意力。

4. 自动摘要与多维度信息提取
目录：rag/summarizer.py（可新建）

改动点：

当对话超过 20 轮时，触发自动摘要，把历史对话压缩成结构化信息（意图、实体、维度）。

存入 history_data_agent/summary_memory.json 或数据库。

在拼接上下文时，优先使用摘要，而不是原始对话。

5. 数据库/存储层
目录：history_data_agent/

改动点：

新增 business_intent_graph.py，存储“业务意图图谱”。

节点：实体（凭证号、金额、科目…）

边：关系（属于、涉及、异常原因…）

在对话中动态更新。