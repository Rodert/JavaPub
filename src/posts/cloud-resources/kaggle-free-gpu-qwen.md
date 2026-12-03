---
title: "Kaggle 免费 GPU：申请约 30GB 总显存，部署千问 Qwen3.8 27B 完整教程"
icon: lightbulb
date: 2026-12-03
category:
  - 云资源
tag:
  - Kaggle
  - 免费 GPU
  - Qwen
  - llama.cpp
  - 大模型部署
cover: ./assets/kaggle-free-gpu-cover.png
---

## 视频教程

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9;">
  <iframe
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    src="https://www.youtube.com/embed/p4J8rEOBcWQ?si=03cdW5nC8TKxI_4H"
    title="Kaggle 免费 GPU 与双 T4 部署大模型完整实操教程"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen
  ></iframe>
</div>

[在 YouTube 观看完整实操视频](https://youtu.be/p4J8rEOBcWQ?si=03cdW5nC8TKxI_4H)

![Kaggle 免费 GPU 实操教程封面](./assets/kaggle-free-gpu-cover.png)

电脑没有独立显卡，也可以借助 Kaggle 的免费 GPU 额度体验大模型部署。本篇整理了从账号注册、双 T4 配置，到编译 llama.cpp、下载 GGUF 模型、启动服务和调用 API 的完整流程。

> 本文约 30GB 显存指双 T4 环境的合计可用显存，并非单张显卡拥有 30GB 显存。GPU 使用可能需要手机验证，并受账号额度和平台资源供应限制；硬件、模型和界面以实际环境为准。封面中的“无门槛”是视频宣传用语，操作条件见下文。

建议结合视频与本文操作。代码在 Kaggle Notebook 中执行，文中的 `127.0.0.1` 指该 Notebook 所在的云端环境。

## 一、Kaggle 平台介绍

Kaggle 是 Google 旗下的数据科学与机器学习平台，为开发者提供免费的云端计算资源，支持 GPU 加速、Python 开发、机器学习、大语言模型推理等多种应用场景。

即使你的电脑没有独立显卡，也可以通过浏览器使用云端 GPU，运行开源大语言模型。

### 基础硬件配置

| 配置项目 | 参数 |
|---|---|
| GPU | NVIDIA Tesla T4 × 2 |
| 标称总显存 | 32GB |
| 典型可用总显存 | 约30GB |
| CPU | 4核 |
| 系统内存 | 约29GB |
| 操作系统 | Linux |
| CUDA 加速 | 支持 |
| 后台计算任务 | 支持 |
| 使用费用 | 免费额度内无需付费 |

具体硬件配置、资源额度及可用情况以平台实际分配为准。

本篇教程将使用双 T4 显卡，通过 llama.cpp 部署千问 Qwen3.8 27B 量化大语言模型，并通过兼容 OpenAI 的 API 接口进行调用。

## 二、注册 Kaggle 账号

官方网站：

https://www.kaggle.com/

打开 Kaggle 官网，点击右上角的 Register 注册账号。

可以通过 Google 账号或者电子邮箱进行注册。

注册完成后，进入账号设置页面：

https://www.kaggle.com/settings

找到手机号码验证（Phone Verification）相关选项，按照页面提示完成认证。

如果没有完成账号认证，GPU 加速器或者 Internet 网络访问选项可能无法使用。

## 三、创建 Notebook 并配置 GPU

登录 Kaggle 后，点击 Create，选择 New Notebook。

也可以直接访问：

https://www.kaggle.com/code

进入 Notebook 后，找到 Settings 或 Session options 设置。

需要重点配置以下几个选项：

| 配置项 | 配置值 | 说明 |
|---|---|---|
| Accelerator | GPU T4 x2 | 使用双 T4 显卡 |
| Internet | On | 开启互联网访问 |
| Language | Python | 使用 Python 开发环境 |
| Persistence | 按需配置 | 文件及会话持久化设置 |

其中，GPU 和 Internet 是本篇教程最重要的两个配置。

后续需要从 GitHub 下载 llama.cpp，并从 Hugging Face 下载大语言模型，因此必须开启 Internet。

配置完成后，启动 Notebook 会话。

点击 `+ Code` 可以创建新的代码单元格。

**注意：以下命令均在 Kaggle Notebook 中执行。单行 Shell 命令保留开头的 `!`；多行 Shell 代码块以 `%%bash` 开头，粘贴到单元格后从第一行执行，不要再给每行添加 `!`。Python 代码块则直接粘贴到 Python 单元格中。

## 四、查看服务器硬件配置

### 4.1 查看 CPU 信息

```bash
!lscpu
```

可以查看 CPU 型号、核心数量、处理器架构等信息。

### 4.2 查看系统内存

```bash
!free -h
```

其中：

- total：总内存
- used：已使用内存
- free：空闲内存
- available：当前可用内存

### 4.3 查看磁盘空间

```bash
!df -h
```

单独查看临时目录与工作目录的磁盘空间：

```bash
!df -h /tmp /kaggle/working
```

下载大语言模型之前，建议先确认磁盘剩余空间是否充足。

### 4.4 查看 NVIDIA 显卡信息

```bash
!nvidia-smi
```

该命令可以查看：

- GPU 型号
- GPU 数量
- 显存总量
- 显存使用情况
- GPU 使用率
- NVIDIA 驱动版本
- 驱动支持的 CUDA 版本

### 4.5 查看 GPU 精简信息

```bash
!nvidia-smi --query-gpu=index,name,memory.total,memory.used,utilization.gpu --format=csv
```

该命令只输出显卡的核心信息，方便快速查看两张显卡的运行状态。

### 4.6 查看 CUDA 编译工具版本

```bash
!nvcc --version
```

如果能够正常输出版本信息，说明当前环境已经安装了 CUDA 编译工具。

需要注意，`nvidia-smi` 显示的 CUDA 版本与 `nvcc` 显示的工具链版本不一定完全一致。

### 4.7 一键查看全部硬件信息（可选）

如果不想逐条执行，也可以新建一个 Code 单元格，执行以下代码：

```bash
%%bash

echo "========== CPU =========="
lscpu | head -20

echo "========== 系统内存 =========="
free -h

echo "========== 磁盘空间 =========="
df -h /tmp /kaggle/working

echo "========== GPU =========="
nvidia-smi

echo "========== CUDA =========="
nvcc --version
```

## 五、安装 llama.cpp 大模型推理框架

llama.cpp 是一个开源的大语言模型推理框架，支持 CPU、NVIDIA GPU、Apple Silicon 等多种硬件平台，同时支持 GGUF 量化模型和多 GPU 推理。

GitHub 项目地址：

https://github.com/ggml-org/llama.cpp

本篇教程使用 llama.cpp 将模型分配到两张 Tesla T4 显卡上运行。

### 5.1 下载 llama.cpp

```bash
!git clone --depth 1 https://github.com/ggml-org/llama.cpp /tmp/llama.cpp
```

参数说明：

| 参数 | 说明 |
|---|---|
| git clone | 克隆 Git 仓库 |
| --depth 1 | 仅下载最新一层提交历史 |
| /tmp/llama.cpp | 项目存放目录 |

### 5.2 编译安装 llama.cpp

新建一个 Code 单元格，执行：

```bash
%%bash
set -e

cd /tmp/llama.cpp

cmake -B build \
    -DGGML_CUDA=ON \
    -DCMAKE_CUDA_ARCHITECTURES=75 \
    -DCMAKE_BUILD_TYPE=Release

cmake --build build \
    --config Release \
    -j4 \
    --target llama-cli llama-server
```

参数说明：

| 参数 | 说明 |
|---|---|
| GGML_CUDA=ON | 开启 CUDA GPU 加速 |
| CMAKE_CUDA_ARCHITECTURES=75 | 针对 Tesla T4 显卡架构编译 |
| CMAKE_BUILD_TYPE=Release | 使用 Release 优化模式 |
| -j4 | 使用4个并行编译任务 |
| llama-cli | 命令行模型推理工具 |
| llama-server | 大模型 API 服务程序 |

编译过程需要消耗一定的时间，请以 Notebook 中实际输出的编译日志为准。

### 5.3 一键下载并编译（可选）

如果尚未执行前面的安装步骤，可以直接使用以下脚本完成下载和编译。

```bash
%%bash
set -e

if [ ! -d /tmp/llama.cpp/.git ]; then
    git clone --depth 1 \
        https://github.com/ggml-org/llama.cpp \
        /tmp/llama.cpp
fi

cd /tmp/llama.cpp

cmake -B build \
    -DGGML_CUDA=ON \
    -DCMAKE_CUDA_ARCHITECTURES=75 \
    -DCMAKE_BUILD_TYPE=Release

cmake --build build \
    --config Release \
    -j4 \
    --target llama-cli llama-server

echo "========== 编译完成 =========="

ls -lh build/bin/llama-cli
ls -lh build/bin/llama-server

./build/bin/llama-cli --version
./build/bin/llama-cli --list-devices
```

### 5.4 检查安装是否成功

查看编译生成的文件：

```bash
!ls -lh /tmp/llama.cpp/build/bin/
```

查看 llama.cpp 版本：

```bash
!/tmp/llama.cpp/build/bin/llama-cli --version
```

查看 llama.cpp 能够识别的 GPU：

```bash
!/tmp/llama.cpp/build/bin/llama-cli --list-devices
```

正常情况下，双 T4 环境应该能够识别到两个 CUDA 设备。

如果没有识别到 GPU，需要检查 Notebook 的 GPU 配置以及编译过程中是否正确开启了 CUDA 支持。

## 六、下载千问 Qwen3.8 27B 大语言模型

本篇教程使用 Unsloth 提供的 GGUF 量化模型。

模型仓库：

https://huggingface.co/unsloth/Qwen3.8-27B-GGUF

本次使用的模型文件：

```text
Qwen3.8-27B-UD-Q4_K_XL.gguf
```

模型文件大小约为 17.6GB，具体以仓库实际显示为准。

### 6.1 为什么选择量化模型？

270亿参数的大语言模型，如果使用 BF16 原始精度，仅模型权重理论上就需要约54GB的存储空间，还没有计算推理过程中的额外显存开销。

通过模型量化，可以显著降低模型的体积以及运行时的显存需求。

| 模型精度 | 27B 模型理论权重大小 |
|---|---:|
| FP32 | 108GB |
| FP16 / BF16 | 54GB |
| INT8 | 27GB |
| INT4 | 13.5GB |

以上是按照参数数量计算的理论值，实际 GGUF 文件还包含不同精度的权重、量化数据和元数据，因此文件大小会有所不同。

本次选择 Q4 量化版本，在模型质量与显存消耗之间取得平衡。

### 6.2 创建模型存储目录

```bash
!mkdir -p /tmp/models
```

### 6.3 下载 GGUF 模型

```bash
!wget -c https://huggingface.co/unsloth/Qwen3.8-27B-GGUF/resolve/main/Qwen3.8-27B-UD-Q4_K_XL.gguf -O /tmp/models/Qwen3.8-27B-UD-Q4_K_XL.gguf
```

其中 `-c` 参数表示支持断点续传。

如果下载过程中发生网络中断，可以重新执行上述命令。

### 6.4 检查模型文件

```bash
!ls -lh /tmp/models/
```

查看模型目录占用的磁盘空间：

```bash
!du -sh /tmp/models/
```

本篇教程只演示纯文本大语言模型推理，不需要额外下载用于视觉输入的 mmproj 文件。

## 七、启动大语言模型

llama.cpp 提供了两种常见的使用方式：

| 工具 | 说明 |
|---|---|
| llama-cli | 直接通过命令行运行模型 |
| llama-server | 启动兼容 OpenAI 的 HTTP API 服务 |

本篇教程主要使用 llama-server，这样可以通过 curl、Python 或其他兼容 OpenAI API 的程序调用模型。

### 7.1 通过命令行测试模型（可选）

```bash
!/tmp/llama.cpp/build/bin/llama-cli \
    -m /tmp/models/Qwen3.8-27B-UD-Q4_K_XL.gguf \
    -ngl 99 \
    --split-mode layer \
    --tensor-split 1,1 \
    -c 4096 \
    -p "请介绍一下你自己" \
    -n 512 \
    --single-turn
```

等待命令执行结束后，再继续启动 API 服务，避免两个模型进程同时占用显存。

### 7.2 在后台启动 llama-server

新建一个 Python Code 单元格，执行以下代码：

```python
import subprocess

# 模型文件地址
model_path = "/tmp/models/Qwen3.8-27B-UD-Q4_K_XL.gguf"

# llama-server 程序地址
server_path = "/tmp/llama.cpp/build/bin/llama-server"

# 日志文件
log_path = "/tmp/llama-server.log"

# 启动参数
command = [
    server_path,
    "-m", model_path,
    "--host", "127.0.0.1",
    "--port", "8080",
    "-ngl", "99",
    "--split-mode", "layer",
    "--tensor-split", "1,1",
    "-c", "8192",
    "--parallel", "1",
    "--jinja"
]

# 启动后台进程
with open(log_path, "w") as log:
    server = subprocess.Popen(
        command,
        stdout=log,
        stderr=subprocess.STDOUT
    )

print("模型服务正在启动")
print(f"进程 PID：{server.pid}")
print(f"日志地址：{log_path}")
print("API 地址：http://127.0.0.1:8080/v1")
```

启动参数说明：

| 参数 | 说明 |
|---|---|
| -m | 指定模型文件路径 |
| --host | 服务监听地址 |
| --port | 服务端口 |
| -ngl 99 | 尽可能将模型层加载到 GPU |
| --split-mode layer | 按模型层分配到不同 GPU |
| --tensor-split 1,1 | 两张显卡采用相同的分配权重 |
| -c 8192 | 上下文长度 |
| --parallel 1 | 单路并发推理 |
| --jinja | 使用模型聊天模板 |

注意：两张显卡的显存不会自动合并成单张显卡，llama.cpp 会通过多 GPU 分层加载实现协同推理。

### 7.3 查看模型启动日志

```bash
!tail -n 50 /tmp/llama-server.log
```

如果模型尚未加载完成，可以间隔一段时间重新执行该命令。

### 7.4 检查模型服务状态

```bash
!curl http://127.0.0.1:8080/health
```

正常情况下，模型加载完成后会返回：

```json
{"status":"ok"}
```

如果提示模型正在加载，需要等待加载完成。

### 7.5 查询模型列表

```bash
!curl http://127.0.0.1:8080/v1/models
```

如果能够正常返回模型列表，说明 API 服务已经可以使用。

### 7.6 查看 GPU 显存使用情况

```bash
!nvidia-smi
```

或者使用精简命令：

```bash
!nvidia-smi --query-gpu=index,name,memory.total,memory.used,utilization.gpu --format=csv
```

通过显存占用情况，可以判断模型是否已经加载到了两张 GPU 上。

## 八、通过 API 调用大语言模型

llama-server 提供兼容 OpenAI 的 API 接口。

基础地址：

```text
http://127.0.0.1:8080/v1
```

对话接口：

```text
POST /v1/chat/completions
```

以下命令中的 `model` 为模型文件名。如果实际服务返回的模型 ID 不同，请以 `/v1/models` 返回的 ID 为准。

### 8.1 普通对话：关闭深度思考

```bash
%%bash

curl http://127.0.0.1:8080/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "Qwen3.8-27B-UD-Q4_K_XL.gguf",
        "messages": [
            {
                "role": "user",
                "content": "请介绍一下你自己，以及什么是人工智能。"
            }
        ],
        "max_tokens": 1024,
        "temperature": 0.7,
        "stream": false,
        "chat_template_kwargs": {
            "enable_thinking": false
        }
    }'
```

其中：

```json
"enable_thinking": false
```

表示请求关闭深度思考模式，具体效果取决于模型聊天模板。

### 8.2 开启深度思考

```bash
%%bash

curl http://127.0.0.1:8080/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "Qwen3.8-27B-UD-Q4_K_XL.gguf",
        "messages": [
            {
                "role": "user",
                "content": "有12个外观完全一样的球，其中一个重量异常，不知道它偏重还是偏轻。如何使用天平称量3次找出这个球？"
            }
        ],
        "max_tokens": 4096,
        "temperature": 0.6,
        "stream": false,
        "chat_template_kwargs": {
            "enable_thinking": true
        }
    }'
```

其中：

```json
"enable_thinking": true
```

表示请求开启深度思考模式。

对于复杂数学、逻辑推理以及编程问题，可以尝试开启该模式。

### 8.3 流式输出

如果希望模型像 ChatGPT 一样，边生成边输出，可以使用流式响应。

```bash
%%bash

curl -N http://127.0.0.1:8080/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "Qwen3.8-27B-UD-Q4_K_XL.gguf",
        "messages": [
            {
                "role": "user",
                "content": "人工智能在2050年可能会发展成什么样子？"
            }
        ],
        "max_tokens": 2048,
        "temperature": 0.7,
        "stream": true,
        "chat_template_kwargs": {
            "enable_thinking": false
        }
    }'
```

### 8.4 非流式输出

如果希望模型生成结束后，一次性返回完整结果，只需要将：

```json
"stream": true
```

修改为：

```json
"stream": false
```

参数对照：

| 参数 | 作用 |
|---|---|
| stream: true | 流式返回 |
| stream: false | 一次性返回完整结果 |
| enable_thinking: true | 请求开启深度思考 |
| enable_thinking: false | 请求关闭深度思考 |
| max_tokens | 最大生成 Token 数量 |
| temperature | 控制生成内容的随机程度 |

## 九、使用 Python 调用大语言模型

除了 curl，也可以通过 OpenAI 官方 Python SDK 调用本地部署的大语言模型。

### 9.1 安装 OpenAI SDK

```bash
!pip install -q openai
```

### 9.2 初始化客户端

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8080/v1",
    api_key="local"
)

# 自动获取模型 ID
model = client.models.list().data[0].id

print("当前模型：", model)
```

这里的 `local` 只是 SDK 使用的占位值，并不是购买的 API Key。

### 9.3 普通对话

```python
response = client.chat.completions.create(
    model=model,
    messages=[
        {
            "role": "user",
            "content": "请介绍一下你自己"
        }
    ],
    temperature=0.7,
    max_tokens=1024,
    stream=False,
    extra_body={
        "chat_template_kwargs": {
            "enable_thinking": False
        }
    }
)

print(response.choices[0].message.content)
```

### 9.4 开启深度思考

```python
response = client.chat.completions.create(
    model=model,
    messages=[
        {
            "role": "user",
            "content": "请详细分析人工智能未来十年的发展趋势"
        }
    ],
    temperature=0.6,
    max_tokens=4096,
    stream=False,
    extra_body={
        "chat_template_kwargs": {
            "enable_thinking": True
        }
    }
)

message = response.choices[0].message

reasoning = getattr(
    message, "reasoning_content", None
)

if reasoning:
    print("========== 模型思考过程 ==========")
    print(reasoning)

print("========== 模型回答 ==========")
print(message.content)
```

思考内容是否单独出现在 `reasoning_content` 字段中，取决于 llama.cpp 版本和模型解析方式。

### 9.5 封装通用大模型调用方法

以下代码支持自定义问题、开启关闭深度思考以及切换流式输出。

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8080/v1",
    api_key="local"
)

model = client.models.list().data[0].id


def chat(prompt, thinking=False, stream=True):

    response = client.chat.completions.create(
        model=model,
        messages=[
            {
                "role": "user",
                "content": prompt
            }
        ],
        temperature=0.7,
        max_tokens=4096,
        stream=stream,
        extra_body={
            "chat_template_kwargs": {
                "enable_thinking": thinking
            }
        }
    )

    if not stream:
        message = response.choices[0].message

        reasoning = getattr(
            message, "reasoning_content", None
        )

        if reasoning:
            print("========== 模型思考 ==========")
            print(reasoning)

        print("========== 模型回答 ==========")
        print(message.content or "")
        return message.content

    for chunk in response:

        if not chunk.choices:
            continue

        delta = chunk.choices[0].delta

        reasoning = getattr(
            delta, "reasoning_content", None
        )

        if reasoning:
            print(reasoning, end="", flush=True)

        if delta.content:
            print(delta.content, end="", flush=True)
```

普通对话：

```python
chat(
    "请介绍一下 Python 编程语言",
    thinking=False,
    stream=True
)
```

开启深度思考：

```python
chat(
    "请分析 Go 与 Java 在高并发场景下的优缺点",
    thinking=True,
    stream=True
)
```

一次性返回完整结果：

```python
chat(
    "请写一篇关于人工智能的科普文章",
    thinking=False,
    stream=False
)
```

## 十、测试大语言模型生成速度

模型成功运行后，可以进一步测试模型的实际响应速度。

以下代码已经包含客户端初始化，不依赖前面定义的 `client` 和 `model` 变量，可以在新的 Code 单元格中直接执行。

```python
import time
from openai import OpenAI

# 初始化客户端
client = OpenAI(
    base_url="http://127.0.0.1:8080/v1",
    api_key="local"
)

# 自动获取模型 ID
model = client.models.list().data[0].id

print(f"当前模型：{model}")
print("开始性能测试...\n")

# 开始计时
start = time.perf_counter()

response = client.chat.completions.create(
    model=model,
    messages=[
        {
            "role": "user",
            "content": "请写一篇500字的人工智能科普文章"
        }
    ],
    temperature=0.7,
    max_tokens=1024,
    stream=False,
    extra_body={
        "chat_template_kwargs": {
            "enable_thinking": False
        }
    }
)

# 统计耗时
elapsed = time.perf_counter() - start

# Token 数量
prompt_tokens = response.usage.prompt_tokens
completion_tokens = response.usage.completion_tokens
total_tokens = response.usage.total_tokens

# 输出模型回答
print(response.choices[0].message.content)

# 输出性能统计
print("\n========== 性能统计 ==========")

print(f"输入 Token 数量：{prompt_tokens}")
print(f"生成 Token 数量：{completion_tokens}")
print(f"总 Token 数量：{total_tokens}")
print(f"总耗时：{elapsed:.2f} 秒")

print(
    f"端到端平均生成速度："
    f"{completion_tokens / elapsed:.2f} Token/s"
)

print("==============================")
```

输出格式示例（以下为虚构的演示数据，并非实测结果）：

```text
========== 性能统计 ==========
输入 Token 数量：25
生成 Token 数量：650
总 Token 数量：675
总耗时：32.50 秒
端到端平均生成速度：20.00 Token/s
==============================
```

实际生成速度与模型量化精度、上下文长度、GPU 状态以及推理框架版本有关。

这里统计的是包含提示词处理、模型生成和请求响应等耗时的端到端平均速度，并非纯模型解码速度。

## 十一、实时监控 GPU 使用情况

在模型运行过程中，可以通过以下命令查看显存和 GPU 使用率：

```bash
!nvidia-smi
```

每秒采样一次，将结果写入 CSV，持续约 10 秒：

```bash
!timeout 10s nvidia-smi --query-gpu=index,name,memory.total,memory.used,utilization.gpu --format=csv -l 1 -f /tmp/gpu-monitor.csv
```

`timeout` 到时结束命令，通常会返回退出码 124，属于预期行为。若只想在单元格中直接查看，也可以使用：

```bash
!timeout 10s nvidia-smi -l 1
```

通过这些信息，可以观察两张显卡的资源占用情况。

## 十二、后台运行与文件保存

### 12.1 Kaggle 后台任务

Kaggle 支持独立的 Notebook 后台计算任务。

点击右上角的：

```text
Save Version → Save & Run All
```

该功能会创建一个新的独立会话，从头执行 Notebook 中的代码。

适合以下场景：

- 大语言模型批量推理
- 模型评估
- 数据处理
- 机器学习训练
- AI 图片批量生成

需要注意，Save & Run All 并不是让当前交互式会话永久在线，也不适合直接作为长期运行的公共 API 服务器。

### 12.2 Kaggle 常用目录

| 目录 | 说明 |
|---|---|
| /tmp | 临时文件目录 |
| /kaggle/input | 输入数据集目录，通常为只读 |
| /kaggle/working | 工作目录，可用于保存 Notebook 输出 |

本篇教程将 llama.cpp 和模型文件放在 `/tmp` 目录中。

会话结束或环境重置后，相关文件可能丢失。

如果希望后续重复使用模型，可以考虑通过 Kaggle Dataset 保存模型文件，并在新的 Notebook 中挂载使用。

### 12.3 停止模型服务

如果已经不需要使用模型，可以关闭 llama-server 进程，释放显存。

如果仍然保留启动服务时定义的 `server` 变量：

```python
server.terminate()
server.wait(timeout=30)

print("模型服务已停止")
```

如果变量已经丢失，可以先查看运行中的进程：

```bash
!pgrep -af llama-server
```

确认进程 PID 后，执行以下命令，替换为实际 PID：

```bash
!kill <PID>
```

再次查看 GPU 显存：

```bash
!nvidia-smi
```

如果不再使用 Kaggle GPU，建议主动停止 Notebook 会话，避免继续消耗免费计算额度。

## 十三、常见问题及避坑指南

### 13.1 GPU 选项无法选择

检查以下内容：

- 是否已经完成账号手机验证。
- 是否还有可用 GPU 额度。
- 平台当前是否有可分配的 GPU 资源。
- Notebook 是否已经选择 GPU 加速器。

### 13.2 GitHub 或 Hugging Face 无法下载

检查 Notebook 的 Internet 选项是否已经开启。

```bash
!curl -I https://github.com
```

```bash
!curl -I https://huggingface.co
```

如果模型下载中断，重新执行带有 `-c` 参数的 wget 下载命令即可。

### 13.3 编译完成后找不到 build/bin 目录

查看目录：

```bash
!ls -lh /tmp/llama.cpp/
```

```bash
!ls -lh /tmp/llama.cpp/build/
```

如果没有生成对应的可执行文件，说明编译可能没有成功完成。

重新执行编译命令：

```bash
%%bash
set -e

cd /tmp/llama.cpp

cmake -B build \
    -DGGML_CUDA=ON \
    -DCMAKE_CUDA_ARCHITECTURES=75 \
    -DCMAKE_BUILD_TYPE=Release

cmake --build build \
    --config Release \
    -j2 \
    --target llama-cli llama-server
```

这里将并行编译数量降低为2，可以减少编译过程中的内存压力。

### 13.4 CUDA out of memory

如果出现以下错误：

```text
CUDA out of memory
```

说明显存不足。

可以尝试降低上下文长度，将：

```text
-c 8192
```

修改为：

```text
-c 4096
```

或者进一步降低为：

```text
-c 2048
```

修改启动参数后，需要先停止原来的模型服务，再重新启动。

也可以尝试使用体积更小的 GGUF 量化模型。

### 13.5 NameError: name 'client' is not defined

完整报错：

```text
NameError: name 'client' is not defined
```

这通常是因为没有执行客户端初始化代码，或者 Notebook 内核重启后变量丢失。

重新执行：

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8080/v1",
    api_key="local"
)

model = client.models.list().data[0].id

print(model)
```

然后重新执行模型请求代码即可。

### 13.6 ModuleNotFoundError: No module named 'openai'

说明当前 Python 环境没有安装 OpenAI SDK。

执行：

```bash
!pip install openai
```

### 13.7 Connection refused

如果访问 API 时出现：

```text
Connection refused
```

检查模型服务是否正在运行：

```bash
!pgrep -af llama-server
```

查看启动日志：

```bash
!tail -n 100 /tmp/llama-server.log
```

检查服务状态：

```bash
!curl http://127.0.0.1:8080/health
```

如果模型进程已经退出，需要根据日志排查问题，并重新启动服务。

### 13.8 IndentationError

如果在 Kaggle 中执行 curl 多行命令时出现：

```text
IndentationError: unindent does not match any outer indentation level
```

通常是因为 Python 将 Shell 命令误认为 Python 代码。

建议在新的 Code 单元格第一行添加：

```bash
%%bash
```

然后直接编写 Linux Shell 命令，不需要再添加感叹号。

例如：

```bash
%%bash

curl http://127.0.0.1:8080/health
```

### 13.9 深度思考模式无法关闭

首先检查 API 请求中是否包含：

```json
"chat_template_kwargs": {
    "enable_thinking": false
}
```

如果请求级参数没有生效，可以尝试在启动 llama-server 时指定：

```bash
--chat-template-kwargs '{"enable_thinking":false}'
```

或者使用支持该参数的新版本 llama.cpp：

```bash
--reasoning off
```

具体支持情况可以通过以下命令查看：

```bash
!/tmp/llama.cpp/build/bin/llama-server --help
```

模型是否支持思考模式切换，还取决于所使用的模型及其聊天模板。

## 十四、相关资源汇总

| 资源 | 地址 |
|---|---|
| Kaggle 官网 | https://www.kaggle.com/ |
| Kaggle Notebook | https://www.kaggle.com/code |
| Kaggle 官方文档 | https://www.kaggle.com/docs/notebooks |
| llama.cpp 开源项目 | https://github.com/ggml-org/llama.cpp |
| llama.cpp 编译文档 | https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md |
| llama.cpp API 文档 | https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md |
| Hugging Face | https://huggingface.co/ |
| Qwen3.8 27B GGUF | https://huggingface.co/unsloth/Qwen3.8-27B-GGUF |
| OpenAI Python SDK | https://github.com/openai/openai-python |

## 十五、总结

通过本篇教程，我们完成了以下操作：

- 注册及认证 Kaggle 账号。
- 免费获取双 NVIDIA Tesla T4 GPU 算力。
- 配置 CUDA 开发环境。
- 检查 CPU、内存、磁盘及显卡信息。
- 编译安装 llama.cpp 推理框架。
- 下载千问 Qwen3.8 27B GGUF 量化模型。
- 使用双 GPU 运行大语言模型。
- 启动兼容 OpenAI 的 API 服务。
- 使用 curl 和 Python 调用模型。
- 开启及关闭深度思考模式。
- 切换流式和非流式输出。
- 测试大语言模型的生成速度。

除了运行大语言模型，Kaggle 提供的免费 GPU 算力还可以用于 AI 绘画、机器学习、模型微调以及其他开源人工智能项目的研究和测试。

对于没有高性能显卡，又希望学习和实践人工智能技术的开发者来说，这是一个值得收藏的免费算力平台。

**声明：本文仅用于技术学习与研究。平台资源、模型版本及免费使用政策可能发生变化，请以官方网站和实际运行环境为准。**

如果本文对你有所帮助，欢迎收藏、分享，并通过文章顶部的视频链接观看完整实操演示。
