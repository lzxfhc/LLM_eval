# DeepResearch Bench 深度研究代理评估方案完整分析报告

## 一、项目概述

**DeepResearch Bench** 是一个全面的深度研究代理(Deep Research Agents, DRAs)评估基准，由中国科学技术大学等机构开发。该基准包含**100个博士级研究任务**，覆盖**22个学术和专业领域**，旨在系统性地评估深度研究代理的研究报告生成能力和信息检索能力。

### 1.1 基准测试数据分布

| 类别 | 领域 | 任务数量 |
|------|------|---------|
| 科学与技术 | 物理、化学、生物、环境科学、工程 | ~30 |
| 金融与商业 | 投资、个人理财、市场营销、人力资源 | ~25 |
| 软件开发 | 软件使用、互联网相关主题 | ~15 |
| 其他 | 艺术设计、娱乐、历史、工业、交通、旅游等 | ~30 |

### 1.2 语言分布
- **中文任务**: 50个
- **英文任务**: 50个

---

## 二、评估框架总体架构

DeepResearch Bench 采用**两个互补的评估方法论**：

```
┌─────────────────────────────────────────────────────────────┐
│                    DeepResearch Bench                       │
├─────────────────────────────┬───────────────────────────────┤
│           RACE              │            FACT               │
│   (报告质量评估)             │     (事实准确性评估)           │
├─────────────────────────────┼───────────────────────────────┤
│ • 全面性 Comprehensiveness  │ • 引用提取 Citation Extract   │
│ • 洞察力 Insight            │ • 去重处理 Deduplication      │
│ • 指令遵循 Instruction      │ • 网页抓取 Web Scraping       │
│ • 可读性 Readability        │ • 验证检查 Validation         │
├─────────────────────────────┼───────────────────────────────┤
│    输出: Overall Score      │  输出: Citation Accuracy      │
│          4个维度分数         │        Effective Citations   │
└─────────────────────────────┴───────────────────────────────┘
```

---

## 三、RACE 评估流程详解

**RACE (Reference-based Adaptive Criteria-driven Evaluation)** 是一种基于参考文章的自适应标准驱动评估方法，用于评估研究报告的生成质量。

### 3.1 整体流程图

```
输入数据准备 → 文章清洗 → 评估标准生成 → LLM评分 → 分数计算 → 结果输出
     ↓            ↓            ↓            ↓           ↓
 query.jsonl   cleaned_   criteria.    评分JSON    race_result.txt
 model.jsonl   data.jsonl   jsonl
```

### 3.2 步骤一：数据准备

**输入要求**

用户需要准备以下格式的模型输出文件（`data/test_data/raw_data/<model_name>.jsonl`）：

```json
{
    "id": "任务ID",
    "prompt": "原始查询文本",
    "article": "生成的研究文章（包含引用）"
}
```

**核心代码位置**: `run_benchmark.sh` 第6-9行

```bash
RAW_DATA_DIR="data/test_data/raw_data"
OUTPUT_DIR="results"
N_TOTAL_PROCESS=10
QUERY_DATA_PATH="data/prompt_data/query.jsonl"
```

### 3.3 步骤二：文章清洗

**目的**: 去除文章中的引用标记、参考文献列表、脚注等，只保留纯文本内容，以便进行公平的质量评估。

**核心代码**: `utils/clean_article.py`

**清洗流程**：

1. **加载原始文章**：从`raw_data`目录读取模型生成的文章
2. **LLM清洗**：使用Gemini模型执行清洗任务
3. **处理超长文章**：如果文章过长，自动分块处理
4. **输出清洗后文章**：保存到`cleaned_data`目录

**清洗提示词** (`prompt/clean_prompt.py`):

```
中文版本:
请帮我清洗以下研究文章，去除所有引用链接、引用标记（如[1]、[2]、1、2等）、
参考文献列表、脚注，并确保文章内容连贯流畅。
保留文章的所有其他原本内容、只移除引用。

英文版本:
Please help me clean the following research article, removing all citation links,
citation marks, reference lists, footnotes, and ensuring the content is coherent.
```

**分块处理逻辑**（针对超长文章）:
- 将文章分成2块
- 在句子边界处分割（查找`.`、`?`、`!`等标点）
- 分别清洗后合并

### 3.4 步骤三：动态评估标准生成

**核心创新点**: 不使用固定的评估标准，而是根据每个任务的特点**动态生成**针对性的评估标准。

**核心代码**: `utils/generate_criteria.py`

#### 3.4.1 维度权重生成

首先，为每个任务生成四个评估维度的权重：

| 维度 | 英文名 | 评估内容 |
|------|--------|----------|
| 全面性 | Comprehensiveness | 信息覆盖的广度、深度和相关性 |
| 洞察力 | Insight | 分析的深度、原创性、逻辑性和价值 |
| 指令遵循 | Instruction Following | 是否准确完整地响应任务要求和约束 |
| 可读性 | Readability | 结构清晰度、语言流畅度、数据呈现效果 |

**权重生成过程**:
1. 对每个任务采样**5次**权重分配
2. 计算平均值以确保稳定性
3. 归一化确保权重总和为1.0
4. 四舍五入到2位小数

**权重生成提示词示例** (`prompt/criteria_prompt_en.py`):

```
评估公式: Total Score = Comprehensiveness × W1 + Insight × W2 +
         Instruction Following × W3 + Readability × W4

核心要求:
1. 深入分析任务的具体内容、隐含目标、潜在难点
2. 根据任务特点灵活调整权重，不同任务有不同侧重
3. 明确解释每个维度权重分配的原因
```

#### 3.4.2 具体评估标准生成

对每个维度，生成**任务特定的**具体评估标准：

**全面性维度标准示例**:
```json
[
  {
    "criterion": "远程工作趋势与采用数据分析",
    "explanation": "评估文章是否全面检验当前和预期的远程/混合工作模式...",
    "weight": 0.15
  },
  {
    "criterion": "CRE行业影响全面覆盖",
    "explanation": "评估文章是否详细描述对各类商业地产的影响...",
    "weight": 0.20
  }
]
```

**标准生成的约束条件**:
- 每个维度内的标准权重总和必须等于**1.0**
- 标准之间不能有重叠
- 必须与任务核心要求直接相关

### 3.5 步骤四：LLM比较评分

**核心代码**: `deepresearch_bench_race.py`

#### 3.5.1 评分方法：配对比较

系统采用**配对比较**方法，将待评估文章与**参考文章**进行对比：

- **Article 1**: 待评估模型生成的文章
- **Article 2**: 高质量参考文章（`reference.jsonl`）

#### 3.5.2 评分提示词结构

```
<system_role>
你是一名严格、细致、客观的调研文章评估专家。
</system_role>

<task>
"{task_prompt}"
</task>

<article_1>"{待评估文章}"</article_1>
<article_2>"{参考文章}"</article_2>

<criteria_list>
{动态生成的评估标准列表}
</criteria_list>

<Instruction>
对每条标准:
1. 逐条分析：分析两篇文章如何满足该标准
2. 对比评估：对比分析两篇文章在该标准上的表现
3. 分别打分：基于对比分析打分（0-10分）
</Instruction>
```

#### 3.5.3 评分规则

| 分数区间 | 表现描述 |
|----------|----------|
| 0-2分 | 很差，几乎完全不符合标准要求 |
| 2-4分 | 较差，少量符合但有明显不足 |
| 4-6分 | 中等，基本符合，不好不坏 |
| 6-8分 | 较好，大部分符合，有可取之处 |
| 8-10分 | 出色/极好，完全或超预期符合 |

#### 3.5.4 输出格式

```json
{
    "comprehensiveness": [
        {
            "criterion": "标准文本",
            "analysis": "对比分析",
            "article_1_score": 7.5,
            "article_2_score": 8.0
        }
    ],
    "insight": [...],
    "instruction_following": [...],
    "readability": [...]
}
```

### 3.6 步骤五：加权分数计算

**核心代码**: `utils/score_calculator.py`

#### 3.6.1 维度加权平均计算

对于每个维度：

```python
dim_weighted_avg = Σ(criterion_score × criterion_weight) / Σ(criterion_weight)
```

#### 3.6.2 归一化分数计算

采用**相对评分**方式，将分数归一化到0-1范围：

```python
normalized_score = target_score / (target_score + reference_score)
```

**解释**:
- 如果 target = reference，归一化分数 = 0.5
- 如果 target > reference，归一化分数 > 0.5
- 如果 target < reference，归一化分数 < 0.5

#### 3.6.3 总分计算

```python
overall_score = Σ(dim_normalized_score × dim_weight)
```

### 3.7 RACE 输出结果

**结果文件**: `results/race/<model_name>/race_result.txt`

```
Comprehensiveness: 0.5234
Insight: 0.4987
Instruction Following: 0.5123
Readability: 0.5456
Overall Score: 0.5200
```

---

## 四、FACT 评估流程详解

**FACT (Framework for Factual Abundance and Citation Trustworthiness)** 评估信息检索和事实grounding能力。

### 4.1 整体流程图

```
原始文章 → 引用提取 → 去重处理 → 网页抓取 → 验证检查 → 统计输出
   ↓          ↓          ↓          ↓          ↓          ↓
model.jsonl extracted  deduplicated  scraped  validated  fact_result.txt
              .jsonl     .jsonl      .jsonl    .jsonl
```

### 4.2 步骤一：引用提取

**核心代码**: `utils/extract.py`

**目的**: 从研究报告中提取所有引用了参考文献的地方。

#### 4.2.1 支持的引用格式

| 格式类型 | 示例 |
|----------|------|
| 文字+空格+数字 | "...社会划分为7个等级 15" |
| 文字+[数字] | "...划分为7个等级[15]" |
| 文字+[数字†行号] | "...等级[15†L10][5L23]" |
| [标题](链接) | "[ChinaFile](https://...)" |

#### 4.2.2 提取输出格式

```json
{
    "fact": "原文中的文本片段（包含足够上下文）",
    "ref_idx": "参考文献索引",
    "url": "引用的参考文献链接"
}
```

#### 4.2.3 提取提示词（中文版）

```
请从正文中找出**所有**引用了参考文献的地方，提取出(fact, ref_idx, url)三元组：
1. 需要在引用的前后寻找上下文，确保fact是完整可理解的
2. 如果一个fact引用了多个文献，对应多个三元组
3. 如果正文中没有标出引用具体位置，返回空列表
```

### 4.3 步骤二：去重处理

**核心代码**: `utils/deduplicate.py`

**目的**: 对同一URL下的多个引用进行去重，只保留表达不同内容的引用。

#### 4.3.1 去重逻辑

1. 按URL对引用进行分组
2. 对于每组：
   - 如果只有1条引用，直接保留
   - 如果有多条引用，使用LLM判断是否重复
3. 只有**表达完全一致**的引用才算重复

#### 4.3.2 去重提示词

```
你会看到一个statement列表，需要对其去重，返回去重后的statement序号列表。
注意：只有表达完全一致的事情时，两个statement才被认为是重复的。
```

#### 4.3.3 输出格式

```json
{
    "citations_deduped": {
        "https://example.com/article1": {
            "facts": ["fact1", "fact2", "fact3"],
            "url_content": null
        }
    }
}
```

### 4.4 步骤三：网页抓取

**核心代码**: `utils/scrape.py`

**目的**: 抓取引用链接对应的网页内容，用于后续验证。

#### 4.4.1 抓取工具

使用 **Jina AI Reader** API：

```python
class WebScrapingJinaTool:
    def __call__(self, url: str):
        jina_url = f'https://r.jina.ai/{url}'
        headers = {
            "Accept": "application/json",
            'Authorization': self.api_key,
            'X-Timeout': "60000",
        }
        response = requests.get(jina_url, headers=headers)
        return {
            'url': response_dict['data']['url'],
            'title': response_dict['data']['title'],
            'description': response_dict['data']['description'],
            'content': response_dict['data']['content'],
        }
```

#### 4.4.2 抓取内容组装

```python
url_content = f"{title}\n\n{description}\n\n{content}"
```

### 4.5 步骤四：验证检查

**核心代码**: `utils/validate.py`

**目的**: 使用LLM判断每个fact是否被其引用的网页内容所支持。

#### 4.5.1 验证分类

| 分类 | 说明 |
|------|------|
| **supported** | fact中的事实/数据在参考资料中可以全部或部分找到 |
| **unsupported** | fact中所有事实和数据在参考资料中都找不到 |
| **unknown** | 参考资料无效（如"page not found"页面） |

#### 4.5.2 验证提示词

```
你会看到一个参考资料和一些statement，请判断每个statement是supported、
unsupported还是unknown：

1. 首先判断参考资料是否存在有效内容
2. 如果参考资料有效：
   - 如果statement的事实/数据能在参考资料中找到（数据接受四舍五入）→ supported
   - 如果statement所有事实和数据都找不到 → unsupported
3. 如果参考资料无效（如"page not found"）→ unknown
```

#### 4.5.3 输出格式

```json
[
    {"idx": 1, "result": "supported"},
    {"idx": 2, "result": "unsupported"},
    {"idx": 3, "result": "unknown"}
]
```

### 4.6 步骤五：统计计算

**核心代码**: `utils/stat.py`

#### 4.6.1 计算指标

1. **总引用数** (total_citations)
   ```python
   total_citations = 已验证的非unknown引用数
   ```

2. **有效引用数** (total_valid_citations)
   ```python
   total_valid_citations = result == "supported" 的引用数
   ```

3. **引用准确率** (valid_rate)
   ```python
   valid_rate = total_valid_citations / total_citations
   ```

4. **平均每任务引用数**
   ```python
   avg_citations_per_task = total_citations / total_tasks
   avg_valid_citations_per_task = total_valid_citations / total_tasks
   ```

### 4.7 FACT 输出结果

**结果文件**: `results/fact/<model_name>/fact_result.txt`

```
total_citations: 45.3
total_valid_citations: 38.7
valid_rate: 0.854
```

---

## 五、技术实现细节

### 5.1 使用的LLM模型

| 评估任务 | 模型 |
|----------|------|
| RACE评估（报告质量） | Gemini-2.5-Pro |
| FACT评估（引用验证） | Gemini-2.5-Flash |
| 文章清洗 | Gemini-2.5-Pro |
| 标准生成 | Gemini-2.5-Pro |

### 5.2 API配置

```python
# utils/api.py
API_KEY = os.environ.get("GEMINI_API_KEY", "")
READ_API_KEY = os.environ.get("JINA_API_KEY", "")

FACT_Model = "gemini-2.5-flash-preview-05-20"
Model = "gemini-2.5-pro-preview-06-05"
```

### 5.3 并行处理

- **最大工作线程**: 默认10个
- **重试机制**: 最多重试10次，使用指数退避（1.5^retry_count）
- **多进程支持**: 支持multiprocessing进行并行处理

### 5.4 JSON解析与提取

```python
# utils/json_extractor.py
def extract_json_from_markdown(text):
    # 从LLM响应中提取JSON
    # 支持```json代码块格式
    # 支持<json_output>标签格式
```

---

## 六、评估指标汇总

### 6.1 RACE 评估指标

| 指标 | 计算方式 | 范围 | 含义 |
|------|----------|------|------|
| Comprehensiveness | 归一化加权平均 | 0-1 | 信息覆盖的完整性 |
| Insight | 归一化加权平均 | 0-1 | 分析深度与原创性 |
| Instruction Following | 归一化加权平均 | 0-1 | 任务执行准确度 |
| Readability | 归一化加权平均 | 0-1 | 文章可读性 |
| Overall Score | 四个维度的加权和 | 0-1 | 综合评分 |

### 6.2 FACT 评估指标

| 指标 | 计算方式 | 含义 |
|------|----------|------|
| Citation Accuracy | supported / (supported + unsupported) | 引用准确率 |
| Effective Citations | supported引用数 / 任务数 | 每任务有效引用数 |

---

## 七、评估流程执行命令

### 7.1 完整评估流程

```bash
# 1. 设置API密钥
export GEMINI_API_KEY="your_gemini_api_key"
export JINA_API_KEY="your_jina_api_key"

# 2. 准备模型输出
# 将模型输出保存到 data/test_data/raw_data/<model_name>.jsonl

# 3. 配置要评估的模型
# 编辑 run_benchmark.sh:
TARGET_MODELS=("your-model-name")

# 4. 运行评估
bash run_benchmark.sh
```

### 7.2 单独运行RACE评估

```bash
python -u deepresearch_bench_race.py "model-name" \
    --raw_data_dir data/test_data/raw_data \
    --max_workers 10 \
    --query_file data/prompt_data/query.jsonl \
    --output_dir results/race/model-name
```

### 7.3 单独运行FACT评估

```bash
# 步骤1: 提取引用
python -u -m utils.extract \
    --raw_data_path data/test_data/raw_data/model-name.jsonl \
    --output_path results/fact/model-name/extracted.jsonl \
    --query_data_path data/prompt_data/query.jsonl

# 步骤2: 去重
python -u -m utils.deduplicate \
    --raw_data_path results/fact/model-name/extracted.jsonl \
    --output_path results/fact/model-name/deduplicated.jsonl \
    --query_data_path data/prompt_data/query.jsonl

# 步骤3: 抓取网页
python -u -m utils.scrape \
    --raw_data_path results/fact/model-name/deduplicated.jsonl \
    --output_path results/fact/model-name/scraped.jsonl

# 步骤4: 验证
python -u -m utils.validate \
    --raw_data_path results/fact/model-name/scraped.jsonl \
    --output_path results/fact/model-name/validated.jsonl \
    --query_data_path data/prompt_data/query.jsonl

# 步骤5: 统计
python -u -m utils.stat \
    --input_path results/fact/model-name/validated.jsonl \
    --output_path results/fact/model-name/fact_result.txt
```

---

## 八、项目目录结构

```
deep_research_bench/
├── data/
│   ├── criteria_data/
│   │   └── criteria.jsonl          # 动态生成的评估标准
│   ├── prompt_data/
│   │   └── query.jsonl             # 100个基准查询任务
│   └── test_data/
│       ├── cleaned_data/           # 清洗后的文章
│       │   └── reference.jsonl     # 参考文章
│       └── raw_data/               # 原始模型输出
│
├── prompt/
│   ├── clean_prompt.py             # 文章清洗提示词
│   ├── score_prompt_en.py          # 英文评分提示词
│   ├── score_prompt_zh.py          # 中文评分提示词
│   ├── criteria_prompt_en.py       # 英文标准生成提示词
│   └── criteria_prompt_zh.py       # 中文标准生成提示词
│
├── utils/
│   ├── api.py                      # API客户端（Gemini + Jina）
│   ├── clean_article.py            # 文章清洗工具
│   ├── generate_criteria.py        # 评估标准生成工具
│   ├── score_calculator.py         # 分数计算工具
│   ├── extract.py                  # 引用提取工具
│   ├── deduplicate.py              # 去重工具
│   ├── scrape.py                   # 网页抓取工具
│   ├── validate.py                 # 验证工具
│   ├── stat.py                     # 统计工具
│   ├── io_utils.py                 # IO工具函数
│   └── json_extractor.py           # JSON解析工具
│
├── results/
│   ├── race/<model_name>/          # RACE评估结果
│   │   ├── raw_results.jsonl
│   │   └── race_result.txt
│   └── fact/<model_name>/          # FACT评估结果
│       ├── extracted.jsonl
│       ├── deduplicated.jsonl
│       ├── scraped.jsonl
│       ├── validated.jsonl
│       └── fact_result.txt
│
├── deepresearch_bench_race.py      # RACE评估主脚本
├── run_benchmark.sh                # 评估执行脚本
├── setup.py                        # 安装配置
├── requirements.txt                # 依赖列表
└── README.md                       # 项目说明
```

---

## 九、评估方案的创新点

### 9.1 RACE 的创新

1. **动态评估标准**: 不使用固定标准，而是根据每个任务的特点生成针对性的评估标准
2. **多次采样平均**: 权重生成采样5次取平均，确保评估稳定性
3. **配对比较评估**: 通过与参考文章对比，提供更具区分度的评估
4. **四维度综合评估**: 全面覆盖报告质量的各个方面

### 9.2 FACT 的创新

1. **端到端引用验证**: 从提取到验证的完整流程
2. **多格式引用支持**: 支持多种常见的引用格式
3. **智能去重**: 使用LLM判断引用的语义重复
4. **网页内容验证**: 实际抓取网页并验证事实准确性

---

## 十、相关资源链接

- **论文**: https://arxiv.org/abs/2506.11763
- **排行榜**: https://huggingface.co/spaces/muset-ai/DeepResearch-Bench-Leaderboard
- **数据集**: https://huggingface.co/datasets/muset-ai/DeepResearch-Bench-Dataset
- **官方网站**: https://deepresearch-bench.github.io/
- **GitHub仓库**: https://github.com/Ayanami0730/deep_research_bench

---

## 十一、总结

DeepResearch Bench 提供了一套全面、系统的深度研究代理评估方案：

1. **RACE评估**侧重于评估报告的**生成质量**，通过动态生成的评估标准和配对比较方法，从全面性、洞察力、指令遵循、可读性四个维度进行综合评估。

2. **FACT评估**侧重于评估**引用的可靠性**，通过引用提取、去重、网页抓取、验证检查的完整流程，量化模型生成内容的事实准确性。

两种评估方法互补结合，能够全面评估深度研究代理的研究能力和信息检索能力，为深度研究代理的开发和优化提供有价值的反馈。

---

**报告生成时间**: 2025年12月30日

**分析基于**: DeepResearch Bench GitHub仓库 (https://github.com/Ayanami0730/deep_research_bench)
