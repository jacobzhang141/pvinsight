# 🔍 PV-Insight

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.8+-green.svg)
![Status](https://img.shields.io/badge/Status-Active_Development-orange.svg)

**PV-Insight** 是一款极轻量的离线自动化数据处理与可视化看板工具，专为半导体物理验证（Physical Verification）和流片 Signoff 阶段打造。

它能够将来自主流 EDA 工具（如 Mentor Calibre）极其晦涩庞大的 DRC、LVS、Dummy 等 SVRF 报错日志，一键转化为现代化的、可交互的 Web 可视化报表。

## ⚠️ 痛点与初衷 (Why this project?)

在芯片制造与验证环节，工程师们常常面临以下困境：
- **反人类的日志格式：** Calibre 等工具生成的文本报告庞杂且缺乏直观的结构，人工排查耗时耗力。
- **环境隔离限制：** Fab（晶圆厂）内部网络环境极其严格，无法依赖外部的大型云端数据清洗服务，亟需一款“开箱即用、零依赖”的离线工具。
- **全局视野缺失：** 单纯的坐标报错无法反映版图上的宏观问题，工程师很难一眼看出哪里是 Rule 违规的“重灾区”。

本项目旨在用极简的 Python 离线脚本结合现代前端技术，为这些“脏活累活”提供一种**降维打击**式的工程化解决方案。

## ✨ 核心特性 (Features)

- 🚀 **智能解析引擎：** 原生 Python 构建，支持对海量 DRC 违规、LVS Net 匹配失败、Dummy 密度不足等复杂日志进行结构化提取（JSON/CSV）。
- 🗺️ **版图级热力感知 (LBS for Layout)：** 创造性地将位置服务（LBS）算法引入芯片坐标解析，在 Web 界面上直接渲染违例密集区的“热力图”，无需每次都打开重型的 Virtuoso。
- 🛡️ **极致安全与离线 (Zero-Dependency)：** 生成的看板为单文件 HTML 或纯本地静态资源，所有数据清洗均在本地离线完成，完美契合 CIM 环境与内网数据安全要求。
- 📊 **多维过滤与统计：** 支持按 Rule 名称、Layer 层级、报错数量进行快速筛选与数据聚类。

## 🛠️ 技术栈 (Tech Stack)

- **核心解析层:** Python (纯标准库 + 极少量离线数据处理依赖)
- **可视化层:** HTML5 / 现代轻量级图表库 (如 ECharts 或 D3.js 静态打包)
- **架构哲学:** 追求 `Zero-Config`（零配置）与单二进制/单脚本执行。

## 🎯 目标受众 (Who is this for?)

- 半导体版图工程师 (Layout Engineers)
- 晶圆厂 IT 与 CIM 研发人员 (Fab IT & CIM Developers)
- PDK 开发与测试团队
- 关注 EDA 自动化的开源爱好者

## 🚀 快速开始 (Quick Start)

*(此处预留给你未来编写简单的 `git clone` 和 `python run.py -i input.sum -o report.html` 等命令的使用说明)*

## 🤝 贡献与讨论 (Contributing)
开源 EDA 工具生态的繁荣离不开每一位开发者的智慧。欢迎提交 Issue 或 Pull Request 来支持更多的 EDA 工具格式解析！
