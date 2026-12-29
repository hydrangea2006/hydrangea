# Hydrangea OS

基于 RISC-V 的实验性操作系统内核，长期目标是实现一个小型类 Unix 系统。

## 📚项目简介
Hydrangea 是一个从零开始编写的类Unix系统，这个项目是本人从大二刚开始接触计算机组成与计算机系统时便想尝试的项目，关于计算机系统的各种活动，感觉都是很有意思的东西，所以趁着现在大三开始准备，看下大三大四穿插着考研能不能完成并作为毕业项目，如果不能，应该我也会继续完成，如果能完成，看下能不能迁移到x86-64上，当然这都是后话了

## 开发环境

- 平台：QEMU virt（单核 RV64）
- 固件：OpenSBI（M 模式），内核运行于 S 模式
- 语言：C、RISC-V 汇编
- 工具：GNU Make、`riscv64-unknown-elf-gcc`、GDB

## 开发计划

### 初试前

- [ ] v0.1 内核启动、链接脚本与构建脚本
- [ ] v0.2 UART、内核日志与简易 Shell
- [ ] v0.3 物理页分配与回收
- [ ] v0.4 异常处理与时钟中断
- [ ] v0.5 内核线程、上下文切换与抢占式时间片轮转调度

### 复试与毕业设计

- [ ] v0.6 等待队列、互斥锁、信号量与生产者消费者实验
- [ ] v0.7 优先级调度、多级反馈队列与调度性能对比
- [ ] v1.0 测试、实验数据与文档整理

### 可选扩展

- [ ] Sv39 页表与虚拟内存
- [ ] 用户态与系统调用
- [ ] 文件系统与管道
- [ ] 多核支持
- [ ] x86-64 移植

## 目录规划

```text
hydrangea/
├── arch/riscv/
│   ├── entry.S           # 启动入口与栈初始化
│   ├── kernel.ld         # 内核链接脚本
│   ├── trap.S            # 陷阱入口与返回
│   ├── swtch.S           # 线程上下文切换
│   ├── sbi.c             # SBI 调用封装
│   ├── timer.c           # 定时器配置
│   └── include/
│       └── riscv.h       # CSR 访问与寄存器定义
├── kernel/
│   ├── main.c            # 内核初始化
│   ├── panic.c           # 致命错误处理
│   ├── printk.c          # 内核日志
│   ├── trap.c            # 异常与中断分发
│   ├── task.c            # 线程创建、退出与状态管理
│   ├── sched/
│   │   ├── sched.c       # 调度入口与运行统计
│   │   ├── rr.c          # 时间片轮转
│   │   ├── priority.c    # 优先级调度
│   │   └── mlfq.c        # 多级反馈队列
│   └── sync/
│       ├── wait.c        # 等待队列与唤醒
│       ├── mutex.c       # 互斥锁
│       └── semaphore.c   # 信号量
├── mm/
│   ├── page.c            # 物理页分配与回收
│   ├── heap.c            # 内核堆（可选）
│   └── vm.c              # Sv39 页表与地址映射（可选）
├── drivers/
│   ├── uart.c            # 串口收发
│   └── console.c         # 控制台输入输出
├── include/
│   ├── types.h           # 基础类型
│   ├── kernel.h          # 内核公共接口
│   ├── task.h            # 线程控制块与线程接口
│   ├── sched.h           # 调度策略接口
│   ├── sync.h            # 同步原语
│   └── mm.h              # 内存管理接口
├── lib/
│   ├── string.c          # 字符串与内存操作
│   └── printf.c          # 格式化输出
├── shell/
│   ├── shell.c           # 命令解析与分发
│   └── commands.c        # 内置命令
├── tests/
│   ├── page_test.c       # 物理页分配测试
│   ├── preempt_test.c    # 抢占测试
│   ├── sync_test.c       # 生产者与消费者实验
│   └── sched_bench.c     # 调度性能对比
├── docs/                 # 设计文档与实验记录
├── scripts/              # 调试与测试脚本
├── Makefile              # 编译、链接与 QEMU 启动
├── .gitignore
└── README.md
```
