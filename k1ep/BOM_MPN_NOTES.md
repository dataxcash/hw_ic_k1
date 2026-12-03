# K1EP EC-9 BOM / 采购说明

- `bom/k1ep_ec9_BOM_per_ref.csv`：137 ref 逐位号 BOM（E3 truth，含 Population/Process）。
- `bom/k1ep_ec9_BOM_grouped.csv`：按 Value+Footprint+Lib+Process 分组采购 BOM。
- `bom/k1ep_ec9_BOM_assembly.csv`：137/137 装配位号。
- `bom/k1ep_ec9_BOM_refset.csv`：位号集合，供 CPL 对账。
- `bom/k1ep_ec9_BOM_summary.json`：137 refs；process = 125 SMT + 11 THT + 1 mixed；H1-H4 不在 BOM。
- `pos/k1ep_ec9_pos_front_smd.csv`：正面 SMD CPL，126 行（125 SMT + J1 mixed）。
- `pos/k1ep_ec9_pos_both_smd.csv`：双面 SMD CPL，126 行（背面 0 SMT）。
- `pos/k1ep_ec9_THT_hand_solder.csv`：11 THT + J1 mixed，共 12 行手焊/波峰清单。
- H1-H4 为 NPTH 安装孔，**不进 BOM、不进 CPL**。

## 采购注意

1. BOM 的 `Value` 是设计值/器件族；`Footprint` 是封装。板文件/原理图 YAML 没有逐件 MPN、lifecycle、RoHS/REACH 声明。
2. 采购必须按 Value+Footprint 选受控 MPN，并把最终 MPN 回填采购 BOM。
3. 关键 IC：TPS54628、TPS22990、TPS22965、TPS2121、LTV-356T、STM32G0B1KBU6N、PI3DBS16412、TS3USB221A、TCA9534、CH340N、74LVC1G08、74LVC1G00、TLV7011、SN74LVC1G175、TPD2E001、TPD6E05U06、SMBJ5.0A、2N7002、MMBT3904、B3F-1000。
4. 连接器 J1/J6/J9/J10/J13/J14/J15/J16/J20/J23/J24/J25 按 BOM Value+Footprint 选型；J14=SlimSAS SFF-8654 38pin RA，J1=JAE DX07S024WJ1R350。
5. 本包不生成采购订单、不付款、不锁供应商；下单前 owner/监理需复核可采购性。
