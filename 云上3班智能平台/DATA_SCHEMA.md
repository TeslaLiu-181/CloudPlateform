# DATA_SCHEMA.md

本文件定义“云上3班智能平台”当前阶段的数据结构规范，供 Data Agent、Frontend Agent、QA Agent、Review Agent 和后续人工维护者统一遵守。

适用范围：本目录及其子目录

---

## 1. 文档目的

本文件用于明确：

1. 当前标准 JSON 的逻辑结构
2. 各字段的类型、含义、来源和敏感级别
3. 各字段的必填性与校验规则
4. 教师端、学生端未来可使用的数据边界
5. 后续数据清洗、解析、测试和发布的统一口径

---

## 2. 当前数据主线

当前项目正式主路线：

`Excel / Word 原始资料 -> 解析脚本 -> 标准 JSON -> 教师看板 / 后续派生视图`

当前阶段的正式数据中心应理解为：

1. 标准 JSON 是唯一权威逻辑模型
2. 页面、脚本、派生视图都只能消费标准 JSON 或其派生结果
3. 不允许前端自行发明字段
4. 不允许长期维护多个互不自动同步的权威副本

说明：

当前工作区中存在两个内容相近的 `students.json` 副本。Schema 只定义逻辑模型，不为重复副本背书。后续应收敛为单一权威文件。

---

## 3. 当前数据现状

基于 2026-03-27 当前 `students.json` 的实际内容，现状如下：

1. 学生总数：59
2. 小组总数：9
3. 有格言：58
4. 有理想大学：58
5. 有考场信息：59
6. 有联系方式：0
7. 有个人档案扩展信息：0
8. 有成绩数组内容：0
9. 有积分总分：0
10. 有积分明细：0

这意味着当前数据文件的定位更接近：

1. 学生基础档案骨架
2. 小组与座位映射
3. 格言与理想大学映射
4. 考场信息映射

而不是完整的“成绩 + 积分 + 联系方式 + 档案”成品数据库。

---

## 4. 敏感级别定义

本项目统一使用以下敏感级别：

### 4.1 `P0` 公开展示级

可在教师端和未来学生端公开展示。

示例：

1. 姓名
2. 小组
3. 座位
4. 格言
5. 理想大学
6. 非敏感统计数据

### 4.2 `P1` 教师内部级

仅教师端或教师内部分析可见，不应默认下发到学生端。

示例：

1. 班级排名
2. 校级排名
3. 学情预警标签
4. 数据备注
5. 考场与考试座位信息

### 4.3 `P2` 敏感受控级

只允许在内部主数据层保存，必须受权限控制。

示例：

1. 学生电话
2. 家长电话
3. 微信号
4. 家长微信
5. 家庭住址
6. 身份绑定信息

---

## 5. 顶层结构

当前标准 JSON 顶层结构如下：

```json
{
  "_meta": {},
  "groups": [],
  "students": []
}
```

顶层字段说明如下：

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `_meta` | object | 是 | P1 | 数据集元信息、版本、来源、字段说明 |
| `groups` | array<object> | 是 | P0 | 小组列表 |
| `students` | array<object> | 是 | P1 | 学生标准记录列表 |

---

## 6. `_meta` 结构

### 6.1 字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `project` | string | 是 | P0 | 项目名称 |
| `file` | string | 是 | P1 | 当前文件名 |
| `version` | string | 是 | P1 | 数据版本号 |
| `created_at` | string | 是 | P1 | 创建日期，格式建议 `YYYY-MM-DD` |
| `updated_at` | string | 是 | P1 | 更新时间，格式建议 `YYYY-MM-DD` |
| `total_students` | number | 是 | P1 | 学生总数，需与 `students.length` 一致 |
| `class` | string | 是 | P0 | 班级名称 |
| `school_year` | string | 是 | P0 | 学年 |
| `data_sources` | array<string> | 是 | P1 | 数据来源说明 |
| `field_schema` | object | 否 | P1 | 字段口径提示，用于人类阅读 |

### 6.2 校验规则

1. `total_students` 必须等于 `students.length`
2. `updated_at` 在每次数据变更后必须更新
3. `version` 建议采用语义化或阶段化版本号
4. `data_sources` 中的来源应与实际解析输入一致

---

## 7. `groups[]` 结构

`groups[]` 用于定义班级内小组的基础信息。

### 7.1 单项结构

```json
{
  "id": 1,
  "name": "昭义组",
  "size": 6
}
```

### 7.2 字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `id` | number | 是 | P0 | 小组顺序编号 |
| `name` | string | 是 | P0 | 小组名称 |
| `size` | number | 是 | P0 | 小组人数，需与 `students` 聚合结果一致 |

### 7.3 校验规则

1. `id` 必须唯一
2. `name` 必须唯一
3. `size` 应等于 `students` 中同组成员数量

---

## 8. `students[]` 结构

`students[]` 是当前标准 JSON 的核心实体。

### 8.1 单项结构

```json
{
  "id": "S001",
  "name": "徐可名",
  "group": "昭义组",
  "group_order": 1,
  "seat": {},
  "motto": "不积跬步，无以至千里，不积小流，无以成江海。",
  "dream_university": "同济大学/中央美院",
  "contact": {},
  "profile": {},
  "scores": [],
  "points": {},
  "transfer_in": false,
  "data_notes": null,
  "exam": {}
}
```

### 8.2 顶层字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 当前状态 | 说明 |
|------|------|------|----------|----------|------|
| `id` | string | 是 | P1 | 已覆盖 | 学生唯一 ID，当前格式为 `S001` 至 `S059` |
| `name` | string | 是 | P0 | 已覆盖 | 学生姓名 |
| `group` | string | 是 | P0 | 已覆盖 | 小组名称，需能在 `groups.name` 中找到 |
| `group_order` | number | 是 | P1 | 已覆盖 | 小组顺序编号 |
| `seat` | object | 是 | P0 | 已覆盖 | 座位信息 |
| `motto` | string/null | 否 | P0 | 覆盖 58/59 | 人生格言 |
| `dream_university` | string/null | 否 | P0 | 覆盖 58/59 | 理想大学 |
| `contact` | object | 是 | P2 | 全空 | 联系方式容器 |
| `profile` | object | 是 | P2 | 全空 | 个人档案容器 |
| `scores` | array<object> | 是 | P1 | 全空 | 成绩记录数组 |
| `points` | object | 是 | P1/P2 | 全空 | 积分汇总与积分明细 |
| `transfer_in` | boolean | 是 | P1 | 已覆盖 | 是否为转入学生 |
| `data_notes` | string/null | 否 | P1 | 少量使用 | 数据备注，如历史数据缺失说明 |
| `exam` | object | 否 | P1 | 已覆盖 | 考场与考试座位信息 |

### 8.3 顶层字段校验规则

1. `id` 必须唯一，且建议匹配正则 `^S\\d{3}$`
2. `name` 不得为空
3. `group` 必须能映射到 `groups.name`
4. `group_order` 应与所属 `group.id` 一致
5. `seat` 必须完整，除非学生没有固定座位
6. `transfer_in` 必须为布尔值
7. `scores` 和 `points.details` 即使为空，也应保留为数组

---

## 9. `seat` 结构

### 9.1 字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `row` | number | 是 | P0 | 排号，1 表示最靠近讲台 |
| `col` | number | 是 | P0 | 列号，1 表示最左侧（教师视角） |
| `description` | string | 否 | P0 | 可读描述，如“第1排第3列” |

### 9.2 校验规则

1. `row`、`col` 必须为正整数
2. 当前教室模型默认范围为 `1..8`
3. `description` 应与 `row`、`col` 保持一致
4. 同一时刻同一座位不应分配给两名学生

### 9.3 当前来源

来源：`6人小组 座次表.xlsx`

---

## 10. `contact` 结构

### 10.1 字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `student_phone` | string/null | 否 | P2 | 学生电话 |
| `parent_phone` | string/null | 否 | P2 | 家长电话 |
| `wechat` | string/null | 否 | P2 | 学生微信 |
| `parent_wechat` | string/null | 否 | P2 | 家长微信 |

### 10.2 校验规则

1. 手机号应按统一格式保存
2. 空值统一使用 `null`
3. 不得在学生端直接透出
4. 即使前端只展示“是否已填写”，源数据仍应保留在内部主数据层

### 10.3 当前状态

当前覆盖率为 0，说明该结构仅为后续预留。

---

## 11. `profile` 结构

### 11.1 字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `gender` | string/null | 否 | P1 | 性别 |
| `birthday` | string/null | 否 | P2 | 出生日期 |
| `hometown` | string/null | 否 | P1 | 籍贯 / 家乡 |
| `address` | string/null | 否 | P2 | 家庭住址 |
| `student_id` | string/null | 否 | P2 | 学号或校内标识 |
| `notes` | string/null | 否 | P2 | 内部备注 |

### 11.2 校验规则

1. `birthday` 如填写，建议格式为 `YYYY-MM-DD`
2. `address` 不得进入学生端公开视图
3. `notes` 仅允许教师内部使用

### 11.3 当前状态

当前覆盖率为 0，说明尚未进入正式填充阶段。

---

## 12. `scores[]` 结构

### 12.1 设计用途

用于保存学生历次考试成绩记录。

### 12.2 单项结构

```json
{
  "exam_name": "2026年3月月考",
  "exam_type": "月考",
  "exam_date": "2026-03-15",
  "total_score": 523.5,
  "subjects": {
    "语文": 98,
    "数学": 110,
    "英语": 102,
    "物理": 72,
    "化学": 70.5,
    "生物": 71
  },
  "class_rank": 12,
  "school_rank": 156
}
```

### 12.3 字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `exam_name` | string | 是 | P1 | 考试名称 |
| `exam_type` | string | 是 | P1 | 考试类型，如月考/期中/期末 |
| `exam_date` | string | 是 | P1 | 考试日期，建议 `YYYY-MM-DD` |
| `total_score` | number | 是 | P1 | 总分 |
| `subjects` | object | 是 | P1 | 各科成绩对象 |
| `class_rank` | number/null | 否 | P1 | 班级排名 |
| `school_rank` | number/null | 否 | P1 | 校级排名 |

### 12.4 校验规则

1. 同一学生的 `exam_name + exam_date` 组合不应重复
2. 各科成绩字段命名必须统一
3. 排名不得为负数
4. `total_score` 应与各科总和口径一致

### 12.5 当前状态

当前所有学生 `scores` 均为空数组。后续成绩入库时必须优先统一科目命名和考试命名。

---

## 13. `points` 结构

### 13.1 设计用途

用于保存积分总分和积分明细。

### 13.2 单项结构

```json
{
  "total": 86.5,
  "details": [
    {
      "date": "2026-03-24",
      "category": "早自习",
      "item": "按时到班",
      "delta": 1,
      "cumulative": 65,
      "note": ""
    }
  ]
}
```

### 13.3 顶层字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `total` | number/null | 否 | P1 | 当前积分总分 |
| `details` | array<object> | 是 | P1 | 积分明细流水 |

### 13.4 `details[]` 字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `date` | string | 是 | P1 | 积分日期，建议 `YYYY-MM-DD` |
| `category` | string | 是 | P1 | 分类，如早自习、卫生、课堂表现 |
| `item` | string | 是 | P1 | 明细项 |
| `delta` | number | 是 | P1 | 本次加减分 |
| `cumulative` | number/null | 否 | P1 | 截止该笔后的累计积分 |
| `note` | string/null | 否 | P1/P2 | 补充说明 |

### 13.5 校验规则

1. `details` 必须按时间可追溯
2. `delta` 允许正负值
3. `total` 应能由最新口径计算得出
4. 分类命名需标准化，避免同义词并存

### 13.6 当前状态

当前所有学生 `points.total` 为空，`points.details` 为空数组。

---

## 14. `exam` 结构

### 14.1 设计用途

用于保存考试场次和考场位置，不等同于 `scores[]`。

### 14.2 字段定义

| 字段 | 类型 | 必填 | 敏感级别 | 说明 |
|------|------|------|----------|------|
| `exam_room` | number/null | 否 | P1 | 考场号 |
| `exam_seat` | number/null | 否 | P1 | 考场座位号 |
| `exam_code` | string/null | 否 | P1 | 组合编码，如 `0710` |
| `subject_category` | string/null | 否 | P1 | 选科类别，如 `物化生` |

### 14.3 校验规则

1. `exam_code` 建议与 `exam_room + exam_seat` 逻辑一致
2. `subject_category` 命名应标准化
3. 此结构为考务信息，不应用来替代成绩历史记录

### 14.4 当前状态

当前覆盖率为 59/59，是当前数据文件中最完整的辅助结构之一。

---

## 15. 字段来源映射

当前已确认的主要来源如下：

| 目标字段 | 当前来源 |
|----------|----------|
| `group` / `group_order` | `高一3班 常规小组 积分表.xlsx` |
| `seat.*` | `6人小组 座次表.xlsx` |
| `motto` / `dream_university` | `3班书箱贴信息统计-勘误.xlsx` |
| `exam.*` | 当前已合入 `students.json`，原始来源待进一步单独登记 |
| `scores[]` | `高一3班 12月考.xlsx`、`高一3班 期末成绩.xlsx` |
| `points.*` | `高一3班 常规小组 积分表.xlsx` |
| `contact.*` / `profile.*` | 后续人工维护或新的统一来源 |

说明：

`exam.*` 当前虽已存在于 JSON 中，但其原始解析链路还应补充到后续更新 SOP 中。

---

## 16. 教师端与学生端数据边界

### 16.1 教师端建议可见字段

教师端可消费：

1. `id`
2. `name`
3. `group`
4. `group_order`
5. `seat`
6. `motto`
7. `dream_university`
8. `scores`
9. `points`
10. `transfer_in`
11. `data_notes`
12. `exam`

教师端受控可见：

1. `contact`
2. `profile`

### 16.2 学生端建议可见字段

学生端默认仅可消费：

1. `name`
2. `group`
3. `motto`
4. `dream_university`
5. 本人 `scores`
6. 本人 `points`
7. 本人必要的排名或趋势摘要

学生端默认不可消费：

1. `contact.*`
2. `profile.address`
3. `profile.student_id`
4. `profile.notes`
5. `data_notes`
6. 他人完整成绩明细

---

## 17. QA 校验清单最小要求

每次数据更新后，QA Agent 至少检查：

1. `students.length` 与 `_meta.total_students` 一致
2. `groups.size` 与实际聚合人数一致
3. `id` 唯一
4. `seat` 无重复冲突
5. `group` 均有合法映射
6. 空值统一使用 `null` 或空数组，不混用空字符串
7. 敏感字段没有进入学生视图
8. 前端没有依赖伪造默认值掩盖真实缺失

---

## 18. 版本与变更规则

以下情况必须提升数据版本并记录：

1. 新增字段
2. 删除字段
3. 字段类型改变
4. 字段含义改变
5. 来源口径改变
6. 敏感级别改变

版本变更后必须同步更新：

1. `DATA_SCHEMA.md`
2. `_meta.version`
3. 更新 SOP
4. 相关前端与测试口径

---

## 19. 当前阶段的开发建议

基于当前数据状态，建议后续开发顺序为：

1. 先固化 `students[]` 主结构
2. 再补齐 `scores[]` 的解析与统一命名
3. 再补齐 `points` 的总分与流水结构
4. 最后再考虑 `contact` 与 `profile` 的正式接入

不建议当前阶段优先做的事情：

1. 在前端假设联系方式已经存在
2. 在学生端提前开放未经分层的数据
3. 在 `scores[]` 还未标准化时直接做复杂成绩分析

---

## 20. 后续建议维护的派生数据文件

在不改变主路线的前提下，后续可考虑维护以下派生文件：

1. `students.master.json`
   - 内部主数据
2. `students.teacher.json`
   - 教师端消费视图
3. `students.student.json`
   - 学生端消费视图
4. `scores.json`
   - 独立成绩历史库
5. `points.json`
   - 独立积分流水库

注意：

这些是未来建议的逻辑拆分方向，不代表当前立即需要改造现有全部文件布局。

---

## 21. 默认执行口径

如无额外说明，所有 Agent 默认按以下口径解释本 schema：

1. 本文件优先于零散备注和页面硬编码
2. 当前 JSON 中不存在的字段，不得前端先用再补
3. 当前已存在但全为空的字段，应视为“预留结构”，不是“已完成能力”
4. 涉及敏感字段时，先收敛权限边界，再做功能扩展

如本文件与未来经你本人批准的新版本 schema 冲突，以最新批准版本为准。
