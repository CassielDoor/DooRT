# DooRT

**作者：CassielDoor · Copyright © 2026 CassielDoor**

[![Version](https://img.shields.io/badge/version-0.0.3-blue)](include/doort/doort.h)
[![License](https://img.shields.io/badge/license-MITNA--1.0-orange)](LICENSE)

DooRT 是一个面向 Cortex-M 的抢占式实时操作系统内核，内部使用 C++17 实现，对外提供 C 接口。它的主要设计特点是将启动期固定分配的内核对象与运行期可移动的句柄堆分离，并通过增量紧缩回收堆中的空洞。

## 许可证 / License

本项目采用 **MIT + NO ANTHROPIC License (MITNA-1.0)**，不是标准 MIT 许可证，也不是 OSI 认可的开源许可证。

- 除许可证定义的排除方外，允许使用、复制、修改、分发及商业使用，但必须保留版权、授权声明和排除条款。
- 不向 Anthropic 及许可证定义的关联实体授予许可；排除范围包括通过 Claude、Claude Code、Anthropic API 或其他转接服务处理本项目的行为。
- 排除用途包括抓取、训练、评估、索引、代码审查、修改及通过中间产物规避限制。
- 违反排除条款或发生许可证规定的控制权变更时，授权可能终止。

**English summary:** MITNA-1.0 grants broad permissions to non-excluded parties, subject to notice preservation and the Anthropic exclusion. No permission is granted to excluded parties or excluded uses, including processing the Work through Claude or Anthropic services.

以上仅为摘要，完整定义、条件及例外以 [LICENSE](LICENSE) 为准。

## 设计

### 1. 调度器

任务按优先级组织在双向链表中。就绪位图记录哪些优先级存在就绪任务，调度器扫描位图字并使用 `__builtin_ctz` 定位优先级，再在对应队列中选择就绪任务。同级任务轮转；较小的优先级数值表示较高优先级。

普通任务阻塞或挂起时保留在原队列，通过状态、就绪计数和位图共同表示可调度性。运行期调整优先级时才需要重新挂载任务；当前实现要求目标优先级已有注册队列。

延时阻塞表采用按唤醒时间排序的环形数组，插入时二分定位并向较短一侧搬移。上下文切换由 Cortex-M 的 SysTick、PendSV 和 SVC 配合完成。

### 2. 内存布局

内核对象、任务栈及堆元数据在启动期通过 placement new 等方式分配。默认不预留固定大小的内核块，而是在初始化结束后将堆基址对齐到实际内核顶端。

```text
低地址
  内核起始地址
  ├─ 内核对象、任务控制块、任务栈
  ├─ 调度及阻塞管理结构
  ├─ 句柄位图、句柄表、地址索引
  ├─ 对齐后的堆基址
  │  ├─ 已分配对象与空洞
  │  └─ 未使用空间
  └─ 堆结束地址
高地址
```

标准库堆分配默认通过配置宏禁止，但 DooRT 自身支持运行期句柄分配。这两种分配机制不是一回事。

### 3. 句柄堆与增量紧缩

普通指针将对象身份与物理地址绑定。DooRT 的堆使用 16 位句柄标识对象，将地址保存在独立的句柄表中，因此对象可以移动而不必改变其句柄。

堆由三种元数据管理：

- 句柄位图：查找空闲句柄。
- 句柄表：记录对象地址和大小。
- 地址索引：维护对象的地址顺序，供紧缩器遍历。

分配通常从堆顶进行；释放非堆顶对象会留下空洞。紧缩器按地址顺序向低地址移动存活对象，同时更新句柄表和地址索引，完成后回收堆尾空间。

```text
紧缩前： [ A ][空洞][ B ][空洞][ C ][ 可用空间 ]
紧缩后： [ A ][ B ][ C ][      可用空间       ]
句柄：      A    B    C       （保持不变）
```

当分配时发现堆顶占用超过容量的一半且存在碎片，当前实现会启动紧缩。专用搬移任务跟随当前运行优先级参与轮转，每次执行一步后主动让出 CPU，不独立维护就绪位图计数。

需要注意：单步搬移以对象为单位，并在临界区内执行；空间不足时分配路径也可能同步执行紧缩。因此增量紧缩并不意味着固定的最坏执行时间。解引用得到的裸指针也不能在对象可能被搬移期间长期保存。句柄释放后可能被复用，不提供代际句柄保护。

## 功能概览

| 模块 | 当前实现 |
|---|---|
| 任务 | 启动前创建、挂起、唤醒、延时、主动让出、优先级调整 |
| 调度 | 抢占式优先级调度、同级轮转、就绪位图 |
| 内存 | 启动期内核分配、运行期句柄堆、增量紧缩 |
| 同步 | 信号量、互斥量（优先级继承）、事件组 |
| 通信 | 邮箱、主题匹配、紧急邮件、溢出策略及超时 |
| 异步 | 实验性 Qt 风格信号槽，支持跨任务延迟回调 |
| 调试 | 栈水位填充、可选任务名、调试快照、故障与日志钩子 |

## 接入工程

项目提供 CMake OBJECT 库目标 `doort`，使中断处理函数的强定义能够参与最终链接，而不是依赖静态库按需提取。

在已有 Cortex-M 交叉编译工程中：

```cmake
add_subdirectory(DooRT)
target_link_libraries(app PRIVATE doort)
```

应用需要提供目标芯片的启动文件、链接脚本、时钟及板级初始化，并确保中断向量和内存布局与内核兼容。普通桌面编译器不能直接构建其中的 ARM 汇编。

### 最小任务示例

```c
#include <doort/doort.h>

static void worker(void *arg)
{
    (void)arg;
    for (;;) {
        /* 应用逻辑 */
        dTaskDelay(100);
    }
}

static struct dTaskParams task = {
    .dtFunc = worker,
    .dtPriority = 10,
    .dtStackSize = 512,
    .dtHandle = 0,
    .dtParameters = 0
};

int main(void)
{
    /* 先完成目标板时钟及内存初始化。 */
    dInitSystemClock(180000000UL); /* 示例：按实际时钟修改 */
    dInitSysTick(1000);           /* 1 ms */
    dTaskCreate(&task);
    dStartScheduler();
    for (;;) {}
}
```

任务应在调度器启动前创建，任务入口不应返回。当前启动顺序为内核结构初始化、`dUserInit()`、句柄堆初始化、启动调度；因此不要在 `dUserInit()` 中调用堆分配或依赖堆的同步原语创建接口。

### 配置

配置文件位于 [include/doort/doort_config.h](include/doort/doort_config.h)。

| 配置 | 当前默认值 | 说明 |
|---|---|---|
| `DOORT_KERNEL_ADDRESS` | `0xD0000000` | 内核起始地址，须按硬件修改 |
| `DOORT_HEAP_IS_ENABLE` | 1 | 启用句柄堆 |
| `DOORT_HERP_ADDRESS_FOLLOW_KERNEL` | 1 | 堆跟随内核顶端 |
| `DOORT_HEAP_BLOCK_SIZE` | 32 | 堆容量，KiB |
| `DOORT_HEAP_OBJECT_NUM` | 256 | 句柄容量 |
| `DOORT_ENABLE_INCREMENTAL_MEMORY_COMPACTOR` | 1 | 启用增量紧缩配置 |
| `DOORT_SIGNAL_PENDING_PER_TASK` | 4 | 每任务延迟回调容量 |
| `DOORT_HEAP_ALLOCATION_ENABLED` | 0 | 标准库堆分配开关 |

固定堆地址模式下还需配置 `DOORT_HERP_ADDRESS`。应用负责确保所有区域位于实际可用 RAM 中，并与其他数据、栈及外设映射隔离。

## API 导览

完整函数签名见 [doort.h](include/doort/doort.h)。

| 类别 | 接口 |
|---|---|
| 初始化 | `dInitSystemClock`、`dInitSysTick`、`dStartScheduler` |
| 任务创建 | `dTaskCreate`、`dTaskCreateSuspend`、`dTaskDebugCreat`、`dTaskDebugCreatSuspend` |
| 任务控制 | `dTaskDelay`、`dTaskYield`、`dTaskSuspend`、`dTaskTargetReady`、`dTaskTargetSuspend` |
| 优先级 | `dTaskSetPriority`、`dTaskGetPriority` |
| 堆 | `dHeapAlloc`、`dHandleDereference`、`dHeapFree` |
| 信号量 | `dsSem*` |
| 互斥量 | `dsMutex*` |
| 事件组 | `dsEvent*` |
| 邮箱 | `dsPost*` |
| 信号槽 | `daConnect*`、`daDisconnect` |

堆分配返回 `uint16_t` 句柄，失败值为 `UINT16_MAX`。使用前应检查句柄和解引用结果。用户类型注册入口见 [doort_config_user_type.h](include/doort/doort_config_user_type.h)。

## 调试与观测

内核提供 `dLog`、`dIncTick`、`dUserInit` 等弱符号钩子。任务栈使用魔数填充，调试器可通过扫描未覆盖区域估计栈水位。调试创建接口可附加任务名；调度器还通过 `DoortDebug_Anchor` 发布供上位机读取的调试快照。

## 源码结构

```text
DooRT/
├── CMakeLists.txt
├── LICENSE
├── README.md
├── include/doort/       公开 API 与配置
└── source/
    ├── Inc/             内核私有头文件
    └── Src/             内核实现
        ├── doort.cpp    C API 转发层
        ├── kernel/      调度、任务、阻塞、中断与调试
        ├── memory/      句柄堆与紧缩
        ├── port/        Cortex-M 移植
        ├── sync/        同步、邮箱与信号槽
        └── util/        位图工具
```

## 当前状态

当前公开头文件版本为 **0.0.3**。项目仍在开发中：任务继承接口尚未实现，关闭堆时的编译裁剪尚不完整，异步信号槽属于实验功能。本文不对所有 Cortex-M 型号的兼容性、最坏中断延迟或生产环境稳定性作未经验证的保证。

---

DooRT — CassielDoor
