# Project Utopia

Project Utopia 是一个 Python 基准，用带随机种子的聚落模拟来评估大语言模型如何做长期规划、分配资源。

[English](README.md) | 简体中文

模型通过四个通道参与决策，分别设定聚落的长期目标、选择下一步行动、调度环境事件，以及调整各组工人的任务优先级。五个评分插件分别考察资源分配、群体行为、记忆、决策的 token 开销和跨通道协调。

| 基准 | 智能体的任务 |
| --- | --- |
| Project Utopia | 随着资源和目标变化，协调四个通道的聚落决策。 |
| [Crafter](https://github.com/danijar/crafter#evaluation) | 在生存游戏中控制角色，解锁 22 项成就。 |
| [WebArena](https://github.com/web-arena-x/webarena) | 在自行部署的网站上通过浏览器完成任务。 |

## 快速开始

在仓库根目录用 Python 3.11 或更高版本安装，然后检查模拟代码是否绕过了统一的随机数生成器。

```bash
python -m pip install -e .
project-utopia-rng-audit
```

## 复现与实验

`project-utopia-determinism --tier 1` 用同一种子运行两次，每次 60 步，再比对结果。在版本 `8bebfe8` 上，模拟器启动时向 `Services` 写入 `memory_store` 会报错。英文版的 E1 示例仍会输出 19 行原始分数为零的记录，不能据此评价模型表现。

命令行默认使用离线适配器。实验命令、模型配置、架构图和引用格式见[英文版](README.md#paper-experiments)。
