# sEMG-Process

面向 Codex 的表面肌电（surface EMG, sEMG）处理 skill，用于帮助新手和科研用户完成批量 sEMG 数据的预处理、质量检查、线性包络、MVC/MVIC 归一化和特征提取规划。

这个仓库不是一个独立 Python 包，而是一套可安装到 Codex skills 目录中的流程说明、检查清单和轻量代码模板。它强调可复现处理，不直接复制第三方 GPL 项目的源码。

## 适合什么时候用

- 第一次处理表面肌电，不知道从哪里开始。
- 有 CSV、Excel 或表格型多通道 sEMG 数据，需要整理成标准处理流程。
- 需要做去 DC、带通滤波、可选工频陷波、整流、线性包络。
- 需要判断是否能做 MVC/MVIC 归一化。
- 需要提取 RMS、MAV、WL 等窗口特征，或进一步接入 EMGFlow / LibEMG。
- 需要输出 QC 汇总和处理参数，便于论文、课题组复现或后续排查。

## 仓库结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── beginner-workflow.md
    ├── semg-library-guide.md
    ├── semg-processing-recipes.md
    └── semg-qc-checklist.md
```

- `SKILL.md`：Codex skill 主入口，定义触发场景、默认流程和安全边界。
- `references/beginner-workflow.md`：中文小白使用流程，从准备数据到检查输出。
- `references/semg-library-guide.md`：pyemgpipeline、EMGFlow、LibEMG、NeuroKit2 的选择建议。
- `references/semg-processing-recipes.md`：原创轻量 Python 模板，包括 CSV 读入、滤波、包络、归一化和特征提取骨架。
- `references/semg-qc-checklist.md`：处理前后 QC 检查清单。

## 安装到 Codex

把本仓库克隆到 Codex skills 目录，并建议目录名使用 `semg-processing`：

```powershell
git clone https://github.com/lixiaolin378-dev/sEMG-Process.git "$env:USERPROFILE\.codex\skills\semg-processing"
```

如果已经存在同名目录，可以先备份旧版本，再重新克隆或手动合并。

安装后，在 Codex 中可以这样触发：

```text
用 semg-processing 帮我处理这批表面肌电数据
```

或：

```text
我是小白，第一次处理 sEMG，帮我按流程检查数据并告诉我下一步
```

## 小白处理流程

第一次处理数据时，先不要急着跑代码，先确认这些信息：

1. 原始数据文件在哪里，格式是 CSV、Excel 还是其他表格。
2. 采样率是多少 Hz。
3. 哪些列是 EMG 通道，哪些列是时间、事件、标签或元数据。
4. 信号单位是 V、mV、uV，还是 ADC 原始值。
5. 是否有动作开始/结束事件标记。
6. 是否有 MVC/MVIC 试次。

标准处理顺序：

```text
原始数据备份
-> 原始信号 QC
-> 去 DC
-> 带通滤波
-> 可选工频陷波
-> 全波整流
-> 低通得到线性包络
-> 可选 MVC/MVIC 归一化
-> 可选窗口特征提取
-> 输出 QC、参数和结果文件
```

推荐输出：

- `processed_signals.csv`
- `emg_envelope.csv`
- `emg_features.csv`
- `qc_summary.csv`
- `processing_params.json`

## 给 Codex 的提问模板

```text
请用 semg-processing 帮我按小白流程处理这批表面肌电数据。
数据在 [填写文件夹路径]。
采样率是 [填写 Hz]。
肌电通道是 [填写列名]。
单位是 [填写 V/mV/uV/ADC]。
事件标记在 [填写列名或文件]。
有没有 MVC/MVIC：[有/没有/不确定]。
我想输出：清洗信号、线性包络、QC 汇总、特征表。
处理前请先检查缺失值、坏通道、工频噪声和参数是否合理。
```

如果还不知道采样率或通道名：

```text
请先帮我检查这个表面肌电数据文件能不能处理。
我不确定采样率、通道名和单位。
请先不要正式滤波，先列出需要我确认的信息和你能从文件里推断出的内容。
```

## 参考项目

本 skill 的处理体系参考以下公开项目和文档：

- [pyemgpipeline](https://github.com/aalhossary/pyemgpipeline)：标准 EMG 预处理流程参考，JOSS DOI: `10.21105/joss.04156`
- [EMGFlow](https://github.com/WiIIson/EMGFlow-Python-Package)：批量 sEMG 清洗和特征提取，JOSS DOI: `10.21105/joss.07696`
- [LibEMG](https://github.com/LibEMG/libemg)：特征工程、分类和肌电控制流程
- [NeuroKit2](https://github.com/neuropsychology/NeuroKit)：通用生理信号处理和 EMG baseline

## 许可和引用注意

- 本仓库只提供流程说明和原创轻量模板，不内嵌 pyemgpipeline、EMGFlow 或 LibEMG 的源码。
- pyemgpipeline 和 EMGFlow 在编写时为 GPL 许可项目；如果在自己的项目中直接使用或复制源码，请先确认许可义务。
- 发表论文或报告时，请引用实际使用的库、版本号、滤波参数、归一化方法和 QC 排除规则。

## 验证

本 skill 可用 `skill-creator` 的 quick validation 检查结构：

```powershell
$env:PYTHONUTF8='1'
python C:\Users\18554\.codex\skills\.system\skill-creator\scripts\quick_validate.py C:\Users\18554\.codex\skills\semg-processing
```

在 Windows 中文环境中建议设置 `PYTHONUTF8=1`，避免验证脚本按 GBK 读取中文 Markdown。
