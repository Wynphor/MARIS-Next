# 系统架构与工作台

导航：[架构与角色](#架构与角色) · [模块](#模块) · [默认工作区](#默认工作区) · [当届配置](#当届配置) · [建立和恢复](#建立和恢复) · [演化与权限](#演化与权限) · [蓝图覆盖](#蓝图覆盖)

## 架构与角色

MARIS Next 是本地优先、负责人控制的数学建模研究工作台。目标是提高数学正确性、研究质量、可复现性与参赛交付能力，并积累可追溯的知识和项目经验。

| 层 | 职责与边界 |
|---|---|
| Human Control | 明确目标、批准选题与路线、选择执行者、确认输入和权限、人工转交、验收重要成果、确认论文与提交。 |
| Task Management | Work 或同等协调工具理解需求、分解任务、维护记录、编写提示词、汇总独立报告和更新阶段状态。 |
| AI Execution | 按能力承担独立研究、数学推导、数据与代码、实验、长文档、论文或复核。在本次设计中以人工串行为默认。 |
| Knowledge & Workspace | 本地工作根维护只读原件、结构化知识、工程、比赛产物及追溯记录。跨应用交换按实际可访问范围执行。 |

任务管理层把任务规格和冻结输入交给执行层，执行层回送成果及证据；负责人裁定路线及验收。工程实现优先由能够访问工作区并复跑的执行者完成。Work 的汇总会话与承担独立分析的会话分开。

## 模块

| 原模块 | 负责 | 主要输入与输出 |
|---|---|---|
| A Workspace | 工作根、命名、输入与输出隔离、修订备份 | 按目录或等价工具组织比赛工作区、工程区和归档。 |
| B Task Management | 统一入口、任务编号、决策与审查接力 | 用户需求进入看板，产生任务卡、交接包、验收状态。 |
| C Knowledge Hub | 原件、盘点、结构化知识、工具视图与统一索引 | 原件版本和位置可追溯，输出最小资料包与验证边界。 |
| D Engineering | 环境、脚本、代码资产、运行与版本管理 | 输入冻结后生成复现命令、日志、测试及结果。 |
| E Review & Validation | 资料、模型、数学、代码、实验及论文独立复核 | 输出复算、反例、审查记录、变更影响和发布判定。 |
| F Project Records | 项目状态、决定、成果、审查与历史归档 | 关联任务、原始依据、结果位置和验收，支持中断恢复。 |

联读[协作与任务管理](collaboration.md)、[知识库与资料治理](knowledge-base.md)和[工程与实施验收](engineering-and-rollout.md)落实模块接口。

## 默认工作区

按需建立下列结构。使用者可复用现有路径、项目管理工具和资料位置，用一张路径映射表保留各模块职责。新文件建议用 snake_case，任务子目录沿用已有编号。

```text
<project_root>/
  README.md                              # 启动与接续入口
  competition_profiles/
    default.md
    <edition>.md
  00_Project_Control/
    project_status.md
    task_board.md
    decision_log.md
    artifact_index.md
    task_template.md
  01_System_Docs/
    architecture_spec.md
    ai_roles.md
    workflow_guide.md
    prompt_templates/
  02_Knowledge_Base/
    00_Inbox/
    01_Raw_Archive/
      Official/
      Historical_Competitions/
      Unverified_Resources/
      MARIS_Archive/
    02_Inventory/
      source_manifest.csv
    03_Standardized/
    04_Knowledge/
      01_Official/Current_Competition/
        Rules/
        Problems/
        Datasets/
        Code_Templates/
        Paper_Templates/
        Other_Materials/
      02_Historical_Competitions/
        Problems/
        Awarded_Papers/
        Competition_Resources/
      03_Mathematical_Models/
      04_Code_Library/
      05_Textbooks/
      06_External_Research/
      07_Academic_Writing/
    05_AI_Knowledge_Views/
    06_Indexes/
      master_index.md
      official_source_manifest.csv
      paper_catalog.csv
      model_catalog.csv
      code_catalog.csv
  03_Competition_Workspace/
    01_Official/
    02_Problem_Analysis/
    03_Research/
    04_Data/
    05_Models/
    06_Code/
    07_Experiments/
    08_Results/
    09_Paper/
    10_Review/
  04_Engineering/
    scripts/
    tools/
    tests/
    requirements.txt
  05_Archive/
    revisions/
```

知识库存可引用原件、方法和验证证据，比赛工作区记录本次输入引用、模型、代码、实验、论文与审核。工程区管理公共工具及环境。归档区保存历史成果和修订版本。项目根入口链接四份管理记录、当届配置、工作流程及总索引。

## 当届配置

为每一届维护一份配置。记录比赛、届次、赛季、时区、官方发布渠道与版次，列报名、开赛、停止作答、上传截止和待确认冲突。收到题包后回填题号、附件、数据字段与单位、模板、承诺书的版本和来源键。列论文语言、格式、引用与复现要求，提交项、命名、分项、渠道、备用条件、签署及回执。按适用条款记录允许的辅助事项、队员独立事项、记录与披露。

当届官方条款决定实际参赛口径。核对规则、后续公告和答疑间的时间、版本及适用范围。依题面页码或官方清单列期望附件，与实到和可读范围对账。未明确之处进入缺口清单，按其对选题、实验或提交的影响决定下一步。给执行者的任务卡只转交与该任务相关的条款。

## 建立和恢复

- **新建**。查使用者已有的环境、目录和资料。按需要建立四份管理记录、当届配置、知识索引和比赛工作区，保留一个可重复运行的小实验和一条可回溯的交接链。参照[实施验收](engineering-and-rollout.md)。
- **接手**。从项目状态、看板、当届配置及最新确认决定进入。定位任务卡、证据、待核项和接手者，续用原编号与约定。对本轮实际能读、能写的材料先核权限。
- **恢复**。载入使用者选定的项目版本和归档，依据清单核路径、版本、哈希、任务引用及复现命令。原件缺失、历史结果缺失或用其他版本替代时按项登记。借助恢复小样、PDF 构建和引用检查验证还原范围。
- **修订**。重要修改前保存 Git 版本或可对账的工作副本。恢复历史版本前比较当前内容与旧版本，记影响下游的任务、稿件和结果。

## 演化与权限

V1 以 Markdown、文件系统、Git、Python 和任务级人工作为实现基础。前端和 Dashboard、自动 Agent 调度及通信、自动串联整篇论文、多模型 Provider、强制并发、大规模 RAG 属于独立的后续建设议题。SQLite/FTS5、向量检索、FastAPI、LangGraph、Provider 或 Docker 依据可复查瓶颈评估，变动核心原则须获负责人确认。

旧 MARIS 作为设计与资产来源。保留 Workspace、可追踪的 Pipeline 阶段、Task 状态、审核与红蓝对抗、执行记录、成果追踪和检索等思路。旧 21 阶段、硬编码规则、模型路由与提示词的耦合和旧配置按历史资料归档。复用旧模型、代码或论文前按来源和可执行性筛选，先在独立工作副本验证。

先检查环境和权限再变更。安装软件、系统环境变量变更、付费或账号授权按使用者授权执行。原件只读，模板使用工作副本。未经核查的代码先静态审阅，再按风险在合适环境执行。资料发送先核用途、接收者与最小范围，批量移动原件和云端上传按明确授权处理。

## 蓝图覆盖

| 本次项目原蓝图 | 复用入口 |
|---|---|
| §0–§3、§10–§12、§14 | 本文覆盖目标、原则、架构、旧 MARIS、目录、技术边界、赛制配置和权限。九阶段索引在 Skill 入口。 |
| §4、§6、§15 | [协作与任务管理](collaboration.md)及[工作模板](templates.md)。 |
| §5 | [知识库与资料治理](knowledge-base.md)。 |
| §7–§8、§13 | [工程与实施验收](engineering-and-rollout.md)及[协作与任务管理](collaboration.md)。 |
| §9 | [研究与验证工作流](research-and-validation.md)及[论文与提交](paper-and-submission.md)。 |
| 本次竞赛中的具体设计与决策 | [数维杯秋季赛案例](competition-case.md)。 |
