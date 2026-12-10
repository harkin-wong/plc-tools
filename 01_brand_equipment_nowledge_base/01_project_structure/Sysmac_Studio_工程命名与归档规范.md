# Sysmac Studio 工程命名与归档规范

这份规范解决四件事：程序里的变量和 FB 怎么起名、导出的工程包怎么命名、项目文件夹怎么分、每次改动记在哪里。适用对象是欧姆龙 NJ/NX 平台（Sysmac Studio）的整机项目，库工程与 IAG 画面组件同样覆盖。

四条总原则，后面所有条目都是它们的展开：**全小写蛇形、禁空格禁中文**；**名词在前、修饰在后、信号类型放末尾**；**同一概念全程一个词**（程序里叫 `tray_loader`，归档文件名和目录里也必须是 `tray_loader`）；**不覆盖旧版本**，每次导出都是新文件。

# 变量与程序对象命名

Sysmac Studio 的变量名最终会出现在 HMI、EtherCAT 从站映射、Sysmac Studio 的交叉引用表和客户的技术文档里，命名一旦散开，后期排查只能靠猜。下面这套规则按 IEC 61131\-3 的标识符限制设计，不用中文、不用连字符、不用空格，可以直接贴进 ST 编辑器。

## 命名法分配

|对象|命名法|示例|
|---|---|---|
|**变量 / IO / 内部标记**|snake\_case 全小写|`auto_mode_req`、`clamp_cylinder_done`|
|**FB 功能块**|PascalCase，前缀 `FB_`|`FB_Mode_Control`、`FB_Axis_Jog`|
|**FC 函数**|PascalCase，前缀 `FC_`|`FC_Limit_Check`|
|**UDT 结构体**|`udt_` \+ snake\_case|`udt_axis_status`|
|**ENUM 枚举**|`enum_` \+ snake\_case，成员全大写|`enum_device_state` / `STATE_IDLE`|
|**常量**|全大写 SNAKE\_CASE|`MAX_SPEED`、`TIMEOUT_DELAY`|
|**轴 / 从站实例名**|snake\_case，功能在前、序号在后|`axis_x`、`ec_slave_io_01`|

## 信号后缀：统一语义，最值得坚持的一条

后缀固定下来，读变量名不用看注释就知道它是请求、是状态、还是反馈。这套后缀在整个工程里只允许一套，不允许出现 `_enable` 和 `_en` 混用。

|后缀|含义|示例|
|---|---|---|
|`_en`|Enable，条件允许（前置条件满足）|`auto_mode_en`|
|`_req`|Request，我想要做（按钮 / 触发）|`home_req`、`clamp_req`|
|`_act`|Active，现在正在做（互锁后的状态）|`jog_x_act`|
|`_ack`|Acknowledge，确认 / 应答|`alarm_ack`|
|`_ok`|条件正常、无异常|`safety_ok`|
|`_rdy`|Ready，就绪（可以接收下一个指令）|`transfer_rdy`|
|`_done`|动作完成|`clamp_done`|
|`_err` / `_fault`|故障、异常（二选一，不要两个都用）|`servo_err`|
|`_set`|设定值（HMI 下发、参数）|`speed_set`|
|`_mon`|监控实际值（轴反馈、传感器读数）|`speed_mon`、`pos_mon`|
|`_tim` / `_cnt`|定时器 / 计数器实例|`delay_tim`、`product_cnt`|

**最容易混的一对：**`_req` 是"操作员按了、程序提出申请"，`_act` 是"经过互锁和权限判断之后，确认在动作"。模式切换、点动、气缸动作都必须按这个两段式拆开，否则维修模式下误动作的问题会一直查不出来。

## 模式词根：自动 / 手动 / 维修 / 服务

四个模式是整个程序里最容易被起乱的词。固定用法如下，四个模式互斥，任何时刻只能有一个 `_act` 为 TRUE。

|词根|含义|使用边界|
|---|---|---|
|`auto`|自动运行|正常生产，全流程联动|
|`manual`|手动（普通手动）|操作员允许的手动分步，有完整互锁|
|`maintenance`|维修 / 维护模式|机上检修、点动、单动作调试；替代误用的 `repair_mode`|
|`service`|厂商服务模式|解锁参数、校准、隐藏功能，需密码；与维修模式严格分开|
|`jog`|点动 / 寸动|动作类型，不是模式；常驻于 manual 与 maintenance 之下|
|`pm`|Preventive Maintenance 预防性保养|按运行时间 / 次数触发的保养提醒，与维修动作无关|

## 模式变量样板（可直接落盘）

```st
// 模式请求（HMI 按钮 / 钥匙开关输入）
auto_mode_req        : BOOL;
manual_mode_req      : BOOL;
maintenance_mode_req : BOOL;
service_mode_req     : BOOL;

// 模式激活状态（互锁后输出，同一时刻仅一个为 TRUE）
auto_mode_act        : BOOL;
manual_mode_act      : BOOL;
maintenance_mode_act : BOOL;
service_mode_act     : BOOL;

// 模式使能条件（安全前置，不满足时拒绝切换）
auto_mode_en         : BOOL;
maintenance_mode_en  : BOOL;
```

互锁逻辑统一写在 `FB_Mode_Control` 里：先算各模式的 `_en`，再处理 `_req` 上升沿，最后输出 `_act`。切换条件不满足时保持原模式并置位 `mode_switch_blocked`，不要静默忽略。

# 工程文件归档命名

Sysmac Studio 的 Ctrl\+S 只写进内部项目库（`C:\OMRON\Data\Solution` 下的 UUID 目录），那不是可移植文件。真正能拷、能发、能归档的是导出的 `.smc2`（标准工程）、`.slr`（库工程）、`.iag`（IAG 画面组件）。

**关键认知：**导出是快照。周一导出的 V1\.0，周二改完程序再 Ctrl\+S，硬盘上那个包不会跟着变。所以文件名必须自带版本号和信息，不能靠"最新那个文件"。

## 命名模板

```text
{project_code}_{device_name}_{yyyymmdd}_V{X.Y.Z}_{status}.smc2

p260801_tray_loader_20261204_V1.0.0_initial.smc2
p260801_tray_loader_20261206_V1.1.1_release.smc2
```

没有项目编号的小设备、自用学习项目，可省掉第一段：`{device_name}_{yyyymmdd}_V{X.Y.Z}_{status}.smc2`，例如 `conveyor_line_20261204_V1.0.0_debug.smc2`。

|字段|取值规则|说明|
|---|---|---|
|`project_code`|合同号 / 项目号，小写，可省略|有合同就带上，方便对账|
|`device_name`|设备英文名，snake\_case|必须和程序里的设备词根一致|
|`yyyymmdd`|8 位数字，**导出当天**的日期|不是建工程日期；保证资源管理器按名排序即时间序|
|`V{X.Y.Z}`|主\.次\.修订，唯一大写的地方|X 重大变更、Y 新增功能、Z 修 bug|
|`status`|固定英文标签，见下表|不要自创 final / ok / done|

## 版本号与状态标签

|标签|含义|使用时机|
|---|---|---|
|`initial`|初始版，框架搭好未调试|硬件组态 \+ 程序骨架完成|
|`debug`|调试版，会持续改|仿真 / 现场调试期间|
|`trial`|试产版，可带料跑|动作齐了，还留优化空间|
|`release`|正式交付版|客户验收通过、量产版本|
|`locked`|冻结锁版|最终归档，只进不出，不再修改|
|`hotfix`|临时补丁|现场应急修改，事后必须合并回主线|
|`backup`|阶段性备份|不算交付版本，只做还原点|

版本号推进只有三种合法情况：架构或硬件方案变了升 X（如换 EtherCAT 从站、控制方案重做，旧程序不再兼容）；加功能升 Y 且 Z 归零（新增工位、新 FB、新配方）；只改参数或修 bug 升 Z。同一天多次微调只加 Z，跨天才换日期。

## 库工程与 IAG 用同一套规则

```text
lib_motion_jog_20261203_V2.0.0_release.slr
iag_alarm_panel_20261202_V1.3.0_locked.iag
```

库工程的前缀用 `lib_`，IAG 用 `iag_`，其余字段（日期、版本、状态）与标准工程完全一致。库工程改动要同步升版本，否则引用它的标准工程无法判断拿到的到底是哪一版 FB。

# 项目目录结构

整个项目一个根目录，交付时直接打包这个目录，不挑文件。文件夹名同样全小写蛇形，两位数字前缀负责排序稳定。

```text
project_p260801_tray_loader/
├── 01_program_export/          程序导出包
│   ├── standard_project/       .smc2
│   ├── library_project/        .slr
│   └── iag_gadget/             .iag
├── 02_electrical_doc/          电气文档
│   ├── schematic/              原理图
│   ├── bom/                    物料清单
│   └── terminal_list/          端子表
├── 03_device_param/            设备参数备份
│   ├── servo_param/            伺服参数
│   ├── vision_param/           视觉 / 扫码参数
│   └── io_assignment/          IO 分配表
├── 04_hmi_resource/            HMI 资源
│   ├── picture/
│   └── script/
├── 05_change_log/
│   └── change_log.txt
├── 06_test_report/             测试记录
│   ├── simulation_test/
│   └── site_test/
├── 07_customer_doc/            交付文档
│   ├── operation_manual/
│   └── maintenance_manual/
└── 08_other_attachment/        通讯协议、3D 图、方案等杂项
```

小设备或自用项目可以只留五个目录：`01_program_export`、`02_electrical_doc`、`03_device_param`、`05_change_log`、`07_customer_doc`。有机器人或安全 PLC 的项目追加 `09_robot_program`、`10_safety_doc`。

目录里的固定用词不要再造同义词：`program_export` 只存导出包（不存 Solution 内部缓存）；`device_param` 只存第三方设备参数；`customer_doc` 只放给客户的手册。这样任何人接手，第一眼就知道去哪找。

# 变更记录

一份 `change_log.txt` 放在 `05_change_log/`，每次导出新版本追加一行，不写散文，只写四列。它的作用是在现场出问题时能立刻回答："这个 bug 是哪一版引入的、上一版是什么状态"。

```text
# Change Log
Version     Date        Author   Target File                          Description
V1.0.0      2026-12-04  ZS       tray_loader_20261204_V1.0.0_initial  新建工程，EtherCAT 轴组态完成
V1.1.0      2026-12-05  ZS       tray_loader_20261205_V1.1.0_debug    新增顶升工位控制 FB_Clamp_Cylinder
V1.1.1      2026-12-05  ZS       tray_loader_20261205_V1.1.1_debug    修复顶升到位信号抖动误判（加 200ms 滤波）
V1.2.0      2026-12-08  ZS       tray_loader_20261208_V1.2.0_trial    试产版：补齐维修模式点动与安全门互锁
V1.2.0      2026-12-10  ZS       tray_loader_20261210_V1.2.0_locked   客户验收通过，冻结归档
```

只在三种时候必须写：导出 `release` / `locked` 版本时；改动了轴参数、硬件组态、安全回路时；现场做了 `hotfix` 时。调试期每天追加一行即可，不需要为每次编译都记账。

# 落地检查清单

接手一个写了一半的工程，或者交付前自查，按下面十二条过一遍，基本不会留下命名债。

1. 变量里没有拼音、没有中文、没有空格和连字符，全工程只有一套 snake\_case。

2. 后缀只用表中那一套，`_en` / `_req` / `_act` / `_set` / `_mon` 语义没有被混用。

3. 四个模式互斥，同一时刻只有一个 `_act` 为 TRUE，切换被拒时有明确标志位。

4. 维修模式统一用 `maintenance`，工程里搜不到 `repair_mode` 和 `maintance`（拼写错误）。

5. FB 全部带 `FB_` 前缀，UDT 全部带 `udt_`，名字里能看出做什么。

6. 没有自造缩写；`pm`、`err`、`rdy`、`ack`、`req` 这类行业通用缩写除外。

7. 每个 `.smc2` 名字里同时有设备名、导出日期、版本号和状态标签。

8. 没有覆盖旧包，历史版本仍可回溯；`locked` 版本只读、不在原文件上继续改。

9. 归档前确认导出包来自当前工程版本，不是几天前的旧快照。

10. 目录名和程序里的设备词根一致，`program_export` 里没有混进 Solution 缓存目录的拷贝。

11. `change_log.txt` 最新一行与磁盘上最新的 `.smc2` 文件名一一对应。

12. 交付前做一次换机验证：只带这个根目录，在另一台电脑上导入 `.smc2` 能正常编译、能下装。
