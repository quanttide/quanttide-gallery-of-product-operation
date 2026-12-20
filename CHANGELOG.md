# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

## [0.1.2] - 2026-12-20

### 新增

- 各案例增加「关系」一节，列出反馈与用户故事的对应
- 各案例种子数据增加 `relations` 字段，记录反馈与用户故事的多对多关联

## [0.1.1] - 2026-12-20

### 新增

- 量潮云案例：qtcloud/index.md，4 条反馈与 2 条用户故事
- 编程云案例：qtcloud/qtcloud-code.md，1 条反馈与 2 条用户故事
- 众包云案例：qtcloud/qtcloud-crowd.md，2 条反馈与 3 条用户故事
- 运营云案例：qtcloud/qtcloud-operation.md，2 条反馈与 3 条用户故事
- 办公云案例：qtcloud/qtcloud-work.md，5 条反馈与 6 条用户故事
- 课堂案例：qtclass/index.md，3 条反馈与 3 条用户故事
- 以上各案例均附同名 .json 种子数据，供系统导入

### 变更

- README 补充 index 规则：业务总览与产品案例分层，根目录 index 只写定位
- README 模板的反馈标题改为 `### 反馈N`，不带话题

## [0.1.0] - 2026-12-20

### 新增

- 初始化案例集：README、index、myst 配置与许可
- 课程云案例：qtcloud/qtcloud-course.md，收录 7 条反馈与 4 条用户故事
- 课程云种子数据：qtcloud/qtcloud-course.json，供系统导入
