# 项目执行日志

本文件用于记录仓库层面的有效推进，目标不是替代 git，而是帮助 AI 和人工快速恢复上下文、理解决策和下一步。

## 使用规则

- 按时间倒序追加，最新记录放最上面
- 每条记录尽量覆盖：`时间`、`目标`、`关键操作`、`影响文件`、`关键决定`、`验证`、`下一步`
- 不记录空泛聊天，不记录无结论的思考过程
- 如果已有 commit，写明 commit id
- 如果还未提交，写明“未提交”

---

## 2026-03-28 23:14:13 +08:00

### 目标

新增项目执行日志文件，建立一份仓库内可持续维护的“AI 记忆管理索引”。

### 关键操作

- 新增 `docs/project_execution_log.md`
- 在 `AGENTS.md` 中加入“项目执行日志”规则
- 在 `docs/README.md` 中加入执行日志入口

### 影响文件

- `AGENTS.md`
- `docs/README.md`
- `docs/project_execution_log.md`

### 关键决定

- 执行日志采用“时间倒序追加”模式
- 记录粒度以“有效推进”为准，不做逐命令流水账
- 这份日志主要服务于后续 AI 和人工的上下文恢复

### 验证

- 已在仓库中创建文件并补充入口引用
- 当前变更尚未提交

### 下一步

- 后续每次非 trivial 代码或文档改动后，都追加一条执行日志
- 真正开始编码时，优先记录 logger、CLI、配置解析等里程碑

---

## 2026-03-28 / 本轮设计收敛

### 目标

把项目边界从“断电测试”收敛到当前可落地的单屏黑盒自动化 MVP。

### 关键操作

- 明确当前不做继电器断电
- 明确当前只观察一个屏幕
- 明确 AI 只作为按需调用工具，不接管主流程
- 输出设计稿与实施计划

### 影响文件

- `docs/superpowers/specs/2026-03-28-single-screen-tv-automation-design.md`
- `docs/superpowers/plans/2026-03-28-single-screen-tv-automation.md`

### 关键决定

- 技术路线为：`C + Windows exe + 单屏拍摄 + 规则状态机 + AI 辅助`
- 开发顺序为：先骨架，再配置，再拍屏，再规则识别，再 AI 兜底

### 验证

- 设计稿与实施计划已写入仓库
- 当前内容可直接作为开发起点

### 下一步

- 进入代码实现前，先补仓库级协作规范与日志规范

---

## 2026-03-28 / 文档整理提交

### 目标

把说明类文档统一归类到 `docs/`，让仓库结构更清晰。

### 关键操作

- 将项目说明文档归档到 `docs/project/`
- 将原始资料归档到 `docs/reference/`
- 根目录 `README.md` 收敛为导航页
- 保留 `tv_ai_test_project_pack/` 作为开发输入资产目录

### 影响文件

- `README.md`
- `docs/project/`
- `docs/reference/`
- `tv_ai_test_project_pack/`

### 关键决定

- 文档与开发资产分离
- 根目录只保留轻量入口，不再堆叠完整说明

### 验证

- 已完成提交：`db52732 docs: reorganize documentation structure`

### 下一步

- 补充仓库级 AGENTS 规范
- 明确 logging 封装策略

---

## 2026-03-28 / AGENTS 与 logging 策略补充

### 目标

为后续编码建立统一的仓库协作规则，并把 logging 封装提升为首批开发任务。

### 关键操作

- 新增 `AGENTS.md`
- 在设计稿中加入 `common/logger` 模块、日志上下文和日志策略
- 在实施计划中把 logger 纳入 Task 1

### 影响文件

- `AGENTS.md`
- `docs/superpowers/specs/2026-03-28-single-screen-tv-automation-design.md`
- `docs/superpowers/plans/2026-03-28-single-screen-tv-automation.md`

### 关键决定

- 禁止业务代码中散落正式 `printf` 日志
- 统一通过 logger 封装输出
- 必须记录：配置加载、按键发送、抓帧、识别结果、状态机决策、AI 调用、断言和异常

### 验证

- 已将 logger 关键字、接口建议和计划任务写入文档
- 当前变更尚未提交

### 下一步

- 开始编码时优先实现 `src/common/logger.*`
