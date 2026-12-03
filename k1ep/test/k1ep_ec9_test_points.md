# K1EP EC-9 测试点清单（bring-up / 首件）

- 本板没有新增专用探针焊盘；测试点定义为**已存在的连接器针或器件焊盘**，坐标以 `board/k1ep_ec9_routed_20261203.kicad_pcb` 与 IPC-D-356 为准。
- 探针作业时优先使用 J20/J23/J24 维护口、J9 UART、J10/J16 电源口；0402/TSSOP 焊盘仅用于首件调试，量产治具另开测试点板。
- `ORIN_OK` 断线 fail-closed：TP09 应为低；短接 TP09 至 3V3 可模拟 Orin OK。AUTH 永不可旁路。
- 维护跳线只旁 ORIN_OK（J24），不旁 AUTH。

| TP | Net | Access | Expected | Notes |
|---|---|---|---|---|
| TP01 | `12V_IN` | `J10/1` | 12 V ±10% | 主 12V 输入，J10=JST VH 2P |
| TP02 | `5VSB_IN` | `J16/1` | 5 V ±5% | 5VSB 输入，经 F2 后为 5VSB_PROT |
| TP03 | `PWR_5V_MAIN` | `C89/A` | 5 V ±5% | TPS54628 降压输出/L1 前节点 |
| TP04 | `PWR_5V_SYS` | `C104/A` | 5 V ±5% | U27 TPS2121 主输出 |
| TP05 | `VBUS_5V` | `J25/VBUS` | 5 V ±5% | CH340N/USB4 调试口 VBUS |
| TP06 | `P3V3_AUX` | `J23/1` | 3.3 V ±5% | 维护跳线/3V3 AUX 轨 |
| TP07 | `MCU_VDD` | `J9/VCC` | 3.3 V ±5% | MCU/EEPROM 3V3 轨 |
| TP08 | `GND` | `J10/2` | 0 V | 电源地参考；优先对 J10/J14 GND 多点校零 |
| TP09 | `ORIN_OK_RAW` | `J20/1` | 高=Orin OK；低=fail-closed | ORIN_OK 独立飞线输入口 |
| TP10 | `ORIN_OK_F` | `R70/B` | 高=有效 | 双反相级第一级输入/滤波节点 |
| TP11 | `ORIN_OK_INV` | `Q10/C` | 反相电平 | 双 NPN 第一级输出 |
| TP12 | `ORIN_OK_LEVEL` | `J24/3` | 高=有效；低=超时/断线 | 维护跳线旁路后的有效电平观察点 |
| TP13 | `ORIN_OK_EFF` | `J24/2` | 高=有效 | 与门 U32 B 输入 |
| TP14 | `BTN_RAW` | `J23/2` | 按下=高（依 SW1 接法实测） | 用户按键原始节点 |
| TP15 | `BTN_INTENT` | `U34/P1` | 0/3.3 V | 去抖后按键意图 |
| TP16 | `PWR_BTN_DRV` | `U33/Y` | 0/3.3 V | 三门与门输出 |
| TP17 | `PWR_BTN_ISO` | `R3/B` | 随 PWR_BTN_DRV 反相/隔离 | 光耦 U5 阳极侧 |
| TP18 | `PWR_CTRL_OUT` | `J6/1` | 光耦集电极开漏 | 对主板 PWR_BTN# 的电子手指 |
| TP19 | `AUTHORIZED` | `R49/A` | 高=授权 | AUTH 状态观察点 |
| TP20 | `AUTH_OK_PULSE` | `U20/CLK` | 脉冲 | AUTH OK 单脉冲 |
| TP21 | `MAINT_SENSE` | `U34/P2` | 0/3.3 V | 维护跳线状态回读 |
| TP22 | `GATE_A` | `U34/P3` | 0/3.3 V | ORIN_OK/AUTH 与门 A 输入 |
| TP23 | `EXP_INT#` | `U34/INT` | 低有效 | TCA9534 中断 |
| TP24 | `LED_G_DRV` | `U34/P5` | 0/3.3 V | 绿灯驱动 |
| TP25 | `LED_R_DRV` | `U34/P6` | 0/3.3 V | 红灯驱动 |
| TP26 | `UART_TX` | `J9/1` | 3.3 V UART | MCU TX / CH340 RXD |
| TP27 | `UART_RX` | `J9/2` | 3.3 V UART | MCU RX / CH340 TXD |
| TP28 | `I2C1_SCL` | `U34/SCL` | 3.3 V I2C | MCU/EEPROM/IO 扩展共用 I2C |
| TP29 | `I2C1_SDA` | `U34/SDA` | 3.3 V I2C | MCU/EEPROM/IO 扩展共用 I2C |
| TP30 | `POWER_LOST_N` | `U22/OUT` | 低=掉电 | 电源丢失比较器输出 |

机器可读：`k1ep_ec9_test_points.csv`；网络连通性：`k1ep_ec9.ipc356`。
