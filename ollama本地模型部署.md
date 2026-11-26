

![](imgs/ollama本地模型部署-1.png)
![](imgs/ollama本地模型部署-2.png)
![](imgs/ollama本地模型部署-3.png)
![](imgs/ollama本地模型部署-4.png)
![](imgs/ollama本地模型部署-5.png)
![](imgs/ollama本地模型部署-6.png)![](imgs/ollama本地模型部署-7.png)


## 1 ollama安装 0.15.6 
github.com/ollama/ollama

https://ghfile.geekertao.top/https://github.com/ollama/ollama/releases/download/v0.15.6/ollama-windows-amd64.zip

## 2 下载models
### 2.1 官网下载
```bash
ollama run qwen3:32b
```

### 2.2 在ollama pull时，添加魔塔地址进行加速下载
https://modelscope.cn/models

```bash
# 格式为：modelscope.cn + gguf模型地址
ollama pull modelscope.cn/Qwen/Qwen3-8B-GGUF
ollama pull modelscope.cn/Qwen/Qwen3-VL-8B-Instruct-GGUF
ollama pull modelscope.cn/diodel/Qwen3.5-4B-Q4_K_M-GGUF
ollama pull modelscope.cn/InternScience/Sage-A1.5-Q4_K_M-GGUF
ollama pull modelscope.cn/Abiray/Qwen3.8-27B-Q4_K_M-GGUF
ollama pull modelscope.cn/deepseek-ai/DeepSeek-Coder-V2-Lite-Instruct
ollama pull modelscope.cn/prithivMLmods/qwen3-4b-code-reasoning.Q8_0
git clone https://www.modelscope.cn/prithivMLmods/qwen3-4b-code-reasoning-f32-GGUF.git

```
### 2.3 查看下载模型列表
![](imgs/ollama本地模型部署.png)
## 3 启动ollama
### 3.1 Ollama 服务已启动
Ollama 必须作为<mark style="background-color: green；color: black">后台服务运行</mark>才能接受请求。根据你的[操作系统](https://so.csdn.net/so/search?q=%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F&spm=1001.2101.3001.7020)操作：

#### 3.1.1 **Windows**
- 打开任务管理器，检查 `ollama app` 是否在后台运行。
- 如果没有运行，手动启动：
    ```undefined
    ollama serve
    ```
    （注意：在 Windows 中可能需要以<mark style="background-color: yellow；color: black">管理员权限</mark>运行）。
#### 3.1.2 **Mac/Linux**
- 检查服务状态：
- ```lua
    systemctl status ollama
    ```
- 启动服务：
    ```sql
    systemctl start ollama
    ```
- 如果使用手动启动：
    ```undefined
    ollama serve
    ```
### 3.2 检查 Ollama 端口监听
Ollama 默认使用 `11434` 端口。确认该端口已被监听：
##### 3.2.1.1 **所有系统**

```cobol
# Linux/Maclsof -i :11434 # Windowsnetstat -ano | findstr :11434
```
- 如果端口未被监听，说明 Ollama 服务未正确启动。
#### 3.2.2 验证 Ollama API 连通性
直接通过 `curl` 或浏览器测试 API 是否可达：
```cobol
curl http://localhost:11434/api/tags
```
如果返回类似以下内容，说明服务正常：
```csharp
{"models": [...]}
```
如果返回 `Connection refused`，继续排查：
#### 3.2.3 防火墙或网络限制

- **本地防火墙**：确保防火墙未阻止 `11434` 端口。
    - **Windows**：检查 `Windows Defender 防火墙`。
    - **Mac**：检查 `系统偏好设置 -> 安全性与隐私 -> 防火墙`。
    - **Linux**：检查 `ufw` 或 `iptables` 规则。
- **Docker 或虚拟机**：如果是容器内运行，确保端口已映射（例如 `-p 11434:11434`）。
#### 3.2.4 检查客户端配置
如果你通过代码（如 Python、JavaScript）调用 Ollama，确保 URL 指向正确地址：
python

```coffeescript
# Python 示例import ollamaclient = ollama.Client(host='http://localhost:11434')  # 确保地址和端口正确
```
#### 3.2.5 重启 Ollama 服务
强制重启服务以清除潜在问题：
##### 3.2.5.1 **Mac/Linux**

```undefined
systemctl restart ollama
```
##### 3.2.5.2 **Windows**
- 在任务管理器中结束 `ollama` 进程，然后重新运行 `ollama serve`。
#### 3.2.6 查看 Ollama 日志
日志中可能包含更详细的错误信息：
##### 3.2.6.1 **Mac/Linux**

```undefined
journalctl -u ollama -f
```
##### 3.2.6.2 **Windows**
日志默认在：

```cobol
C:\Users\<YourUsername>\.ollama\logs\server.log
```
#### 3.2.7 重新安装 Ollama
如果以上步骤无效，尝试重新安装：
1. 卸载 Ollama。
2. 删除残留文件：
    - **Mac/Linux**: `rm -rf ~/.ollama`
    - **Windows**: 删除 `C:\Users\<YourUsername>\.ollama`。
3. 重新安装并启动。
#### 3.2.8 常见问题
- **权限问题**：在 Linux/Mac 上，确保当前用户有权限运行服务。
- **端口冲突**：如果 `11434` 被占用，修改 Ollama 配置：
    ```bash
    export OLLAMA_HOST="0.0.0.0:11435"  # 更换端口
    ```

## 4 本地大模型部署方案一
qwen3-30b-nothinking 
![](imgs/ollama本地模型部署-8.png)
### 4.1 更改模型路径
![](imgs/ollama本地模型部署-9.png)
OLLAMA_MODELS
C:\software\ollama_models
### 4.2 ollama管理命令
#### 4.2.1 常用管理命令

```bash
# 查看已安装模型
ollama list

# 启动特定模型
ollama run qwen3:30b

# 查看模型信息
ollama show qwen3:30b

# 删除模型（释放空间）
ollama rm qwen3:30b

# 停止所有模型
ollama stop qwen3:30b

# 1.安装非思考模型 
ollama pull qwen3:30b-a3b-instruct-2507-q4_K_M 
# 2.重命名为qwen3:30b-instruct 
ollama cp qwen3:30b-a3b-instruct-2507-q4_K_M qwen3:30b-instruct 
# 3.删除原来名字qwen3:30b-a3b-instruct-2507-q4_K_M 
ollama rm qwen3:30b-a3b-instruct-2507-q4_K_M
```
### 4.3 可视化界面
![](imgs/ollama本地模型部署-10.png)


## 5 本地大模型部署方案二 -- LM Studio部署
![](imgs/ollama本地模型部署-11.png)


## 6 吞吐量 + 功能总表（按生成速度排序）

| 模型                                | 体积    | 生成 tok/s  | 加载    | 架构/参数               | 量化     | 上下文  | 能力       |
| --------------------------------- | ----- | --------- | ----- | ------------------- | ------ | ---- | -------- |
| phi3:3.8b                         | 2.2G  | **98.1**  | 5.5s  | phi3 3.8B           | Q4_0   | 131K | 纯文本      |
| qwen3:4b                          | 2.5G  | **83.3**  | 7.6s  | qwen3 4B            | Q4_K_M | 262K | 工具+思考    |
| gemma3:4b                         | 3.3G  | **79.4**  | 15.5s | gemma3 4.3B         | Q4_K_M | 131K | 视觉       |
| Qwen3.5-4B (modelscope)           | 2.7G  | **73.9**  | 18.2s | qwen35 4.2B         | Q4_K_M | 262K | 工具+思考    |
| deepseek-coder:6.7b               | 3.8G  | 59.4      | 4.4s  | llama 6.7B          | Q4_0   | 16K  | 代码       |
| codellama:7b                      | 3.8G  | 59.4      | 4.1s  | llama 6.7B          | Q4_0   | 16K  | 代码       |
| minicpm-v:8b                      | 5.5G  | 55.8      | 18.8s | qwen2 7.6B          | Q4_0   | 32K  | 视觉       |
| mistral:7b                        | 4.4G  | 54.2      | 4.4s  | llama 7.2B          | Q4_K_M | 32K  | 工具       |
| olmo-3:7b                         | 4.5G  | 53.2      | 4.7s  | olmo3 7.3B          | Q4_K_M | 64K  | 思考       |
| minicpm-v4.5                      | 5.9G  | 51.4      | 5.8s  | qwen3 8.2B          | Q4_0   | 40K  | 视觉+工具+思考 |
| llama3.1:8b                       | 4.9G  | 50.2      | 4.7s  | llama 8B            | Q4_K_M | 131K | 工具       |
| qwen3-vl:8b                       | 6.1G  | 48.7      | 7.6s  | qwen3vl 8.8B        | Q4_K_M | 262K | 视觉+工具+思考 |
| Qwen3-VL-8B-Instruct (modelscope) | 6.2G  | 48.4      | 6.3s  | qwen3vl 8.2B        | Q4_K_M | 262K | 视觉+工具    |
| qwen3:8b                          | 5.2G  | 46.3      | 5.5s  | qwen3 8.2B          | Q4_K_M | 40K  | 工具+思考    |
| glm4                              | 5.5G  | 45.3 †    | 6.1s  | chatglm 9.4B        | Q4_0   | 131K | 工具       |
| gemma2:9b                         | 5.4G  | 40.9      | 5.6s  | gemma2 9.2B         | Q4_0   | 8K   | 纯文本      |
| minicpm-o4.5:8b                   | 6.1G  | 36.2      | 6.6s  | qwen3 8.2B          | Q4_K_M | 40K  | 视觉+工具+思考 |
| deepseek-r1:8b                    | 5.2G  | 47.3 †    | 5.0s  | qwen3 8.2B          | Q4_K_M | 131K | 思考+工具    |
| Sage-A1.5 (modelscope)            | 22.6G | **28.4**  | 24.9s | qwen35moe **35.5B** | Q4_K_M | 262K | 视觉+工具+思考 |
| Qwen3.8-27B (modelscope)          | 17.7G | **1.9** ⚠ | 19.8s | qwen35 27.3B        | Q4_K_M | 262K | 视觉+工具+思考 |
### 6.1 按用途选型

| 场景            | 首选                             | 理由                                 |
| ------------- | ------------------------------ | ---------------------------------- |
| 日常/Agent 高频调用 | **qwen3:4b** 或 **Qwen3.5-4B**  | 74–83 tok/s + 工具调用 + 思考 + 262K 上下文 |
| 速度优先的通用对话     | **phi3:3.8b**                  | 98 tok/s 最快，但无工具/视觉                |
| 综合质量 8B 档     | **qwen3:8b** / **llama3.1:8b** | 46–50 tok/s，生态成熟                   |
| 看图            | **qwen3-vl:8b**                | 视觉+工具+思考+262K 全齐                   |
| 代码            | **deepseek-coder:6.7b**        | 59 tok/s，但注意只有 16K 上下文             |
| 深度推理          | **deepseek-r1:8b**             | 47 tok/s，思考链完整                     |
| 需要大模型知识       | **Sage-A1.5**                  | 35.5B MoE，28 tok/s 可用；27B 那个别碰     |
### 6.2 最终报告：简单/复杂任务运行正常性 + tok/s 一致性

**测试方法**：3 轮迭代 —— ① 初测 19 模型 × 3~4 用例（预算 64/700/900/300）→ ② 对截断项加大到 512/1600/2000 复测 → ③ 对仍被思考链吃光的项用 4000 终测。用例：**简单问答**（答"北京"）、**复杂推理**（泳池双管注水题，正确答案 4.8）、**图片输出**（SVG 简笔猫，要求标签闭合）、**工具调用**（get_weather schema）。

### 6.3 一、运行正常性矩阵（✓通过 ✗失败）

|模型|简单|数学题|SVG图|工具调用|失败原因归类|
|---|---|---|---|---|---|
|**Qwen3.5-4B (modelscope)**|✓|✓|✓|✓|**4/4 全过**|
|**llama3.1:8b**|✓|✓|✓|✓|**4/4 全过**|
|**minicpm-v4.5**|✓|✓|✓|✓|**4/4 全过**|
|**Qwen3-VL-8B-Instruct**|✓|✓|✓|✓|**4/4 全过**|
|qwen3:4b|✓*|✓|✗|✓|SVG 思考死循环（4000 token 全烧光）|
|qwen3:8b|✓*|✗|✓*|✓|数学题思考死循环（4000 仍无答案）|
|qwen3-vl:8b|✓*|✓*|✗|✓|SVG 思考死循环|
|deepseek-r1:8b|✓*|✓*|✓*|✗|工具任务拒答（"无实时数据"）；需 ≥2000 预算才出正文|
|Sage-A1.5|✓*|✓|✗|✓|SVG 被 2000 token 的英文"Thinking Process"前言耗尽|
|olmo-3:7b|✓†|✗|✗|—|数学/SVG 思考死循环（14K 字符 thinking 无输出）|
|gemma3:4b|✓|✗(答6)|✓|—|数学错答|
|gemma2:9b|✓|✗(答4)|✓|—|数学错答|
|glm4|✓|✗(答6)|✓|✗|数学错 + 拒绝工具调用|
|minicpm-v:8b|✓|✗(答4)|✗|—|数学错 + SVG 冗长溢出（2000 未闭合）|
|mistral:7b|✓|✗|✓|✓|数学错答|
|codellama:7b|✓|✗(答10)|✓|—|数学错答|
|phi3:3.8b|✓|✗(答4)|✗|—|数学弱 + SVG 冗长溢出|
|deepseek-coder:6.7b|✗|✗(答20)|✓|—|**拒答非 CS 问题**（人设约束）|
|minicpm-o4.5:8b|✓|✓|✓|✗|工具任务**幻觉输出天气文本不调工具**|
|Qwen3.8-27B|—|—|—|—|**中途被删除**（404，`ollama list` 已无）|

`*` = 需加大 token 预算（512~1886）才通过　`†` = 答 "Beijing"（英文，内容正确）

**汇总**：简单问答 18/19 通过；数学推理 9/19（调和平均陷阱，一半模型答错）；SVG 输出 13/19；工具调用 9/12。**无一模型崩溃或乱码**——所有失败都是能力/行为问题，不是运行故障。思考型模型（qwen3/r1/olmo/qwen3-vl/Sage）在默认开启 thinking 时，**短预算下正文会被思考链吃光**（表现为 `done_reason=length` + 空输出），给足预算即恢复；4 个模型存在个别任务的思考死循环。

### 6.4 二、tok/s 与基准一致性（核心问题）

|一致性类型|模型|基准 → 任务实测|说明|
|---|---|---|---|
|**高度一致 ±10%**|qwen3:4b / diodel / deepseek-coder / codellama / mistral / llama3.1 / r1 / qwen3:8b / minicpm-v4.5 / Sage / gemma2(正文)|例：r1 47.3→46-48；Sage 28.4→28-30；llama3.1 50→51-54|**12 个模型任务级速度与基准吻合**|
|**短输出虚高**（n<10 计时噪声）|phi3 98→**132**、gemma3 79→**108**、minicpm-v 56→**105**、glm4 45→**65**|几个 token 的瞬时测速不含固定开销|非真实加速，忽略|
|**长输出/长思考衰减 20~37%**|qwen3-vl 48.7→**31-35**、Qwen3-VL-8B 48.4→**30-41**、olmo-3 53→**34-44**、gemma2 SVG→**23**|输出越长、thinking 越久，每 token 越慢|KV cache 变长的注意力开销，属正常物理规律|

**结论：基准测试的 tok/s 可信**——中等长度输出下与真实任务偏差 ±10% 以内；两类偏离（短输出虚高、长输出衰减）都有明确的测量学/物理原因，不是基准失真。思考 token 计入 `eval_count`，所以思考型模型的基准值本身已包含思考开销，口径一致。

### 6.5 三、实用建议

1. **思考型模型必须给足 `num_predict`**（复杂任务 ≥2000），或直接用 `think:false` 关闭思考——实测该参数生效（thinking 归零、直接作答），简单任务用它可省 90%+ 延迟
2. **4/4 全过的模型最省心**：Qwen3.5-4B（快，74 tps）、llama3.1:8b（稳）、minicpm-v4.5、Qwen3-VL-8B——兼顾正确率与 40~76 tps
3. **数学/Agent 场景避开**：phi3、gemma2/3、glm4、codellama、mistral（调和平均题全错）；工具调用避开 r1、glm4、o4.5
4. **deepseek-coder 只当代码模型用**（非 CS 问题直接拒答）