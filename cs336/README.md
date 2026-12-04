# CS336 — Language Modeling from Scratch（Spring 2026，18 讲）

> **课程连接**：https://cs336.stanford.edu/
> **简介**：从零构建语言模型：Tokenization、PyTorch/资源核算、架构与超参、注意力替代与 MoE、GPU/TPU、Kernels/Triton/XLA、并行 I/II、Scaling I/II、推理、评测、数据来源、过滤/去重/混合/合成数据、SFT/RLHF、RLVR。强调“understanding via building”。
> **目录结构**：`lectureNN.pdf`（18 讲 slides）。

## 章节

| 讲 | 主题 | 内容 |
|---|---|---|
| 01 | Overview, Tokenization | 课程版图、BPE/分词、从零构建动机 |
| 02 | PyTorch, einops, resource accounting | 张量、广播、FLOPs/显存核算 |
| 03 | Architectures, hyperparameters | Transformer 组件、超参与初始化 |
| 04 | Attention alternatives, MoE | 注意力变体、混合专家路由 |
| 05 | GPUs, TPUs | 硬件架构、Roofline、MFU |
| 06 | Kernels, Triton, XLA | 写 kernel、Triton/XLA 编译 |
| 07 | Parallelism I | 数据/张量/流水并行入门 |
| 08 | Parallelism II | 序列/上下文/专家并行 |
| 09 | Scaling laws I | Kaplan/Chinchilla、IsoFLOPs |
| 10 | Inference | KV cache、批处理、投机解码 |
| 11 | Scaling laws II | 数据质量、推理最优、过度训练 |
| 12 | Evaluation | 基准、四轴、泄漏审计 |
| 13 | Data sources and datasets | Common Crawl、WARC、数据管线 |
| 14 | Filtering, dedup, mixing, synthetic | 质量过滤、MinHash/LSH、配比、合成 |
| 15 | Mid/post-training: SFT and RLHF | 指令微调、奖励模型、PPO |
| 16 | Post-training: RLVR | 可验证奖励 RL |
| 17 | （见官方 README） | 专题 |
| 18 | Dan Fu 嘉宾课 | 嘉宾讲（frames 截图） |

## 笔记与代码

- 课程主页：https://cs336.stanford.edu/
- 公开课视频（YouTube 播放列表）：https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV
- 讲义源码（GitHub）：https://github.com/stanford-cs336/lectures
- 作业与代码（GitHub）：https://github.com/stanford-cs336