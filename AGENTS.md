# AGENTS.md

本文件约束本仓库内的默认开发方式、代码编写规范、日志策略、回答格式和 skill 选择规则。

## 1. 当前开发模式

当前项目不是“让 AI 临场接管一切”的 Agent 模式，而是以下开发模式：

1. `文档驱动`
   - 先以 `docs/README.md`、`docs/project/`、`docs/superpowers/` 为准冻结边界
   - 需求、设计、计划变更要同步改文档
2. `配置驱动`
   - 测试行为尽量写入 YAML、INI、词典、模板
   - 避免把机型、品牌、路径、键值硬编码进程序
3. `规则主导`
   - 运行时主流程由规则和状态机推进
   - AI 只能辅助判断，不能直接代替流程控制和最终裁决
4. `单屏黑盒`
   - 当前版本只看一个屏幕
   - 以拍屏识别、截图留证、动作日志为主
5. `小步迭代`
   - 优先最小改动
   - 一次只解决一个明确问题
   - 每轮变更都要有对应验证

## 2. 代码编写规范

### 2.1 通用要求

- 默认使用 `C11`
- 优先小文件、单一职责
- `.h` 只暴露接口，`.c` 放实现
- 新模块优先成对创建：`xxx.h` + `xxx.c`
- 不直接把业务逻辑塞进 `main.c`
- 避免魔法数字，公共常量优先集中管理
- 避免把品牌、机型、键值、页面名硬编码在执行流程里

### 2.2 错误处理

- 所有对外接口必须返回明确的错误码或布尔结果
- 禁止静默失败
- 遇到失败必须记录上下文，再向上返回
- 错误码命名建议统一为 `APP_ERR_*`、`CFG_ERR_*`、`CAM_ERR_*` 这类前缀

### 2.3 模块边界

建议默认按以下目录组织代码：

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
```

职责要求：

- `app/`：启动、组装、主循环
- `common/`：通用基础设施，例如 logger、时间、路径工具
- `config/`：YAML/INI/词典解析
- `devices/`：红外、摄像头
- `vision/`：规则识别、OCR、模板匹配
- `planner/`：状态机、恢复策略
- `ai/`：AI 调用适配，不放核心流程决策
- `report/`：报告、截图索引、证据输出

## 3. 日志规范

### 3.1 必须有统一 logging 封装

禁止在业务代码里到处直接使用 `printf` 作为正式日志输出。

必须提供统一日志封装，建议位置：

- `src/common/logger.h`
- `src/common/logger.c`

建议至少提供：

```c
int logger_init(const LoggerConfig *config);
void logger_set_run_context(const LogContext *context);
void logger_debug(const char *module, const char *fmt, ...);
void logger_info(const char *module, const char *fmt, ...);
void logger_warn(const char *module, const char *fmt, ...);
void logger_error(const char *module, const char *fmt, ...);
void logger_flush(void);
void logger_close(void);
```

### 3.2 日志级别

- `DEBUG`：调试细节，只在需要定位问题时开启
- `INFO`：正常流程关键节点
- `WARN`：进入降级、重试、低置信度、兜底逻辑
- `ERROR`：执行失败、设备异常、配置错误、关键断言失败

### 3.3 必须记录的内容

以下内容默认要记日志：

- 程序启动与退出
- 配置加载成功与失败
- 遥控器 ini 的品牌、协议、关键键校验结果
- 每次发送红外按键的动作名、时间、结果
- 摄像头打开、抓帧、截图保存结果
- 状态识别结果、置信度、候选状态
- 状态机选择的下一步动作
- 重试、回退、回首页、待复核等恢复动作
- AI 调用触发原因、返回摘要、是否采纳
- 断言通过/失败
- 任何导致流程中断的异常

### 3.4 不应默认记录的内容

以下内容不要无节制地刷日志：

- 每一帧原始图像的完整细节
- 大段 OCR 原始中间结果
- AI 请求中的大图 base64 原文
- 密钥、Token、敏感配置

### 3.5 推荐日志上下文

每条关键日志尽量带上这些上下文字段：

- `run_id`
- `case_id`
- `step_id`
- `state_id`
- `action`
- `retry_count`
- `source`

### 3.6 日志落盘建议

建议每次运行独立目录，例如：

```text
artifacts/<case_id>/<timestamp>/
  logs/run.log
  screenshots/
  report.json
```

日志必须能和截图、报告关联起来，便于复盘。

## 4. 回答格式

仓库内涉及说明、总结、交付时，默认使用中文。

当回答开发类请求时，优先采用以下结构：

- `Summary`
- `Changes`
- `How to run`
- `Tests`
- `Notes`

当用户提出需求变更时，先做两件事：

1. 复述需求
2. 指出关键不确定点

当信息足够时，直接修改文档或代码，不要只停留在建议层。

## 5. Skill 选择规则

如果当前环境可用 skill，默认按下面规则选择：

- 需求澄清、设计收敛、架构调整：`brainstorming`
- 已有 spec 后拆实施任务：`writing-plans`
- 开始实现功能或修复缺陷前：`test-driven-development`
- 遇到错误、失败、异常行为：`systematic-debugging` 或 `debug-minfix`
- 宣称完成、修复成功、准备提交前：`verification-before-completion`
- 需要收尾并准备合并：`requesting-code-review` 或 `finishing-a-development-branch`

规则：

- skill 一旦适用，就优先使用
- skill 之间冲突时，以用户要求和仓库文档边界为准
- 不能为了省事跳过验证类 skill

## 6. 文档同步规则

以下情况必须同步更新文档：

- 项目范围变化
- 模块边界变化
- 配置格式变化
- 日志策略变化
- AI 调用策略变化

至少需要检查：

- `docs/README.md`
- `docs/project_execution_log.md`
- `docs/project/`
- `docs/superpowers/specs/`
- `docs/superpowers/plans/`

## 6.1 项目执行日志

仓库必须维护一份持续追加的项目执行日志：

- `docs/project_execution_log.md`

用途：

- 记录本轮做了什么
- 记录关键决定和原因
- 记录影响了哪些文件
- 记录验证结果和下一步
- 让后续 AI 和人工快速恢复上下文

记录规则：

- 仅记录“有实际推进价值”的变更，不记录空泛对话
- 每次非 trivial 的文档或代码改动后都应追加
- 优先写“结论 + 影响 + 下一步”，不要写大段流水账
- 如存在 commit，写明 commit id
- 如未提交，写明当前处于未提交状态

## 7. 当前项目特别约束

- 当前版本不做继电器断电
- 当前版本只看一个屏幕
- AI 是工具，不是主控
- false-pass 风险高于 false-fail 风险
- 低置信度结果默认进入待复核，不直接判通过
