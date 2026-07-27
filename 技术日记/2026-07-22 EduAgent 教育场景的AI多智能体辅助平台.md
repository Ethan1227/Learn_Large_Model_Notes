
## 第一章 项目简介

一、学习要求：
1、围绕主线-不要横向发散态度
2、理解不了的技术细节不要纠结，只要知道输入是什么、输出是什么、参数是什么就可以

二、项目背景
业务痛点：
1、老师答疑精力有限，会遇到很多重复问题

可以进行对比学习

### 1.2 什么是Agent

直接调用一次大模型时，流程是这样的：
大模型——>用户问题——>回答

对比而言：

Agent(智能体)，是一个**以大模型为「大脑」、能够感知输入、自主决策、并采取行动来完成目标的系统**，通常具备能力：
* 感知(Perceive)：接收用户输入和上下文；
* 记忆(Memory)：记住之前的对话或中间结果；
* 决策(Decide)：根据当前情况判断下一步该做什么(要不要查知识库？要不要联网？该走哪条分支？);
* 行动（Act)：调用工具、检索知识、生成内容；
* 可循环/可中断：可以反复执行直到完成，也可以在中途停下来等人介入。
用一句话概括：**普通大模型调用是「一问一答」，Agent是「一套会思考、会用工具、有状态的工作流程」**。

#### 1.2.2 Agent几种形态
Agent的几种长相:
形态一：单次调用
形态二：固定工作流写死
形态三：单Agent
形态四：多Agent协作

图示：
```
形态一：单次调用            用户 ──► LLM ──► 回答
（不算 Agent）

形态二：固定工作流          用户 ──► 步骤A ──► 步骤B(含LLM) ──► 步骤C ──► 结果
（流程写死，LLM 嵌在某些步骤里）

形态三：单 Agent            用户 ──► ┌─► LLM 决策 ─► 调用工具 ─┐
（LLM 自主决定调哪些工具，          │                       │
  循环到任务完成）                 └──────── 循环 ◄─────────┘

形态四：多 Agent 协作        用户 ──► 编排者 ──┬─► Agent1
（多个专精 Agent，                          ├─► Agent2
  由编排者统一调度）                         └─► Agent3

```

**企业开发原则：只要能解决问题，越简单越好**
实际企业中，形态二和形态三的使用相比，形态二更多；但也可以结合。形态二稳定性最好，因此企业多用。

**EduAgent 主要是形态二和形态四的结合**：每个 Agent 内部是一套用 LangGraph 显式画出来的、带分支和条件判断的「受控工作流」；四个 Agent 之上再由 Orchestrator 做多 Agent 编排。我们刻意选择「受控」而非「完全自主」，因为在教育这种对准确性要求高的业务里，**流程可控、行为可预测**比「让模型自由发挥」更重要。


#### 1.2.5 Orchstrator 编排者

1. **意图识别 +单Agent路由**
2. **多Agent串联（Pipeline）**

### 章节总结
多 Agent 系统的核心心智模型：

- **Agent 的本质**：以大模型为大脑、能感知、决策、行动、且有状态的系统，区别于「一问一答」的单次调用。
- **Agent 的形态**：从单次调用，到固定工作流，到单 Agent 自主决策，再到多 Agent 协作；EduAgent 采用「受控工作流 + 多 Agent 编排」的组合，强调可控可预测。
- **为何用 LangGraph**：链只能直线走，而真实 Agent 需要分支、并行、中断、持久化，这些都要靠「图」来表达；图的四要素是 State、Node、Edge、Checkpointer。
- **Orchestrator** 负责意图识别与路由；项目的各种强制约束，本质都是帮你提前规避的坑。

项目实操介绍
![[Pasted image 20260722103351.png]]

## 第二章 工具介绍

### 2.1 Python异步编程

学习目标：
- 理解同步与异步的区别，知道为什么 I/O 密集型场景要用异步
- 掌握协程、`async` / `await` 和 `asyncio.run` 的基本用法
- 掌握用 `asyncio.gather` 实现并发，把多个等待叠在一起
- 掌握用 `run_in_executor` 在异步代码里安全地跑同步阻塞函数
- 掌握后台任务 `create_task`，并避开「任务被垃圾回收」的坑
- 了解异步上下文管理器 `@asynccontextmanager`
- 知道以上每种写法在 EduAgent 里分别用在哪

>**本节的所有代码都可以独立运行**。建议你新建一个 `demo.py`，把每段代码粘进去 `python demo.py` 跑一遍，亲眼看到效果。本节不依赖 EduAgent 项目，只讲透异步这一件事。

EduAgent 后端做的事情，绝大多数是「**发起一个请求，然后等着对方回应**」：
- 调用 DeepSeek 大模型 API，等它把答案算出来（几秒甚至十几秒）；
- 查询 PostgreSQL 数据库，等它返回结果；
- 检索 Milvus 向量库，等它返回相似文档。
这类操作的特点是：**CPU 几乎不干活，时间都花在「等」上面**。我们称之为 **I/O 密集型**任务。
如果用传统的**同步**写法，程序会「一件事等完再做下一件」。我们用 `time.sleep` 模拟「等待一次网络请求」，看看同步版本的耗时：
```
import time

def fetch(name, seconds):
    print(f"开始 {name}")
    time.sleep(seconds)          # 模拟一次耗时的网络请求
    print(f"完成 {name}")

start = time.time()
fetch("请求A", 2)
fetch("请求B", 2)
fetch("请求C", 2)
print(f"总耗时：{time.time() - start:.1f} 秒")

```

## 2.1.2 协程、async / await 与 asyncio.run[¶](#212-async-await-asynciorun "Permanent link")

异步编程的三个最基础概念：

- **协程函数**：用 `async def` 定义的函数。调用它**不会立刻执行**，而是返回一个「协程对象」（可以理解为「一个待办任务」）。
- **`await`**：用来「等待一个协程跑完并拿到它的结果」。只能写在 `async def` 函数内部。
- **`asyncio.run(...)`**：异步世界的「总开关 / 入口」，负责启动事件循环并运行最外层的协程。

## 2.1.3 用 asyncio.gather 实现并发[¶](#213-asynciogather "Permanent link")

`asyncio.gather` 能把多个协程**同时启动、一起等待**，这是异步最常用、最能体现价值的能力。把 2.1.1 的例子改成异步并发版：

```
import asyncio
import time

async def fetch(name, seconds):
    print(f"开始 {name}")
    await asyncio.sleep(seconds)     # 注意：换成异步 sleep
    print(f"完成 {name}")
    return f"{name} 的结果"

async def main():
    start = time.time()
    results = await asyncio.gather(   # 三个任务同时开始，一起等
        fetch("请求A", 2),
        fetch("请求B", 2),
        fetch("请求C", 2),
    )
    print("所有结果：", results)
    print(f"总耗时：{time.time() - start:.1f} 秒")

asyncio.run(main())

```

问题：
怎么将一个协程——长时间运行的程序，丢到后台处理。

三步曲

强引用相关
做完任务再释放掉

2.1.5 后台任务与【消失的任务】陷阱
```
import asyncio  
  
# 模块级集合：持有所有后台任务的强引用，防止被 GC 提前回收  
_background_tasks: set[asyncio.Task] = set()  
  
async def grade_exam(exam_id):  
    print(f"开始批改试卷 {exam_id}……")  
    await asyncio.sleep(3)               # 模拟耗时的批改过程  
    print(f"试卷 {exam_id} 批改完成")  
  
async def submit():  
    task = asyncio.create_task(grade_exam("EX-001"))  # 丢到后台  
    _background_tasks.add(task)                         # 关键①：强引用，防 GC    task.add_done_callback(_background_tasks.discard)   # 关键②：跑完自动移除  
    print("接口立即返回：已收到，正在后台批改")  
  
async def main():  
    await submit()  
    await asyncio.sleep(3)    # 模拟服务持续运行，给后台任务跑完的时间  
    print("当前后台任务数：", len(_background_tasks))  
  
asyncio.run(main())
```

## 2.1.6 异步上下文管理器：@asynccontextmanager[¶](#216-asynccontextmanager "Permanent link")

普通的 `with` 语句用来「进入时做点准备、退出时做点清理」（比如开文件、关文件）。异步世界里对应的是 `async with`，而创建它最方便的方式是 `@asynccontextmanager` 装饰器：

```
import asyncio
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan():
    print("【启动】加载模型 / 建立数据库连接")
    yield                              # yield 之前 = 启动逻辑；之后 = 关闭逻辑
    print("【关闭】释放资源 / 清理缓存")

async def main():
    async with lifespan():
        print("应用运行中，处理请求……")

asyncio.run(main())

```

输出：

```
【启动】加载模型 / 建立数据库连接
应用运行中，处理请求……
【关闭】释放资源 / 清理缓存
```

理解的关键就一句话：**`yield` 上面的代码在「进入」时执行，下面的代码在「退出」时执行**。

> **EduAgent 里的真实应用**：`main.py` 用 `@asynccontextmanager` 写了一个 `lifespan` 函数，挂到 FastAPI 应用上。`yield` 之前负责「应用启动时」的工作——自动执行数据库迁移、并行预热三个本地模型；`yield` 之后负责「应用关闭时」的清理——清空大模型实例缓存。我们会在第八章详细实现它。


## 2.2.3 Field：给字段加「说明书」[¶](#223-field "Permanent link")

光有类型还不够。很多时候我们想给字段补充更多信息：它是必填的还是可选的？默认值是什么？这个字段是什么含义？这些都通过 `Field` 来表达。
```
from pydantic import BaseModel, Field

class UserProfile(BaseModel):
    name:  str = Field(description="用户姓名")            # 必填：没有默认值
    phone: str = Field(default="", description="手机号")  # 可选：有默认值 ""
    age:   int = Field(default=18, description="年龄")    # 可选：默认 18

```

几个要点：

- **必填 vs 可选**：`Field` 里**没写 `default` 的字段就是必填**（创建实例时必须提供，否则报错）；写了 `default` 的就是可选的。
- **`description`**：对字段含义的文字说明。**请记住这个参数——下一节你会看到它有多重要。**

### 一个常见坑：列表 / 字典的默认值要用 default_factory[¶](#default_factory "Permanent link")

如果一个字段的默认值是「空列表」或「空字典」这类**可变对象**，**不要**写 `default=[]`，而要写 `default_factory=list`：
```
from pydantic import BaseModel, Field

class Article(BaseModel):
    title: str  = Field(description="标题")
    tags:  list[str] = Field(default_factory=list, description="标签列表")  # 正确写法

a = Article(title="Python 入门")
print(a.tags)    # []  —— 默认是一个空列表

```

## 2.2.4 重点：description 为什么是「大模型结构化输出」的关键[¶](#224-description "Permanent link")

这是本节最该理解的一点，它直接关系到后面好几个 Agent 的实现原理。

我们后面会用到 LangChain 的一个能力：**让大模型不要返回一段自由文本，而是严格按照一个 Pydantic 模型的结构来填空**（对应代码 `llm.with_structured_output(你的模型)`，第 2.3 节会讲）。

那么大模型怎么知道每个字段该填什么？**答案就是：它会读取你这个 Pydantic 模型的「字段名 + 类型 + `description`」，把它们当成填空指令。** 换句话说：

> **你给字段写的 `description`，就是你对大模型下达的精确指令。** `description` 写得越清楚，大模型填得越准。

来看 EduAgent 简历审查里真实的一个模型（节选）：

```
from pydantic import BaseModel, Field

class EducationItem(BaseModel):
    """单条教育经历"""
    school:   str = Field(description="学校名称")
    major:    str = Field(description="专业名称")
    degree:   str = Field(description="学历：本科/专科/硕士等")
    duration: str = Field(description="在校时间，如 2020.09 - 2024.06")
    gpa:      str = Field(default="", description="GPA 或成绩（可选）")

```

当我们把一份简历文本和这个模型一起交给大模型时，大模型读到：

- `school`（字符串，「学校名称」）→ 它就去简历里找学校名填进来；
- `degree`（字符串，「学历：本科/专科/硕士等」）→ `description` 里给的例子帮它规范了输出格式；
- `duration`（「在校时间，如 2020.09 - 2024.06」）→ 连日期格式都被这句话约束住了。

所以**写 Pydantic 模型 = 设计大模型的输出格式 = 写提示词的一部分**。这就是为什么本项目里几乎每个字段都认真写了 `description`。等你到第四章（简历 Agent）和第五章（问答 Agent）就会反复用到这个套路。

## 2.2.5 组合复杂结构：嵌套模型与列表

```
from pydantic import BaseModel, Field

class EducationItem(BaseModel):
    school: str = Field(description="学校名称")
    major:  str = Field(description="专业名称")

class Resume(BaseModel):
    name:      str                = Field(description="姓名")
    education: list[EducationItem] = Field(default_factory=list)  # 教育经历列表

# 创建时，嵌套部分可以直接用字典，Pydantic 会自动转成对应的子模型
resume = Resume(
    name="小明",
    education=[
        {"school": "清华大学", "major": "计算机"},
        {"school": "北京大学", "major": "软件工程"},
    ],
)

print(resume.name)                    # 小明
print(resume.education[0].school)     # 清华大学  ← 注意：已经是 EducationItem 对象了
print(type(resume.education[0]))      # <class '__main__.EducationItem'>

```

* 传进去的是普通字典，但 Pydantic **自动把它转成了 `EducationItem` 对象**
