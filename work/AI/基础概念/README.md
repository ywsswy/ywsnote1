- 模型：可以理解成多层网络结构+一堆可训练参数组成的数学表示；

- 模型参数：
1）参数规模：xxxB，表示神经网络中可训练的参数量xxx十亿(K->M->B->T)；越大推理精度越高，速度会慢；
2）Local：开源的，企业内可以自己本地部署；
3）R1-Distill-Qwen-32B：经过蒸馏（Distill（训练数据来源））训练的，可以理解成就是先让牛的模型（R1，有685B总参数/37B 激活参数​）做1万道数学题，并写出详细的思考过程，把这些"大师解题思路"整理成教案，让学徒（最初是Qwen-32B这个小模型）对着这些教案反复学习微调（这个模型用的SFT/监督微调是全量（参数）微调（Full Fine-tuning，与之对应的另一种的训练方式是LoRA/QLoRA部分（参数）微调）），最终学徒不仅学会了答案，还学会了大师的思考方式，最终成为了只有32B的参数，但是能力却能接近685B参数；

- 可训练参数量：训练/微调时会更新权重的参数数量；决定训练成本/所需显存；
（1）在标准的全参数训练方式下等于推理时的总参数量，此时训练时的显存占用比推理高得多可能3/4倍，因为除了权重本身，还要存梯度等信息；
（2）部分参数微调的训练方式下会小于推理时的总参数量，例如LoRA（Low-Rank Adaptation）原始权重（也叫基座）冻结不变-不参与训练，可训练参数只有极少量新增的低秩矩阵（通常是原参数的 0.1%~1%），所以可以节省一些显存；如果想进一步降低显存，可以把原始权重量化一下（从 FP16 压到 4-bit NF4），这种叫做QLoRA；
- 推理时的总参数量：模型文件中所有参数之和；决定模型文件大小、加载所需显存；
- 推理时的激活参数量：单次推理实际参与计算的参数数量；决定推理速度（越少越快）；
（1）稠密模型的激活参数量等于推理时的总参数量：每一层都是一个完整的矩阵乘法，不存在“跳过某些参数”的机制。输入进来，所有神经元同时参与计算，直到输出；
（2）MoE （Mixture of Experts/混合专家）模型的激活参数量小于等于推理时的总参数量，由路由器决定：在每个 token 到来时动态决定：它根据 token 的特征，从 N 个专家中选择 top-k 个激活


- LM/语言模型

- LLM/大语言模型（Large Language Model）：模型参数更大，更“聪明”

```
闭源收费：GPT-4、Claude（Anthropic，创始团队是 前OpenAI 的成员，更在意AI安全避免有害）、Gemini（Google）；
开源可本地部署：Llama（Meta）、千问Qwen（阿里）、DeepSeek、Kimi（月之暗面/Moonshot AI，是中国 AI 独角兽公司）、GLM（北京智谱）；
有钱的时候可以考虑写代码用Claude（Opus比Sonnet更牛更慢）、问问题用Gemini；
没钱的时候可以考虑DeepSeek、元宝内的ds、元宝内的hy-v3）；


请求LLM的输入格式形如（分了角色更准，因为模型训练的时候对话数据就被标记成了不同角色）：
{
  "model":"deepseed/xxx",
  "messages":[
    {
      "role":"system",  // 系统prompt（系统提示词），设定上下文、角色和规则(rules可以放这里)，可以用于安全防注入
      "content": "你是一位专业的数学老师，请xxx"
    },
    {
      "role":"user",  //  用户第1轮输入的信息（如果上下文context/memory经过多轮对话之后特别长，这里agent可以把用户第1轮~第x轮对话/历史对话压缩成摘要（因为模型本身没有记忆，所以多轮对话的中的每一次对话对LLM来说都认为是“第一次对话”。。。你只能把历史对话塞进上下文里一起调用LLM，token爆炸。。。。白花花的银子），摘要写完下一个紧跟着的是role第x+1轮的问题）
      "content": "1+1等于多少"
    },
    {
      "role":"assistant",  // 模型第1轮生成的回复
      "content": "等于2"
    },
    {
      "role":"user",  //  用户第2轮输入的信息
      "content": "为什么呢？"  // 狭义的prompt就是在用户角度，“当前/本轮最新问的问题”（user input）（那么它就包含在content里面）
                               // 广义的prompt是传给LLM的全部内容（那么content也就包含在它里面）；
    },
    ...
  ]
}
```

- token：模型眼里"一个可处理的最小语义碎片"，上下文窗口、计费、max_output 全是以它为单位的。你看到的所有 maxToken / contextWindow数字，都是"最多能装多少个这种碎片"；
一个模型支持的contextWindow是固定的；input_tokens + output_tokens 不能超过 contextWindow；

- rule：可以理解成一段被填充进上下文的规则；各编程agent可能灵活根据源文件后缀确定本次使用的rule；

- RAG（Retrieval Augmented Generation）
是结合信息检索（Retrieval）和生成式LM（Generation）的技术框架；通过检索（通常使用向量数据库）知识库，把检索到的信息作为上下文，输入到生成式LM中，从而生成更准确、更有依据的答案或内容；优点是 能实时更新知识库、减少AI幻觉；能应用于：问答、客服、搜索；

- AI Agent(智能体)：LLM + 手脚（Tools Functions）、记忆（短期+长期）、目标感、行动循环，从“像人一样回答”变成“像人一样做”；（在RAG的基础上加了更多能力，Agent是更上层的，大部分应用都是直接使用agent，间接调用LLM和工具）；

【Q】有说法是LLM厂商在API层定义的Calling 格式，也有说法是Agent 开发者用prompt的方式指定格式；

![AI应用形态](https://ywsswy.top/imagehub/?path=AI应用形态.png)

- tool/function calling：agent跟LLM、工具之间约定的对话格式（类似于前端和后端约定的接口格式）；也有agent（如Cline）用XML格式跟LLM沟通的

- MCP（Model Context Protocol）：agent跟工具之间的桥梁，agent（使用MCP协议格式，像json）调用MCP server（不一定是服务器-SSE传输类型（2025年还推出了Streamable传输类型），本地不联网的也可以叫MCP server-stdio传输类型，只要对外的输入输出满足协议要求就算）发现/获取工具列表并调用工具；MCP server的内部可以封装一堆工具；

- MCP client/host：MCP的调用方，可以算是AI agent；

- skills：领域知识包（包含Prompt、流程、资源（按需读给上下文）和脚本（按需运行）的文件夹集合）；token是按需加载的（采用了渐进式披露机制）；例如准备10个不同领域的SKILL.md，开始只加载里面的 name 和 description字段，让系统知道「具备哪些可用能力」，决定使用哪个skill时再加载里面的正文（更详细的Prompt、流程，再进一步按需可选地加载里面的二级资源或者运行脚本）；（比rules好在token更节省，有结构规范好维护；比MCP好在注入了 SOP 可以把流程说的很细，并且也是按需暴露能力，避免MCP那种万一成千上万个工具AI都傻掉了-类似的工具不知道调用哪个）跟MCP的关系是互补的，MCP的进程可以是常驻的有状态的随时查询的，而skill层面设计上一个程序在触发时才执行，执行完就退出（但我个人感觉可以把MCP塞到skill里面可能可以融合）；

- subagent：对于一些独立的子任务，可以单独在这个子agent中完成。本质上是做了上下文隔离，子agent产生的上下文不会保留在主agent中。

- ReAct（Reasoning + Acting）：论文提到的一个思想，让AI模型“边想边做”的推理框架。思考、规划、结合工具调用从而解决复杂问题；

- vibe coding：年度科技词汇，并定义为：通过自然语言提示与AI协作生成可运行代码的新编程方式；出自前OpenAI联合创始人、前特斯拉人工智能主管Andrej Karpathy 发布的一条推文，大意是说： Vibe 编程，它让你完全沉浸在氛围中，甚至忘记代码的存在。



![AI技术矩阵](https://ywsswy.top/imagehub/?path=AI技术矩阵.png)