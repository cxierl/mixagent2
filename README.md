# 多智能体工作流

这是一次“从零重构”的最小可用专业版，核心目标是把原始演示型代码升级为可维护、可测试、可扩展的工作流系统。

## 新架构

- `app/domain`：实体与策略（评分、升降级）
- `app/workflow`：状态机（项目/步骤状态守卫）
- `app/infrastructure`：SQLite 存储与仓储
- `app/application`：工作流服务编排
- `app/providers`：LLM Provider 抽象（含本地 Null provider）
- `tests`：TDD 测试（单元 + 集成）

## 工作流闭环

1. 创建 Agent（负责人 / 员工 / 搅局者）
2. 创建项目并竞选负责人
3. 设置步骤并分配参与者
4. 第 1 轮盲选讨论
5. 挑选发言进入下一轮
6. 结束步骤并计分
7. 完成项目并写入反思/记忆

## 快速开始

```bash
pip install -r requirements.txt
python -m pytest
python main.py demo
```

默认数据库路径：`./data/workflow.db`。

## 设计改进点

- 修复“惩罚负数导致反向加分”的逻辑风险
- 修复 manager 初始竞标资格
- 引入显式状态机，拒绝非法状态跳转
- 通过测试门禁确保核心逻辑可回归
