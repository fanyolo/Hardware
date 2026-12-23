# 五级流水线 RISC CPU 体系结构设计

基于 Verilog HDL 设计并验证一套自定义 RISC16 处理器。处理器采用 16 位定长指令、32 位数据通路和 32 个通用寄存器，通过五级流水、数据旁路和控制流冲刷提升连续执行能力，并在 FPGA 上集成存储器与 UART 完成板级验证。

![处理器体系结构](./体系结构图.jpg)

- 规划 IA、IF、DC、EX、WB 五级流水结构，并增加 WBXX 暂存级扩展旁路覆盖范围。
- 设计 16 位定长指令编码，支持算术逻辑、移位、立即数、加载/存储、条件分支、跳转和 WAIT 等指令。
- 针对 RAW 数据相关实现 DC/EX 两级旁路选择，覆盖 ALU 输入、访存地址与存储数据路径。
- 针对分支和跳转引入 PC 选择与 IF/DC 冲刷机制，清除错误路径指令。
- 采用分离式指令/数据存储器接口，避免取指与数据访存争用。

![处理器体系结构](./体系结构.png)



## 技术实现

| 模块 | 实现内容 |
| --- | --- |
| 指令通路 | PC 顺序更新、相对分支、绝对跳转、复位入口与 WAIT 冻结 |
| 数据通路 | 32 位寄存器堆、ALU、加载/存储接口、写回选择 |
| 流水控制 | IFDC、DCEX、EXWB、WBXX 级间寄存器及控制信号对齐 |
| 冒险处理 | EXWB/WBXX 数据前递与控制转移冲刷 |
| 系统集成 | InstRAM、DataRAM、总线与 UART 收发模块 |

## 验证结果

- 使用 ModelSim 搭建测试平台，运行指令序列并通过波形核对取指、译码、执行和写回过程，测试平台输出 `Simulation completely successful`。
- 在 FPGA 工程中集成 RISC16、InstRAM、DataRAM、BUS 与 UART；通过 4800 baud、8N1 串口发送 `00` 至 `0F`，处理器完成逐字节加 4 并按顺序回传。

![ModelSim仿真波形](./simulation/波形1.png)

![ModelSim仿真波形](./simulation/波形2.png)

## 技术栈

Verilog HDL、Quartus II、ModelSim、FPGA、UART、RTL 仿真

## 目录说明

- `RISC16/RISC16.v`：处理器核心 RTL。
- `simulation/`：测试平台、存储器模型、仿真工程和波形截图。
- `FPGA/`：UART、总线、片上存储器及 FPGA 集成文件。
- `instruction set.doc`：指令集说明。

