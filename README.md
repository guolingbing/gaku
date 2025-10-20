## [CNCC 2025 Tutorial 图智能体：范式、架构与实践](https://ccf.org.cn/cncc2025/schedule_d_4222)
### Graph Agent for KG Understanding

![](gaku.png)

基于大语言模型的智能体研究目前受到学界和工业界的广泛关注，现有工作在知识支撑、任务分解、路径决策等方面与图数据存在着深度耦合，一些方法更是反向推动了图标注、补全、对齐等图基础任务的研究。
本教程首次系统性地整合了图数据（图数据管理、图学习、图分析）与智能体系统两大前沿领域研究成果，构建了贯穿知识表示，认识推理，动态交互的完整技术框架，将为听众提供一个理解复杂图智能系统的全新视角。本教程通过深入剖析图与智能体的辩证关系，在增进听众对图学习与智能体认知的同时，更期望能够启发听众思维，推动CNCC社区的学术创新和发展，培育更多创新研究成果。

## Slides

- 位于slides文件夹


## 开发实战

### 安装环境

主要使用了以下库：
- langchain &nbsp;&nbsp;&nbsp;&nbsp; *用于搭建agent*
- langchain_ollama &nbsp;&nbsp;&nbsp;&nbsp; *ollama扩展，借助ollama调用本地LLM*
- langchain-openai &nbsp;&nbsp;&nbsp;&nbsp; *openai扩展，通过openai api调用LLM*
- langgraph &nbsp;&nbsp;&nbsp;&nbsp; *langchain的重要扩展，支持以图的形式构建agent*
- sentence-transformers &nbsp;&nbsp;&nbsp;&nbsp; *本项目中主要用来实现文本向量检索*
- networkx &nbsp;&nbsp;&nbsp;&nbsp; *构建和管理KG*
- jupyter &nbsp;&nbsp;&nbsp;&nbsp; *Notebook环境*
- pandas &nbsp;&nbsp;&nbsp;&nbsp; *数据处理*
- numpy &nbsp;&nbsp;&nbsp;&nbsp; *数据处理*
- scikit-learn &nbsp;&nbsp;&nbsp;&nbsp; *数据处理*


```
conda create -n gaku python=3.11 #创建虚拟环境
pip install -r requirements.txt #安装所有依赖
```


### 数据集
![](kg-example.png)

使用CoDeX-S数据集，面向三元组分类任务
- CoDeX-S-test.json &nbsp;&nbsp;&nbsp;&nbsp; *测试数据*
- CoDeX-S-train.json &nbsp;&nbsp;&nbsp;&nbsp; *训练数据，用于构造上下文KG*


### 运行

- 启动jupyter notebook或者在vs code中安装notebook扩展
- 打开run_gaku.ipynb
- 选择kernel为之前安装的gaku环境
- 逐步执行cell





