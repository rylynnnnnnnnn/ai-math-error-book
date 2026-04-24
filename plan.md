# AI考研数学错题本 — 开发计划

## 1. 项目概述
基于 AI（视觉 + NLP）的考研数学错题管理系统，支持截图录入、知识点提取、相似题生成、薄弱点统计与复盘计划制定。

## 2. 核心功能

| 模块 | 功能 |
|------|------|
| **错题录入** | 截图上传 → OCR + 多模态模型提取题目、答案、知识点 |
| **知识点总结** | AI 自动归纳错题涉及的知识点（高数/线代/概率） |
| **相似题生成** | 根据错题知识点，AI 生成同知识点变式练习题 |
| **薄弱点分析** | 统计各知识点出现频次，生成雷达图/柱状图 |
| **复盘计划** | 根据薄弱程度自动排期复习（如间隔重复） |
| **检索/回顾** | 按知识点、日期、错误原因过滤查看历史错题 |

## 3. 技术栈

- **前端**: React / Vue3 + TailwindCSS
- **后端**: Python (FastAPI) or Node.js
- **AI**: GPT-4o / Claude 视觉模型（截图→结构化数据）
- **数据库**: SQLite（初期）→ PostgreSQL
- **存储**: 本地文件系统 / S3（图片）
- **部署**: Vercel (前端) + Railway / 阿里云 (后端)

## 4. 数据流

```
截图上传 → AI 解析（OCR + 知识点分类）→ 存入数据库
        → 生成相似题 → 用户作答 → 反馈纠错
        → 更新知识点统计 → 触发复盘计划调整
```

## 5. 阶段规划

### Phase 1 — MVP（2 周）
- 截图上传 + AI 解析流程
- 错题列表展示 + 知识点标签
- 简单的知识点频次统计

### Phase 2 — 核心增强（2 周）
- 相似题 AI 生成
- 薄弱点可视化（图表）
- 按知识点筛选/搜索

### Phase 3 — 智能复盘（1 周）
- 自动复盘计划生成（艾宾浩斯/间隔重复）
- 每日推荐复习
- 进度追踪

### Phase 4 — 完善（1 周）
- 用户认证
- 多端适配
- 数据导出

## 6. 数据结构（初版）

```
Mistake {
  id, image_path, user_content(题目), ai_summary(解析),
  knowledge_points: [kp1, kp2, ...], similar_questions: [...],
  created_at, reviewed: bool, review_count: int
}

KnowledgePoint {
  id, name, category(高数/线代/概率), count, last_reviewed
}

ReviewPlan {
  id, date, kp_list: [...], completed: bool
}
```
