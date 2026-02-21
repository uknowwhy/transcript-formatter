# 逐字稿整理项目 - 快速索引

## 🚀 我想快速开始

👉 **先看：** `transcript_quick_reference.md`（1分钟快速上手）

然后：
```bash
python3 smart_refine_transcript_v2.py
```

---

## 📚 我想了解完整流程

👉 **阅读顺序：**
1. `PROJECT_SUMMARY.md` - 项目总览（5分钟）
2. `transcript_workflow_guide.md` - 完整工作流程（10分钟）
3. `transcript_quick_reference.md` - 快速参考卡（随时查阅）

---

## 🛠️ 我想自定义规则

👉 **编辑文件：**
- `transcript_rules_template.md` - 添加新规则
- `smart_refine_transcript_v2.py` - 更新脚本

---

## 🔍 我遇到了问题

👉 **查找文件：**
- `manual_fixes_checklist.md` - 问题类型和解决方案
- `transcript_rules_template.md` - 检查规则是否冲突

---

## 📁 文件清单

### 🎯 必读文档（优先级排序）

| 文件 | 大小 | 阅读时间 | 何时使用 |
|------|------|---------|---------|
| ⭐ `transcript_quick_reference.md` | 3.4K | 1分钟 | 每次处理前快速查看 |
| ⭐ `PROJECT_SUMMARY.md` | 4.2K | 5分钟 | 第一次使用时了解项目 |
| ⭐ `transcript_workflow_guide.md` | 6.2K | 10分钟 | 需要详细流程说明时 |
| `transcript_rules_template.md` | 5.1K | 5分钟 | 需要理解或修改规则时 |
| `manual_fixes_checklist.md` | 5.3K | 5分钟 | 人工精修时参考 |

### 🔧 工具脚本

| 文件 | 大小 | 说明 |
|------|------|------|
| ⭐ `smart_refine_transcript_v2.py` | 5.5K | **主力脚本**，包含所有规则 |
| `smart_refine_transcript.py` | 4.3K | 旧版本，已废弃 |
| `refine_transcript.py` | 4.4K | 早期版本，已废弃 |

### 📄 处理结果

| 文件 | 大小 | 说明 | 推荐使用 |
|------|------|------|---------|
| `transcript_20250202_final_v3.txt` | 63K | 分段后版本 | ❌ 中间版本 |
| `transcript_20250202_refined_v2.txt` | 61K | 机器润色版本 | ✅ **人工精修起点** |
| `transcript_20250202_final.txt` | 63K | 最终成品 | 🚧 待创建 |

### 📋 辅助文件

| 文件 | 大小 | 说明 |
|------|------|------|
| `transcript_20250202_terms.txt` | 1.0K | 术语列表 |
| `transcript_20250202_terms.json` | - | 术语JSON格式 |
| `transcript_20250202_summary.md` | 7.1K | 原始摘要 |

---

## 🎯 使用场景导航

### 场景1：第一次使用
```
1. 阅读 PROJECT_SUMMARY.md (5分钟)
2. 阅读 transcript_quick_reference.md (1分钟)
3. 小范围测试（处理1-2段）
4. 确认效果后批量处理
```

### 场景2：日常使用
```
1. 打开 transcript_quick_reference.md
2. 运行 python3 smart_refine_transcript_v2.py
3. 参考 manual_fixes_checklist.md 人工检查
4. 输出成品
```

### 场景3：遇到问题
```
1. 查 manual_fixes_checklist.md 找问题类型
2. 查 transcript_rules_template.md 看是否有规则
3. 手动修正或添加新规则
```

### 场景4：优化系统
```
1. 整理新发现的问题
2. 更新 transcript_rules_template.md
3. 更新 smart_refine_transcript_v2.py
4. 测试新规则
```

---

## 💡 核心概念速查

### 三大核心文件
```
规则库：transcript_rules_template.md
  ↓
处理脚本：smart_refine_transcript_v2.py
  ↓
检查清单：manual_fixes_checklist.md
```

### 两种处理方式
```
机器处理（80%）：
- 冗余套话
- 重复词汇
- 标点符号
- 专业术语

人工处理（20%）：
- 断句错误
- 语序调整
- 语境判断
- 漏词补全
```

### 三个版本
```
v1: 基础规则（已废弃）
v2: 补充标点、术语、语序规则 ← 当前使用
v3: 待补充（基于人工精修经验）
```

---

## 🔄 版本历史

| 版本 | 日期 | 主要更新 | 文件 |
|------|------|---------|------|
| v1 | 2026-02-21 早期 | 基础规则 | `smart_refine_transcript.py` |
| v2 | 2026-02-21 当前 | 标点、术语、语序 | `smart_refine_transcript_v2.py` |
| v3 | 待定 | 人工精修经验 | 计划中 |

---

## 📊 处理效果一览

### 输入
```
原始逐字稿：64K，包含时间戳、元数据、重复啰嗦
```

### 输出
```
分段版本：63K（去除了时间戳）
润色版本：61K（删除了冗余表达）
最终成品：~60K（人工精修后）
```

### 质量提升
```
可读性：⭐⭐ → ⭐⭐⭐⭐
专业性：⭐⭐ → ⭐⭐⭐⭐
流畅度：⭐⭐ → ⭐⭐⭐⭐
```

---

## 🎓 学习建议

### 如果你是...
- **新手**：先看 `transcript_quick_reference.md`
- **进阶用户**：读 `transcript_workflow_guide.md`
- **开发者**：研究 `smart_refine_transcript_v2.py` 源码
- **研究者**：分析 `transcript_rules_template.md` 规则体系

### 时间分配
- **快速了解**：10分钟（读快速参考卡）
- **深入学习**：30分钟（读完整文档）
- **精通系统**：2小时（实践+优化）

---

## 🆘 常见问题速查

| 问题 | 查看文件 | 解决方案 |
|------|---------|---------|
| 怎么开始？ | quick_reference | 运行脚本 |
| 规则不生效？ | rules_template | 检查规则格式 |
| 如何添加规则？ | rules_template | 添加到对应类别 |
| 人工怎么改？ | manual_fixes | 按优先级处理 |
| 文件太多？ | PROJECT_SUMMARY | 参考文件组织建议 |

---

## ✅ 检查清单

使用前：
- [ ] 已阅读 `transcript_quick_reference.md`
- [ ] 已备份原始文件
- [ ] 已测试小范围文本

使用中：
- [ ] 按优先级处理问题
- [ ] 记录新发现的问题
- [ ] 保留中间版本

使用后：
- [ ] 更新规则库
- [ ] 整理文件
- [ ] 记录经验

---

**最后更新：** 2026-02-21
**维护状态：** ✅ 活跃维护中
**当前版本：** v2
**下次更新：** 根据人工精修经验补充规则
