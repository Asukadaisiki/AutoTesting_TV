# Single-Screen TV Automation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个基于 C 的 Windows exe，支持遥控器 ini 导入、单屏拍摄、规则状态机执行和按需 AI 工具调用。

**Architecture:** 系统由配置加载、统一日志、设备接入、规则识别、流程状态机、AI 适配和报告输出组成。主流程优先使用规则和状态机，AI 只在低置信度或下一步难以判定时提供辅助判断，所有关键节点统一写入日志。

**Tech Stack:** C11、CMake、Windows API、摄像头后端封装、YAML/INI 配置解析、统一 logger 封装、可选 HTTP AI 适配层

---

### Task 1: 搭建工程骨架与 CLI

**Files:**
- Create: `CMakeLists.txt`
- Create: `src/main.c`
- Create: `src/app/app.h`
- Create: `src/app/app.c`
- Create: `src/app/cli.h`
- Create: `src/app/cli.c`
- Create: `src/common/logger.h`
- Create: `src/common/logger.c`
- Create: `tests/test_cli.c`
- Create: `tests/test_logger.c`

- [ ] **Step 1: 写一个失败的 CLI 测试**

```c
#include <assert.h>
#include <string.h>
#include "app/cli.h"

int main(void) {
    const char *argv[] = {
        "tv_auto.exe",
        "--case", "samples/user_reset_case_sample.yaml",
        "--remote", "samples/remote_brand_sample.ini"
    };
    CliOptions opts = {0};
    int rc = cli_parse(5, argv, &opts);
    assert(rc == 0);
    assert(strcmp(opts.case_path, "samples/user_reset_case_sample.yaml") == 0);
    assert(strcmp(opts.remote_path, "samples/remote_brand_sample.ini") == 0);
    return 0;
}
```

- [ ] **Step 2: 运行测试，确认当前失败**

Run: `cmake -S . -B build && cmake --build build && ctest --test-dir build -R test_cli --output-on-failure`

Expected: `FAILED`，提示 `cli_parse` 或相关头文件不存在

- [ ] **Step 3: 写最小 CLI 实现**

```c
typedef struct CliOptions {
    const char *case_path;
    const char *remote_path;
} CliOptions;

int cli_parse(int argc, const char **argv, CliOptions *out_opts);
```

```c
int cli_parse(int argc, const char **argv, CliOptions *out_opts) {
    for (int i = 1; i + 1 < argc; i += 2) {
        if (strcmp(argv[i], "--case") == 0) {
            out_opts->case_path = argv[i + 1];
        } else if (strcmp(argv[i], "--remote") == 0) {
            out_opts->remote_path = argv[i + 1];
        }
    }
    return (out_opts->case_path && out_opts->remote_path) ? 0 : -1;
}
```

- [ ] **Step 4: 补主程序入口和 App 骨架**

```c
int main(int argc, const char **argv) {
    CliOptions opts = {0};
    if (cli_parse(argc, argv, &opts) != 0) {
        return 2;
    }
    return app_run(&opts);
}
```

- [ ] **Step 5: 写一个失败的 logger 测试并补统一日志封装骨架**

```c
#include <assert.h>
#include "common/logger.h"

int main(void) {
    LoggerConfig cfg = {
        .log_dir = "artifacts/logs",
        .enable_console = 0,
        .min_level = LOG_LEVEL_INFO
    };
    assert(logger_init(&cfg) == 0);
    logger_info("test", "logger initialized");
    logger_close();
    return 0;
}
```

```c
typedef struct LoggerConfig {
    const char *log_dir;
    int enable_console;
    int min_level;
} LoggerConfig;

int logger_init(const LoggerConfig *config);
void logger_info(const char *module, const char *fmt, ...);
void logger_warn(const char *module, const char *fmt, ...);
void logger_error(const char *module, const char *fmt, ...);
void logger_close(void);
```

```c
LoggerConfig log_cfg = {
    .log_dir = "artifacts/logs",
    .enable_console = 1,
    .min_level = LOG_LEVEL_INFO
};
if (logger_init(&log_cfg) != 0) {
    return 3;
}
logger_info("app", "application started");
```

- [ ] **Step 6: 重新运行测试**

Run: `cmake --build build && ctest --test-dir build -R "test_cli|test_logger" --output-on-failure`

Expected: `2 tests passed`

- [ ] **Step 7: Commit**

```bash
git add CMakeLists.txt src/main.c src/app/app.h src/app/app.c src/app/cli.h src/app/cli.c src/common/logger.h src/common/logger.c tests/test_cli.c tests/test_logger.c
git commit -m "chore: scaffold c executable, cli, and logger"
```

### Task 2: 实现遥控器 INI 导入

**Files:**
- Create: `src/config/remote_ini.h`
- Create: `src/config/remote_ini.c`
- Create: `tests/test_remote_ini.c`
- Modify: `src/app/app.c`

- [ ] **Step 1: 写一个失败的遥控器配置测试**

```c
#include <assert.h>
#include <string.h>
#include "config/remote_ini.h"

int main(void) {
    RemoteConfig cfg = {0};
    int rc = remote_ini_load("tv_ai_test_project_pack/samples/remote_brand_sample.ini", &cfg);
    assert(rc == 0);
    assert(strcmp(cfg.brand, "PILOT-REMOTE-A") == 0);
    assert(strcmp(remote_ini_get_code(&cfg, "MENU"), "0x00A1") == 0);
    return 0;
}
```

- [ ] **Step 2: 运行测试，确认当前失败**

Run: `cmake --build build && ctest --test-dir build -R test_remote_ini --output-on-failure`

Expected: `FAILED`，提示 `remote_ini_load` 未实现

- [ ] **Step 3: 写最小 INI 结构和查询接口**

```c
#define REMOTE_KEY_LIMIT 64

typedef struct RemoteKey {
    char name[32];
    char code[32];
} RemoteKey;

typedef struct RemoteConfig {
    char brand[64];
    char protocol[32];
    RemoteKey keys[REMOTE_KEY_LIMIT];
    int key_count;
} RemoteConfig;

int remote_ini_load(const char *path, RemoteConfig *out_cfg);
const char *remote_ini_get_code(const RemoteConfig *cfg, const char *key_name);
```

- [ ] **Step 4: 在 App 启动时加载并校验遥控器配置**

```c
RemoteConfig remote = {0};
if (remote_ini_load(opts->remote_path, &remote) != 0) {
    logger_error("config", "failed to load remote ini: %s", opts->remote_path);
    return APP_ERR_REMOTE_CONFIG;
}
if (remote_ini_get_code(&remote, "MENU") == NULL) {
    logger_error("config", "required key missing: MENU");
    return APP_ERR_REMOTE_MISSING_KEY;
}
logger_info("config", "remote ini loaded, brand=%s", remote.brand);
```

- [ ] **Step 5: 重新运行测试**

Run: `cmake --build build && ctest --test-dir build -R "test_cli|test_remote_ini" --output-on-failure`

Expected: `2 tests passed`

- [ ] **Step 6: Commit**

```bash
git add src/config/remote_ini.h src/config/remote_ini.c src/app/app.c tests/test_remote_ini.c
git commit -m "feat: add remote ini loading"
```

### Task 3: 接入单屏拍摄与截图输出

**Files:**
- Create: `src/devices/camera_capture.h`
- Create: `src/devices/camera_capture.c`
- Create: `src/report/screenshot_store.h`
- Create: `src/report/screenshot_store.c`
- Create: `tests/test_screenshot_store.c`
- Modify: `src/app/app.c`

- [ ] **Step 1: 写一个失败的截图保存测试**

```c
#include <assert.h>
#include "report/screenshot_store.h"

int main(void) {
    const char *path = screenshot_build_path("artifacts", "before_case", 1);
    assert(path != NULL);
    assert(strstr(path, "before_case") != NULL);
    return 0;
}
```

- [ ] **Step 2: 运行测试，确认当前失败**

Run: `cmake --build build && ctest --test-dir build -R test_screenshot_store --output-on-failure`

Expected: `FAILED`

- [ ] **Step 3: 先实现截图路径和保存接口**

```c
typedef struct FrameBuffer {
    unsigned char *data;
    int width;
    int height;
    int channels;
} FrameBuffer;

int camera_capture_open(void);
int camera_capture_grab(FrameBuffer *out_frame);
void camera_capture_close(void);
const char *screenshot_build_path(const char *root_dir, const char *label, int seq_no);
```

- [ ] **Step 4: 在 App 中串起拍图和首帧留证**

```c
FrameBuffer frame = {0};
if (camera_capture_open() != 0) {
    logger_error("camera", "failed to open camera");
    return APP_ERR_CAMERA_OPEN;
}
if (camera_capture_grab(&frame) != 0) {
    logger_error("camera", "failed to grab frame");
    return APP_ERR_CAMERA_GRAB;
}
logger_info("camera", "frame captured: %dx%d", frame.width, frame.height);
report_save_frame("before_case", &frame);
```

- [ ] **Step 5: 重新运行测试**

Run: `cmake --build build && ctest --test-dir build -R "test_cli|test_remote_ini|test_screenshot_store" --output-on-failure`

Expected: `3 tests passed`

- [ ] **Step 6: Commit**

```bash
git add src/devices/camera_capture.h src/devices/camera_capture.c src/report/screenshot_store.h src/report/screenshot_store.c src/app/app.c tests/test_screenshot_store.c
git commit -m "feat: add single-screen capture scaffolding"
```

### Task 4: 实现规则识别与状态机

**Files:**
- Create: `src/vision/state_recognizer.h`
- Create: `src/vision/state_recognizer.c`
- Create: `src/planner/state_machine.h`
- Create: `src/planner/state_machine.c`
- Create: `tests/test_state_machine.c`
- Modify: `src/app/app.c`

- [ ] **Step 1: 写一个失败的状态机测试**

```c
#include <assert.h>
#include <string.h>
#include "planner/state_machine.h"

int main(void) {
    PlannerContext ctx = {0};
    planner_init(&ctx, "home_page", "settings_home");
    planner_on_state(&ctx, "home_page", 0.95);
    assert(strcmp(planner_next_action(&ctx), "MENU") == 0);
    return 0;
}
```

- [ ] **Step 2: 运行测试，确认当前失败**

Run: `cmake --build build && ctest --test-dir build -R test_state_machine --output-on-failure`

Expected: `FAILED`

- [ ] **Step 3: 写最小识别输出与状态机接口**

```c
typedef struct RecognizedState {
    char state_id[64];
    double confidence;
    char source[16];
} RecognizedState;

typedef struct PlannerContext {
    char current_state[64];
    char goal_state[64];
    char next_action[32];
} PlannerContext;

void planner_init(PlannerContext *ctx, const char *initial_state, const char *goal_state);
void planner_on_state(PlannerContext *ctx, const char *state_id, double confidence);
const char *planner_next_action(const PlannerContext *ctx);
```

- [ ] **Step 4: 在 App 中接入“识别 -> 规划 -> 动作”闭环**

```c
RecognizedState state = {0};
state_recognizer_run(&frame, &state);
logger_info("vision", "recognized state=%s confidence=%.2f", state.state_id, state.confidence);
planner_on_state(&planner, state.state_id, state.confidence);
const char *action = planner_next_action(&planner);
logger_info("planner", "next action=%s", action);
ir_send_key(&remote, action);
```

- [ ] **Step 5: 重新运行测试**

Run: `cmake --build build && ctest --test-dir build -R "test_cli|test_remote_ini|test_screenshot_store|test_state_machine" --output-on-failure`

Expected: `4 tests passed`

- [ ] **Step 6: Commit**

```bash
git add src/vision/state_recognizer.h src/vision/state_recognizer.c src/planner/state_machine.h src/planner/state_machine.c src/app/app.c tests/test_state_machine.c
git commit -m "feat: add rule-based state recognition and planner"
```

### Task 5: 实现 AI 工具调用与报告输出

**Files:**
- Create: `src/ai/ai_adapter.h`
- Create: `src/ai/ai_adapter.c`
- Create: `src/report/report_writer.h`
- Create: `src/report/report_writer.c`
- Create: `tests/test_ai_policy.c`
- Modify: `src/app/app.c`

- [ ] **Step 1: 写一个失败的 AI 调用策略测试**

```c
#include <assert.h>
#include "ai/ai_adapter.h"

int main(void) {
    AiPolicy policy = { .low_confidence_threshold = 0.85 };
    assert(ai_should_invoke(&policy, 0.40, 1, 1) == 1);
    assert(ai_should_invoke(&policy, 0.95, 0, 0) == 0);
    return 0;
}
```

- [ ] **Step 2: 运行测试，确认当前失败**

Run: `cmake --build build && ctest --test-dir build -R test_ai_policy --output-on-failure`

Expected: `FAILED`

- [ ] **Step 3: 写最小 AI 触发策略和报告接口**

```c
typedef struct AiPolicy {
    double low_confidence_threshold;
} AiPolicy;

int ai_should_invoke(const AiPolicy *policy, double confidence, int unknown_state, int ambiguous_step);
int ai_request_decision(const char *image_path, const char *context_json, char *response_buf, size_t response_buf_size);
int report_write_json(const char *output_path, const TestReport *report);
```

- [ ] **Step 4: 在 App 中只在必要节点调用 AI，并记录结果**

```c
if (ai_should_invoke(&policy, state.confidence, state_is_unknown(&state), planner_is_ambiguous(&planner))) {
    logger_warn("ai", "invoking ai fallback, confidence=%.2f", state.confidence);
    ai_request_decision(image_path, context_json, response_buf, sizeof(response_buf));
    report_append_ai_record(&report, response_buf);
    logger_info("ai", "ai response recorded");
}
```

- [ ] **Step 5: 重新运行全量测试**

Run: `cmake --build build && ctest --test-dir build --output-on-failure`

Expected: `All tests passed`

- [ ] **Step 6: Commit**

```bash
git add src/ai/ai_adapter.h src/ai/ai_adapter.c src/report/report_writer.h src/report/report_writer.c src/app/app.c tests/test_ai_policy.c
git commit -m "feat: add ai fallback and report generation"
```

### Task 6: 对齐样例配置与开发入口

**Files:**
- Modify: `README.md`
- Create: `docs/README.md`
- Modify: `tv_ai_test_project_pack/templates/test_case_template.yaml`
- Modify: `tv_ai_test_project_pack/templates/popup_dictionary_template.yaml`
- Modify: `tv_ai_test_project_pack/samples/osd_menu_case_sample.yaml`
- Modify: `tv_ai_test_project_pack/samples/factory_reset_case_sample.yaml`
- Modify: `tv_ai_test_project_pack/samples/user_reset_case_sample.yaml`
- Modify: `tv_ai_test_project_pack/samples/remote_brand_sample.ini`

- [ ] **Step 1: 对照实现检查字段是否完全一致**

```text
检查字段：scope、allowed_actions、ai_policy、evidence_requirements、remote keys
要求：文档字段与代码结构体字段一一对应
```

- [ ] **Step 2: 手动跑一次样例入口**

Run: `build\\tv_auto.exe --case tv_ai_test_project_pack\\samples\\osd_menu_case_sample.yaml --remote tv_ai_test_project_pack\\samples\\remote_brand_sample.ini`

Expected: 程序能启动、加载配置、输出首帧截图或日志占位

- [ ] **Step 3: 补 README 的运行说明**

```text
写清楚：根目录 README 作为导航页，docs/README.md 作为完整说明页；
同时补齐构建命令、运行命令、输入文件、输出目录、AI 触发条件
```

- [ ] **Step 4: 重新执行完整校验**

Run: `cmake --build build && ctest --test-dir build --output-on-failure`

Expected: `All tests passed`

- [ ] **Step 5: Commit**

```bash
git add README.md docs/README.md tv_ai_test_project_pack/templates/test_case_template.yaml tv_ai_test_project_pack/templates/popup_dictionary_template.yaml tv_ai_test_project_pack/samples/osd_menu_case_sample.yaml tv_ai_test_project_pack/samples/factory_reset_case_sample.yaml tv_ai_test_project_pack/samples/user_reset_case_sample.yaml tv_ai_test_project_pack/samples/remote_brand_sample.ini
git commit -m "docs: align samples and development entry"
```

## Self-Review

### Spec coverage

- `C + exe`：Task 1 覆盖
- `统一日志封装`：Task 1 覆盖
- `INI 红外导入`：Task 2 覆盖
- `单屏拍摄`：Task 3 覆盖
- `规则状态机`：Task 4 覆盖
- `AI 工具调用`：Task 5 覆盖
- `文档与样例一致`：Task 6 覆盖

### Placeholder scan

- 本计划未使用 `TBD`、`TODO` 或“后续再补”类占位语
- 每个任务均给出文件路径、测试入口和提交边界

### Type consistency

- `CliOptions`、`RemoteConfig`、`RecognizedState`、`PlannerContext`、`AiPolicy` 在任务间保持一致

Plan complete and saved to `docs/superpowers/plans/2026-03-28-single-screen-tv-automation.md`. Two execution options:

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

Which approach?
