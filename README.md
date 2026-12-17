# RISC-V 处理器设计与验证

本项目整理《数字逻辑与计算机组成》课程中从运算部件到五级流水线的实验。三套 32 位处理器共用相同的汇编程序和输入数据，适合逐条观察指令的执行过程，也可以用来比较软件改写和硬件优化各自节省的周期。

[课程内容](#课程内容) · [目录结构](#目录结构) · [课程实验导航](#课程实验导航) · [快速入门](#快速入门) · [实测结果](#公共程序与周期数)

## 课程内容

实验从组合逻辑与时序逻辑出发，逐步构建能取指、译码、执行、访存和写回的处理器。项目覆盖实验四、五、六、八，保留了单周期、M 段判定流水线和 EX 段判定流水线三种实现。

| 学习阶段 | 核心内容 | 学习目标 |
|---|---|---|
| 运算部件 | 全加器、进位逻辑、移位器、ALU | 解释同一套运算部件如何实现加减、比较和移位 |
| 存储器与数据通路 | 寄存器堆、按字节编址的 RAM、立即数扩展 | 从指令推导操作数来源、有效地址和写回位置 |
| 单周期处理器 | 硬布线控制、指令译码、下一 PC | 给定一条指令，预测一个周期后的状态变化 |
| 五级流水线 | 流水段寄存器、转发、阻塞、冲刷 | 判断指令之间的相关性，分析停顿与错误路径的代价 |

共同设计目标为 RV32I 中的 [37 条整数指令](docs/single-cycle.md#指令范围)。课程程序使用 `ecall` 作为停机标记。公共程序测试范围见[指令覆盖](docs/evaluation.md#指令覆盖)。

## 目录结构

~~~text
RISC-V-CPU-Logisim/
├── README.md
├── circuits/
│   ├── single-cycle.circ          # 单周期
│   ├── pipeline-basic.circ        # 五级流水线，M 段判定
│   └── pipeline-optimized.circ    # 五级流水线，EX 段判定
├── programs/
│   ├── selftest/                  # 综合指令自检
│   ├── cumsum/                    # 原始循环与优化循环
│   └── bubble-sort/               # 有符号整字冒泡排序
│       └── data/                  # 四个字节组的初始数据
└── docs/
    ├── single-cycle.md
    ├── pipeline.md
    ├── debugging.md
    └── evaluation.md
~~~

程序目录中的 `.asm` 为汇编源码，`.hex` 为 Logisim 镜像。排序程序的 `bubble-sort.hex` 装入指令 ROM，`data/ram0.hex` 至 `ram3.hex` 分别装入数据 RAM。

| 技术文档 | 主要内容 |
|---|---|
| [单周期处理器](docs/single-cycle.md) | 部件接口、指令范围、控制信号、寻址与写回 |
| [五级流水线](docs/pipeline.md) | 流水段划分、数据冒险、控制冒险与两版电路对照 |
| [调试手记](docs/debugging.md) | 自检编号、错误定位、修正方法与复验 |
| [功能验证与性能分析](docs/evaluation.md) | 镜像生成、输入准备、预期结果、周期推导与验证边界 |

## 课程实验导航

实验四、五的部件集成在 CPU 内，可直接从子电路列表打开。实验六使用单周期电路，8.1 和 8.2 使用基础流水线，8.3 使用优化流水线。公共程序的寄存器、访存宽度和检查编号可能与原实验不同。

| 实验 | 阅读入口 | 建议检查 |
|---|---|---|
| 四 · 运算部件 | [ALU 与加法器](docs/single-cycle.md) | 追踪进位，比较负数的逻辑右移与算术右移 |
| 五 · 存储与数据通路 | [RegFile 与 DataRAM](docs/single-cycle.md) | 观察 x0 的读数和地址低两位对字节组的选择 |
| 6.1 · 控制器 | [译码与控制](docs/single-cycle.md#译码与控制) | 列出 lw、sw、beq 的写使能，区分集成版额外的 Halt 输出 |
| 6.2 · CPU 集成 | [综合自检](programs/selftest/selftest.asm) | 沿 `main` 追踪写回和下一 PC，核对 x3、x10 及缓冲区 |
| 6.3 · 累加和 | [原始循环](programs/cumsum/baseline.asm) | 输入 100，检查字节地址 4 处是否得到 5050 |
| 6.4 · 冒泡排序 | [排序源码](programs/bubble-sort/bubble-sort.asm)和[初始数据](programs/bubble-sort/data/) | 检查有符号整字升序，特别注意前三个负数 |
| 6.5 · 独立指令测试 | [验证范围与停机约定](docs/evaluation.md#指令覆盖) | 区分独立测试的结束字和公共程序的 ecall |
| 8.1 · 流水线集成 | [流水线导读](docs/pipeline.md)、[综合自检](programs/selftest/selftest.asm) | 找到 `lw x31,4(x4)` 和紧随的 `bne`，观察阻塞与转发 |
| 8.2 · 循环优化 | [原始循环](programs/cumsum/baseline.asm)、[优化循环](programs/cumsum/optimized.asm) | 固定硬件和输入，对照两版循环末尾的跳转，解释 710 拍与 609 拍的差距 |
| 8.3 · 跳转前移与排序 | [跳转判定](docs/pipeline.md)、[排序程序](programs/bubble-sort/bubble-sort.asm) | 对比两版排序的 596 拍和 527 拍。跟踪成立的 bge，检查两个错误路径上的 sw 是否都被冲刷 |

## 快速入门

验证环境为 **Logisim-ITA 2.16.1.3**。可直接加载已有镜像。需要重新汇编时使用 RARS 1.6，其他 Logisim 版本的兼容性尚未验证。

| Logisim 电路 | 适合观察的内容 | 设计导读 |
|---|---|---|
| [single-cycle.circ](circuits/single-cycle.circ) | 寄存器、ALU、访存与单周期写回 | [从地址计算到写回](docs/single-cycle.md) |
| [pipeline-basic.circ](circuits/pipeline-basic.circ) | 五级流水线、转发、阻塞，在 M 段判定跳转 | [流水线如何处理相关性](docs/pipeline.md) |
| [pipeline-optimized.circ](circuits/pipeline-optimized.circ) | 在 EX 段判定跳转，观察冲刷范围的变化 | [比较两种判定时机](docs/evaluation.md) |

1. 打开上表任一电路，进入 `main`。三份电路内嵌的程序不同，请在指令 ROM 的右键菜单中加载 [selftest.hex](programs/selftest/selftest.hex)，核对首字 `80000037`。
2. 将 `Init Addr` 设为 0。两版流水线还要将 `BPEn` 和 `BP.PC` 置 0。保持 `ReSet=1`，让 `clk` 完成一个周期，再释放复位。
3. 自检使用全零 RAM。改跑累加和或排序时，在复位后按[数据准备](docs/evaluation.md#数据准备)装入 RAM，随后直接运行。
4. 驱动时钟到 `Halt` 或 `halt` 首次变为 1。自检成功时 PC（流水线看 WB.PC）为 `0x194`，沿运行中的 `IDU → RegFile` 查看 x10，应为 `0x00C0FFEE`。若为 `0xDEADDEAD`，记下 x3，查阅[调试手记](docs/debugging.md)。

## 公共程序与周期数

| 程序 | 汇编源码 | ROM 镜像 | 单周期 | 基础流水线 M | 优化流水线 EX |
|---|---|---|---:|---:|---:|
| 综合自检 | [selftest.asm](programs/selftest/selftest.asm) | [selftest.hex](programs/selftest/selftest.hex) | 152 | 194 | 183 |
| 原始累加和 | [baseline.asm](programs/cumsum/baseline.asm) | [baseline.hex](programs/cumsum/baseline.hex) | 405 | 710 | 610 |
| 优化累加和 | [optimized.asm](programs/cumsum/optimized.asm) | [optimized.hex](programs/cumsum/optimized.hex) | 307 | 609 | 510 |
| 有符号冒泡排序 | [bubble-sort.asm](programs/bubble-sort/bubble-sort.asm) | [bubble-sort.hex](programs/bubble-sort/bubble-sort.hex) | 340 | 596 | 527 |

12 组均通过。表中为首次停机时的十进制周期数。累加和输入为 100，排序使用十个有符号整字。以优化循环为例，跳转判定前移后节省 99 拍，对应 99 次成立的回跳。实际运行时间还取决于时钟周期，详见[周期分析](docs/evaluation.md#周期分析)。
