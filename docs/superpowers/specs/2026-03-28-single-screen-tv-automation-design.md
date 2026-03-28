# 单屏拍摄 TV 自动化 MVP 设计

## 1. 设计目标

本设计面向当前已经确认的需求边界，目标是搭建一套可直接进入开发阶段的 TV 主板自动化测试 MVP。

该 MVP 必须满足以下约束：

- 使用 `C 语言` 实现主程序
- 最终交付 `Windows exe`
- 通过 `ini` 文件导入遥控器品牌和红外键值
- 只观察 `一个屏幕`
- 通过固定机位拍屏识别页面和流程状态
- 主流程由规则和状态机执行
- AI 只作为按需调用的工具

## 2. 已冻结边界

### 2.1 本期范围

- OSD 菜单导航
- 工厂复位流程
- 用户复位流程
- 拍屏采集
- 规则识别
- AI 辅助判断
- 报告与证据留存

### 2.2 本期不做

- 继电器断电
- 多屏同步
- 长时间常驻 AI 控制
- 像素级画质诊断
- 未知页面自由探索

## 3. 模块设计

建议代码目录按职责拆分：

```text
src/
  app/
  common/
  config/
  devices/
  vision/
  planner/
  ai/
  report/
tests/
configs/
samples/
```

各模块职责如下：

### 3.1 `common`

- 提供统一 logger 封装
- 提供运行上下文和通用基础设施

### 3.2 `config`

- 解析测试用例 YAML
- 解析遥控器 ini
- 加载状态词典和弹窗词典
- 对配置做基础校验

### 3.3 `devices`

- 发送红外按键
- 打开摄像头并抓取单帧
- 管理截图保存路径

### 3.4 `vision`

- 根据截图识别当前 `state_id`
- 输出置信度
- 支持关键页面、弹窗和复位进度页识别

### 3.5 `planner`

- 保存当前状态、目标状态、已执行步骤
- 根据规则选择下一步动作
- 在失败时执行恢复动作

### 3.6 `ai`

- 在低置信度、未知状态或下一步候选冲突时调用 AI
- 组装截图、上下文和候选状态
- 记录 AI 返回结果，但不直接越权执行

### 3.7 `report`

- 输出动作轨迹
- 输出关键截图
- 输出 AI 调用记录
- 生成最终测试结论

## 4. 数据结构设计

## 4.1 遥控器 ini

使用一份品牌对应一个 ini 的方式，逻辑键名保持统一，底层码值因品牌不同而变化。

```ini
[meta]
brand = PILOT-REMOTE-A
protocol = nec

[keys]
MENU = 0x00A1
UP = 0x00A2
DOWN = 0x00A3
OK = 0x00A6
BACK = 0x00A7
```

约束：

- 逻辑键名统一用大写英文
- 缺失关键键名时，测试用例不能启动
- 程序需要提供“列出当前可用键”的能力

## 4.2 测试用例 YAML

测试用例只描述目标、允许动作、关键步骤和恢复策略，不直接硬编码长串按键脚本。

```yaml
case_id: RESET-USER-001
scope: user_reset_test
initial_state_id: home_page
goal_state_id: default_home_page
allowed_actions:
  - MENU
  - UP
  - DOWN
  - LEFT
  - RIGHT
  - OK
  - BACK
steps:
  - step_id: step_01
    objective: navigate_to_user_reset_entry
    expected_state_id: user_reset_entry_page
```

约束：

- 测试用例描述目标状态和断言，不描述底层红外码
- 动作列表必须与遥控器 ini 中的逻辑键名一致
- 恢复策略必须显式声明

## 4.3 状态识别结果

识别模块统一输出：

```json
{
  "state_id": "user_reset_confirm_dialog",
  "confidence": 0.93,
  "source": "rules",
  "candidates": ["user_reset_confirm_dialog", "factory_reset_confirm_dialog"]
}
```

## 4.4 日志上下文

日志模块建议统一输出以下上下文：

```json
{
  "ts": "2026-03-28T23:30:00+08:00",
  "level": "INFO",
  "module": "planner",
  "run_id": "RUN-20260328-001",
  "case_id": "RESET-USER-001",
  "step_id": "step_02",
  "state_id": "user_reset_confirm_dialog",
  "action": "OK",
  "message": "planner selected next action"
}
```

约束：

- 业务代码不直接散落 `printf`
- 统一通过 logger 封装输出
- 日志、截图、报告必须能通过 `run_id` 或目录结构关联

## 5. 执行流程

运行时遵循固定闭环：

```text
加载配置
-> 打开拍屏
-> 抓取当前画面
-> 规则识别状态
-> 如果规则置信度足够，按状态机执行下一步
-> 如果置信度不足，调用 AI 辅助
-> 记录证据
-> 到达目标状态后结束
```

### 5.1 AI 调用前置条件

只有满足任一条件才触发 AI：

- 识别置信度低于阈值
- 当前画面命中多个候选状态
- 出现未收录页面或未收录弹窗
- 下一步动作无法由规则唯一决定

### 5.2 AI 输出约束

AI 返回内容必须被限制为结构化建议，例如：

```json
{
  "recommended_state_id": "user_reset_confirm_dialog",
  "recommended_action": "OK",
  "reason": "画面中心存在双按钮确认框，关键词命中“恢复默认设置”"
}
```

流程模块只把 AI 当作建议来源，最终仍要做本地规则校验和动作回写。

### 5.3 日志策略

以下事件必须在 `INFO/WARN/ERROR` 级别落盘：

- 启动和退出
- 配置加载
- 红外按键发送
- 抓帧和截图保存
- 状态识别结果
- 状态机决策结果
- 重试与恢复动作
- AI 调用触发与采纳结果
- 断言通过或失败

以下内容默认只在 `DEBUG` 记录或不记录：

- 逐帧原始画面细节
- 大段 OCR 中间结果
- AI 原始大图或敏感配置

## 6. 识别策略

首版识别只做大状态，不做过细控件级理解。

### 6.1 首批必须识别的状态

- `home_page`
- `settings_home`
- `factory_reset_entry_page`
- `user_reset_entry_page`
- `factory_reset_confirm_dialog`
- `user_reset_confirm_dialog`
- `reset_progress`
- `default_home_page`

### 6.2 首版识别手段

- 关键字 OCR
- 固定区域模板匹配
- 布局特征判断
- 黑屏 / 非黑屏判断

## 7. 验收口径

只有满足以下条件，才能认为 MVP 可以进入开发和验收：

- 文档、样例和模板口径一致
- 开发人员知道要创建哪些模块和配置文件
- 测试人员知道如何提供用例和遥控器 ini
- AI 的职责边界明确，不会接管主流程

## 8. 文档映射

- 项目边界：`docs/README.md`
- 核心范围：`docs/project/01_project_concept.md`
- 开发任务：`docs/project/02_project_tasks.md`
- 推进里程碑：`docs/project/03_project_plan.md`
- 验收口径：`docs/project/04_deliverables.md`
- 实施计划：`docs/superpowers/plans/2026-03-28-single-screen-tv-automation.md`
