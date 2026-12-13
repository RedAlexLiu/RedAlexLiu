# Did everyone get a faster reply?

[中文笔记](#中文笔记) · [Benchmark](https://github.com/RedAlexLiu/vllm-colab-benchmark) · [Profile](https://github.com/RedAlexLiu)

I guessed it would take about 4.6 seconds to get all ten answers with the sequence limit set to 16. The timer stopped at **4.355 seconds**. Then I looked at the individual requests and found something my guess had missed.

On one Colab T4, I sent the same question to Qwen2.5-1.5B-Instruct from ten threads. Each reply reached the limit of 96 output tokens. I changed `--max-num-seqs`, which limits how many sequences vLLM can schedule in one iteration.

| Sequence limit | Time to collect all 10 replies | Replies within 4.2 s | Replies within 5 s |
| ---: | ---: | ---: | ---: |
| [2](https://github.com/RedAlexLiu/vllm-colab-benchmark/blob/main/results/vllm-concurrency-seq2.json) | 22.833 s | 0 | 2 |
| [4](https://github.com/RedAlexLiu/vllm-colab-benchmark/blob/main/results/vllm-concurrency-seq4.json) | 14.468 s | 0 | 4 |
| [8](https://github.com/RedAlexLiu/vllm-colab-benchmark/blob/main/results/vllm-concurrency-seq8.json) | 8.184 s | 8 | 8 |
| [16](https://github.com/RedAlexLiu/vllm-colab-benchmark/blob/main/results/vllm-concurrency-seq16.json) | 4.355 s | 0 | 10 |

At 8, the eight fastest requests took 4.128–4.169 seconds. The other two took 8.175 and 8.176 seconds. At 16, all ten took 4.347–4.351 seconds. The slowest two gained almost four seconds, while the fastest eight took a little longer.

I chose the two deadlines after looking at the data. Each count uses the time from sending a request to receiving its complete reply. The group timer also includes thread management. I ran each setting once, so I'd repeat the test with different questions before choosing a setting for a real app.

I ran the experiments in Colab with GPT's help on the code, data analysis and writing.

## 中文笔记

我在 Colab 上用一张 T4，开了十个线程，同时问 Qwen 同一个问题。

> 用中文给一位建筑设计专业的学生举例解释，什么是大语言模型推理？

我把 vLLM 每次调度的序列上限想成电梯的载客量。十个人等一部限乘八人的电梯，可能要分两趟走。换成限乘十六人的，一趟就能走完。我猜后一种情况要等 4.6 秒，实测 **4.355 秒**。

这个比喻帮我估了总时间，但有个细节得看每条请求的记录才能发现。

- **上限为 8** 时，八条请求在 4.169 秒内拿到了完整回答，另外两条分别等了 8.175 和 8.176 秒。
- **上限为 16** 时，十条请求都在 4.347 到 4.351 秒之间完成。最慢的两条少等了近四秒，最快的八条却稍微慢了一点。

假设我在设计一个问答页面，希望用户在 5 秒内拿到完整回答，上限调到 16 后，达标的请求从 8 条变成了 10 条。如果把时限缩短到 4.2 秒，达标的请求反而从 8 条变成了 0 条。

这两个时限是看过数据后选的，用来说明评价标准会怎样影响选择。每组只测了一轮，每条回答都生成了 96 个词元。请求耗时能显示谁等得更久，无法还原 GPU 内部的调度过程。下一次我想换成十个不同的问题，多测几轮，看看这个差异还在不在。

我在 Colab 中逐组调整参数并运行实验，GPT 协助编写代码、整理数据和撰写笔记。

[查看每条请求的耗时图](https://github.com/RedAlexLiu/vllm-colab-benchmark/blob/main/results/vllm-comparison.png) · [查看实验代码](https://github.com/RedAlexLiu/vllm-colab-benchmark/blob/main/benchmark.ipynb) · [原始数据](https://github.com/RedAlexLiu/vllm-colab-benchmark/tree/main/results)
