# TV 主板自动化测试项目

本项目面向 TV 主板的黑盒自动化测试，目标是把重复、脆弱、依赖人工观察的菜单操作与复位流程收敛成一套可运行、可测试、可维护的工具链。

当前版本已经按最新需求收敛为一个明确的 MVP：

- 使用 `C 语言` 开发主程序，最终交付 `Windows exe`
- 通过 `ini` 文件导入遥控器红外码，适配不同遥控品牌
- 只观察 `一个屏幕`，通过固定机位拍屏识别当前状态
- 主流程由 `规则 + 状态机` 驱动
- `AI` 只在异常、低置信度识别或下一步判断需要辅助时作为外部工具调用

## 当前需求边界

### 本期要做

1. `OSD 菜单自动化`
   - 进入和退出菜单
   - 页面导航
   - 已知弹窗处理
   - 菜单结果断言
2. `工厂复位流程自动化`
   - 进入工厂复位入口
   - 处理确认框
   - 识别复位过程中的关键画面
   - 复位完成后判断是否回到预期默认状态
3. `用户复位流程自动化`
   - 进入用户复位入口
   - 处理确认框
   - 识别复位过程中的关键画面
   - 复位完成后判断是否回到预期默认状态

### 本期不做

- 继电器断电、断上电、步进断电
- 多屏采集或多路视频同步
- 全程依赖 AI 自主决策
- 像素级画质分析
- 未知页面的全自动自由探索

## 推荐技术路线

### 运行时闭环

执行闭环保持简单可控：

1. 加载测试用例 YAML
2. 加载遥控器 `ini`
3. 采集当前屏幕图像
4. 用规则识别当前状态
5. 如果规则足够清楚，按状态机执行下一步
6. 如果识别不清楚或流程出现意外，再调用 AI 辅助判断
7. 输出截图、动作记录和测试结论

### 系统分层

- `配置层`：测试用例、状态词典、弹窗词典、遥控器 ini
- `设备层`：红外发送、单屏拍摄
- `识别层`：页面识别、弹窗识别、简单 OCR、关键状态判定
- `流程层`：状态机、重试策略、恢复策略
- `AI 工具层`：异常场景辅助识别、候选下一步判断
- `结果层`：日志、截图、报告、待复核标记

## AI 的职责

AI 在本项目中不是常驻控制器，而是一个按需调用的工具。

### AI 适合做

- 规则识别置信度过低时辅助分类
- 已知状态之间难以区分时给出候选判断
- 遇到未知弹窗或未知页面时输出人工复核建议
- 根据人工步骤生成结构化测试用例初稿

### AI 不负责

- 直接持续控制整条测试流程
- 代替规则输出最终通过或失败
- 在没有证据和上下文的情况下自由生成动作

## 仓库文档入口

### 核心文档

- `docs/project/01_project_concept.md`：项目概念和边界
- `docs/project/02_project_tasks.md`：开发任务拆解
- `docs/project/03_project_plan.md`：推进计划和里程碑
- `docs/project/04_deliverables.md`：交付和验收标准

### 直接开发文档

- `AGENTS.md`：仓库级开发与协作规范
- `docs/project_execution_log.md`：项目执行日志，用于 AI 和人工恢复上下文
- `docs/superpowers/specs/2026-03-28-single-screen-tv-automation-design.md`：当前需求设计稿
- `docs/superpowers/plans/2026-03-28-single-screen-tv-automation.md`：可直接执行的开发计划

### 配置模板与样例

- `tv_ai_test_project_pack/templates/remote_control_template.ini`
- `tv_ai_test_project_pack/templates/test_case_template.yaml`
- `tv_ai_test_project_pack/templates/popup_dictionary_template.yaml`
- `tv_ai_test_project_pack/templates/state_dictionary_template.yaml`
- `tv_ai_test_project_pack/samples/remote_brand_sample.ini`
- `tv_ai_test_project_pack/samples/osd_menu_case_sample.yaml`
- `tv_ai_test_project_pack/samples/factory_reset_case_sample.yaml`
- `tv_ai_test_project_pack/samples/user_reset_case_sample.yaml`

## 建议阅读顺序

1. 先看 `docs/README.md`，确认当前 MVP 边界
2. 再看 `docs/project/01_project_concept.md`，理解设计原则
3. 再看 `docs/superpowers/specs/2026-03-28-single-screen-tv-automation-design.md`，理解模块与数据结构
4. 最后看 `docs/superpowers/plans/2026-03-28-single-screen-tv-automation.md`，按任务顺序开始开发

## 关于参考资料

- `docs/reference/测试记录表-内部.md`：原始测试记录和背景需求
- `docs/reference/tv_ai_test_project_pack.docx`：原始打包文档

当前真正用于开发收敛的边界，以本文件、`docs/project/` 和 `docs/superpowers/` 下文档为准。
