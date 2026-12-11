# 开源微专业 · 课程作业合集

成御萌（f25011102）· 上海杉达学院计算机科学与技术（卓越班）

本仓库收纳「开源创新思维」微专业各次课程作业与假期任务，按日期/主题分目录归档。选题项目（种植灌溉与农事记录调研智能体）位于独立仓库 [`DianaCheng817/planting-agent`](https://github.com/DianaCheng817/planting-agent)，不在本仓。

## 目录导览

| 目录 | 时间 | 内容 | 文件数 |
| --- | --- | --- | --- |
| `0922_ollama/` | 9/22 | 本地大模型 Ollama 实验：模型下载与调用操作记录、三种调用方式对比、可给模型加的外挂（工具/检索/记忆）梳理、`call_ollama_demo.py` 演示脚本 | 5 |
| `0929_百炼智能体/` | 9/29 | 阿里云百炼平台智能体作业：FlowAgent 创建指南、智能体设计思想分析（ai-agent-book）、`streamlit_app/` 界面演示、`verify_call.py` 调用校验 | 7 |
| `0929_假期作业_小龙虾/` | 9/29 | 假期作业：可运行的 Agent 小项目，含 `agent.md` 角色设定、`skill.md` 技能定义、`main.py`（本地模型版）与 `main_bailian.py`（百炼版） | 6 |
| `数据结构作业/` | — | 顺序表「我的歌单」：`playlist.py` 实现与 10 万条数据规模实测、`songs_100000.txt` 数据集、`table1~3.csv` 结果表、`selftest.csv` 自测记录、运行日志、docx 实验报告 | 12 |

## 运行方式

各目录均为独立作业，互不依赖，运行方式见目录内各自的 `README.md` 或 `提交内容.txt`。

- Ollama 相关（`0922_ollama`、`0929_假期作业_小龙虾`）：需本地先安装 [Ollama](https://ollama.com/) 并 `ollama pull` 对应模型；`*.py` 直接 `python 文件名` 运行。
- 百炼相关（`0929_百炼智能体`）：需自备阿里云百炼 API Key，写入环境变量后运行 `verify_call.py`；`streamlit_app/` 需 `pip install streamlit` 后 `streamlit run`。
- 数据结构作业：`python playlist.py`，或用 `run_all.bat` 一键跑全部结果表。

## 说明

- 本仓内容为课程作业存档，不含选题项目代码；选题项目的代码、文档、测试与部署见 `planting-agent` 仓库。
- 作业中的 API Key、虚拟环境、运行产物均已在 `.gitignore` 中排除，不入库。

## 许可

课程作业，仅用于学习与存档，不单独授权。