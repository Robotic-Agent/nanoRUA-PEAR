<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/nanorua_pear_logo_dark.svg">
    <img alt="nanoRUA-PEAR" src="docs/assets/nanorua_pear_logo_light.svg" width="360">
  </picture>
</p>

<p align="center">
  <strong>Robot Use Agent 的控制变量对比：一次只改一个变量，配方、轨迹和逐局结果全部公开。</strong>
</p>

<p align="center">
  <a href="#对比">对比</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#配方">配方</a> ·
  <a href="docs/data.md">数据集</a> ·
  <a href="docs/experiments.md">实验记录</a>
</p>

---

nanoRUA-PEAR 以 [PEAR](https://github.com/mit-han-lab/pear) 的 27B 机器人推理模型 Qwen3.8-27B-PEAR-LIBERO_only（下称 PEAR-27B）为起点，研究蒸馏与思维链缩短。目的是给出可复现、可比较的基线，不追求最高成功率。

- **一次一个变量。** 每组对比写明改了什么、固定了什么；还有其他差异的，直接标出。
- **同一批局。** 所有模型在相同的 LIBERO 40 局（trial 0）上评测，支持按局配对比较；1250 条学生数据和退火数据都排除了 trial 0。
- **轨迹公开。** 思维链、动作、状态、画面与录像都可下载，结论可以重新核对。
- **小模型可做。** 学生为 Qwen3.5-4B / 9B，verl 配方在 8 × RTX 5090 上运行。

## 对比

LIBERO 40 局（trial 0），xhigh 思考档位，温度 0。除注明外均为 BF16。“配对”为仅后者成功 / 仅前者成功的局数，“未统计”表示尚未按局配对。

| 变量 | 对比 | 固定 | 成功 | 配对 | 其他差异 |
|---|---|---|---|---|---|
| 训练数据量 | 388 → 1250 条 | 9B、verl、3 个 epoch | 22 → 26 | 7 / 3，p = 0.34 | 步数随数据量增加（72 → 234）；388 条是否排除 trial 0 未记录 |
| 训练后端 | verl → slime | 9B、388 条、学习率、batch、epoch | 22 → 26 | 未统计 | 硬件不同（RTX 5090、H100）；同用上述 388 条 |
| 学生大小 | 4B → 9B | 1250 条、verl、3 个 epoch | 21 → 26 | 未统计 | 无已知差异 |
| 思维链退火 | PEAR-27B → A3 | 同一基座、同一批局 | 29 → 32 | 3 / 0 | 评测精度不同（FP8、BF16） |

40 局的样本量小，以上成功率差异都不足以下结论。退火后每轮生成 token 从 3643 降到 1131（−69%）。

未训练的 4B 与 9B 均为 0/40。4B 在 388 条数据上的 15/40 来自 Ulysses SDPA 问题修复之前的训练，不与其他结果比较，见[实验记录](docs/experiments.md)第 2 节。

泛化（A3 对 PEAR-27B）：LIBERO-Plus 56 局 32 对 35，LIBERO-Pro 40 局 21 对 21；每轮 token 分别减少 23% 与 4%。逐档位、逐阶段的结果见[退火](recipes/anneal/README.md)。

## 快速开始

环境与上游 PEAR 相同，在 GPU 节点上：

```bash
# 1. 代码
git clone https://github.com/Robotic-Agent/nanoRUA-PEAR.git && cd nanoRUA-PEAR

# 2. 模型、LIBERO 与训练环境，放在所有节点可见的目录
export WORK_DIR=<目录>
bash scripts/install.sh libero_run

# 3. 评测一个模型，再与基线按局配对比较
bash tools/eval/run_eval.sh <模型目录> libero_all.json <输出名>
python tools/analysis/compare_paired.py <标签> <新 run 目录> <基线 run 目录>
```

verl 补丁由 `bash 3rdparty/verl/scripts/checkout_verl.sh` 应用（上游 43 个，本仓库另加 3 个）。slime 环境单独构建，见 [`env/slime/README.md`](env/slime/README.md)。

## 配方

| 配方 | 内容 | 后端 | 硬件 | 状态 |
|---|---|---|---|---|
| [SFT](recipes/sft/README.md) | PEAR-27B 成功轨迹 → Qwen3.5-4B / 9B 全参数 SFT | verl、slime | 8 × RTX 5090、8 × H100 | 已完成 |
| [OPD](recipes/opd/README.md) | 回放式在线蒸馏：学生在 27B 轨迹的前缀上生成，教师逐 token 打分 | slime | 4–8 × H100 | 4B 运行中 |
| [思维链退火](recipes/anneal/README.md) | 每档位取每个任务最短的成功轨迹做 LoRA SFT，xhigh → medium → low | verl | 8 × RTX 5090 | 已完成 |
| [slime 适配](recipes/slime/README.md) | 版本固定的 slime / SGLang / Megatron 环境与多轮多模态接口 | slime | H100 | 已完成 |

## 数据

PEAR-27B 在 LIBERO、LIBERO-Plus、LIBERO-Pro 上的 6912 局轨迹，其中 4454 局成功，可匿名下载：

```bash
modelscope download --dataset candlest/pear-libero-trajectories --local_dir ./pear-libero-trajectories
```

各子集的规模、格式与感知 VQA 数据见 [`docs/data.md`](docs/data.md)。

## 目录

```text
recipes/      四类配方的说明与入口
examples/     训练脚本：models/（verl）、slime/
pear_slime/   PEAR 轨迹到 slime 的数据转换、多轮 rollout、教师打分
tools/        评测、配对比较、教师量化、LoRA 合并、数据集打包
scripts/      轨迹 → SFT 数据、安装脚本
env/slime/    slime 环境的构建与打包
docs/         实验记录、数据集说明，以及上游文档
pear/         上游 PEAR：agent loop、环境、训练器
3rdparty/     verl 固定版本与补丁
```

## 与上游的关系

本仓库原名 PEAR-eLite，基于 [mit-han-lab/pear](https://github.com/mit-han-lab/pear) 提交 `f32aa1f`，保留其完整历史与目录结构。上游的训练、部署与机器人说明见 [`docs/README.md`](docs/README.md)，介绍见 [PEAR 博客](https://mit-han-lab.github.io/pear-blog/)。许可证与上游相同（Apache-2.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)）。
