# 📝 逐字稿智能整理工具

> 让 AI 时代的文字整理变得简单高效 - 无需编程，专注内容

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![Version](https://img.shields.io/badge/version-2.0.0-green.svg)](https://github.com/uknowwhy/transcript-formatter/releases)

---

## 项目简介

面向内容创作者的智能文本处理工具，将杂乱的逐字稿自动转化为结构清晰、可读性强的专业文稿。

**适用场景：**
- 学术访谈录文整理
- 课程讲义自动生成
- 会议纪要智能精简
- 播客内容文稿化
- 演讲稿优化润色

**核心价值：**
- ⏱️ **效率提升 80%** - 自动化处理重复工作
- 🎯 **聚焦内容创作** - 将精力投入思想而非格式
- 🚀 **零学习成本** - 无需技术背景，开箱即用
- 📖 **文档详尽完善** - 中文指南，清晰易懂

---

## 为什么需要？

### 传统工作流的挑战

```
原始逐字稿
  ↓
人工逐字整理（10小时）
  - 去除时间戳：2小时
  - 删除冗余表达：3小时
  - 统一专业术语：2小时
  - 段落结构调整：2小时
  - 多轮校对检查：1小时
  ↓
最终文稿
```

**核心问题：** 机械性重复劳动占据大量时间，挤压内容创作空间

---

### 智能化解决方案

```
原始逐字稿
  ↓
AI 预处理（2分钟）
  ✓ 智能时间戳清理
  ✓ 冗余表达识别与删除
  ✓ 专业术语自动统一
  ✓ 段落结构优化
  ✓ 文本质量提升
  ↓
人工精修（2小时）
  ✓ 优化关键表达
  ✓ 完善逻辑连贯
  ✓ 最终质量把控
  ↓
专业文稿
```

**显著优势：**
- 处理时间缩短至 20%
- 文稿质量保持稳定
- 专注高价值创作

---

## 快速开始

### 第一步：获取工具

```bash
git clone https://github.com/uknowwhy/transcript-formatter.git
cd transcript-formatter
```

### 第二步：准备文稿

将待处理的逐字稿文件放入项目目录（如 `transcript.txt`）

### 第三步：一键处理

```bash
python3 scripts/transcript_processor_v2.py transcript.txt
```

**输出成果：**
- `transcript_cleaned.txt` - 基础清理版
- `transcript_normalized.txt` - 术语统一版
- `transcript_paragraphs.txt` - 段落优化版
- `transcript_refined.txt` - **智能润色版**（主要成品）
- `transcript_REFINEMENT_GUIDE.txt` - 精修参考指南

---

## 处理效果演示

### 输入样例

```
[00:15:20] 主持人：请张教授分享一下对在线教育发展的看法。
[00:15:45] 张教授：嗯，我觉得在线教育其实是一个非常重要的趋势。就那个，我们说，教育本来就是一个需要不断创新的事情。
[00:16:10] 这个实际上涉及到很多方面，比如说技术的进步、教学方法的改进，还有学生接受度的提升。
[00:16:35] 所以说，我们不能够简单地认为线上就能替代线下，它其实是一个相互补充的关系。
```

### 输出成果

```
主持人：请张教授分享一下对在线教育发展的看法。

张教授：我认为在线教育是重要的趋势。教育本就是需要不断创新的事业。这实际上涉及多个方面：技术进步、教学方法改进、学生接受度提升。

因此，不能简单地认为线上能替代线下，两者是相互补充的关系。
```

**处理要点：**
- ✓ 清除时间戳标记
- ✓ 优化冗余表达（"嗯"、"我觉得" → "我认为"）
- ✓ 删除口语化填充词（"就那个"、"我们说"）
- ✓ 提升表达专业性（"这个实际上" → "这实际上"）
- ✓ 统一标点符号规范
- ✓ 智能段落分割

---

## 适用对象

### 核心用户群体

**1. 学术研究者**
   - 访谈资料整理
   - 田野记录规范
   - 研究数据准备

**2. 教育工作者**
   - 课程讲义生成
   - 教学素材整理
   - 学术资料归档

**3. 媒体从业者**
   - 采访录文润色
   - 节目文稿制作
   - 内容编辑优化

**4. 内容创作者**
   - 视频字幕生成
   - 播客文稿输出
   - 演讲稿精炼

**5. 商务人士**
   - 会议纪要精简
   - 沟通记录整理
   - 核心观点提炼

---

## 核心功能

### 1. 智能清理
- 自动移除时间戳标记
- 清除说话人标签
- 过滤元数据信息

### 2. 术语规范化
- 统一专业术语拼写
- 识别并规范专有名词
- 保持术语使用一致

### 3. 结构优化
- 智能段落分割（最长200字）
- 在句末自然分段
- 保持语义完整

### 4. 语言润色
- 清除冗余表达（100+条智能规则）
- 统一标点符号规范（中文内容使用中文标点）
- 优化语序表达（提升专业性与可读性）
- 删除口语化填充词（"嗯"、"啊"、"那个"等）
- 保留原文风格与作者表达习惯

### 5. 精修指南
- 标注需人工处理环节
- 提供质量检查清单
- 尊重作者表达风格

---

## 效率对比

| 处理方式 | 耗时 | 质量 | 技术门槛 |
|---------|------|------|---------|
| 纯人工处理 | 10小时 | ⭐⭐⭐⭐⭐ | 无 |
| **本工具** | **2小时** | **⭐⭐⭐⭐** | **无** |
| 纯技术方案 | 5分钟 | ⭐⭐⭐ | 高 |

**结论：** 零技术门槛，兼顾效率与质量

---

## 使用指南

### 详细文档（全中文）

- **快速上手** → [QUICK_REFERENCE.md](QUICK_REFERENCE.md)（1分钟）
- **完整流程** → [docs/transcript_workflow_guide.md](docs/transcript_workflow_guide.md)（10分钟）
- **规则说明** → [docs/transcript_rules_template.md](docs/transcript_rules_template.md)
- **精修指南** → [docs/manual_fixes_checklist.md](docs/manual_fixes_checklist.md)

### 典型使用场景

**场景1：学术访谈整理**
```bash
python3 scripts/transcript_processor_v2.py interview_20250202.txt
# 快速得到规范的访谈录文
```

**场景2：课程讲义生成**
```bash
python3 scripts/transcript_processor_v2.py lecture_raw.txt
# 自动生成结构清晰的讲义
```

**场景3：会议纪要精简**
```bash
python3 scripts/transcript_processor_v2.py meeting_full.txt
# 输出简洁的要点摘要
```

---

## 常见问题

**Q: 需要编程基础吗？**
A: 完全不需要。只需执行一条命令即可。

**Q: 文稿长度有限制吗？**
A: 无限制。实测10万字文稿处理时间 <10秒。

**Q: 会改变原文意思吗？**
A: 不会。仅优化表达方式和格式，不改变内容原意。

**Q: 处理后需要人工修改吗？**
A: 建议简单校对（约20%工作量），工具会提供详细指南。

**Q: 支持多语言吗？**
A: 主要针对中文优化，同时支持中英混排内容。

---

## 项目特色

### 面向非技术用户
- 零学习成本
- 中文文档详尽
- 操作简单直观
- 示例丰富实用

### 注重内容质量
- 保留原文风格
- 优化表达方式
- 提供精修指南
- 人工质量把控

### 持续迭代优化
- 基于真实案例
- 规则持续更新
- 体验不断改进
- 欢迎反馈建议

---

## 开源协议

采用 [MIT License](LICENSE) 开源协议，可自由使用、修改、分发。

---

## 联系与反馈

- **问题反馈**：[GitHub Issues](https://github.com/uknowwhy/transcript-formatter/issues)
- **项目主页**：https://github.com/uknowwhy/transcript-formatter

---

## 立即开始

```bash
git clone https://github.com/uknowwhy/transcript-formatter.git
cd transcript-formatter
python3 scripts/transcript_processor_v2.py your_transcript.txt
```

**让智能工具为你的文字工作赋能** 🚀

---

**如果本项目对你有帮助，欢迎给个 ⭐Star**
