# K1EP EC-9 E5 AS-BUILT / 设计披露

## 1. 身份与终验摘要

- Board: `board/k1ep_ec9_routed_20261203.kicad_pcb`
- Board sha256: `a7dcd6d87be3a2b9e8a066d24c94735632295babbaf451c3f13740c356f02c49`
- 基线：`docs/ec9/e3/routed.kicad_pcb`（E3 ACCEPT；E4 keepout-cleanup ACCEPT）
- 层数 / 板厚：4 层 / 1.6 mm
- 板框：80.0 × 55.0 mm
- Footprint：141（137 BOM refs + H1-H4 NPTH 安装孔）
- 网表：137 components / 150 nets，SHA256 `c7d5db294dc9c25c7345f71bcf2f144a3c55b139c0bc800d515ba5c64e60449d`
- DRC gate：**PASS**，`new_hard_error_count=0`、`unconnected=0`、3 条 J1 copper-edge baseline exemption
- 双跑：27/27 关键文件逐字节或规范化后一致（`evidence/e5-v0-dual-run.json`）

## 2. EC-9 施工口径

1. **H1-H4 四角 M3 NPTH 安装孔**：`MountingHole:MountingHole_3.2mm_M3`，drill 3.2 mm，NPTH，无 net；位置 `(5,5)/(75,5)/(5,50)/(75,50)`，孔距 **70 × 45 mm**；BOM/CPL 排除；外层 F.Cu/B.Cu R2.6 keepout。
2. **五件迁位**：J13/J23/J25/SW1/U34；其余 refs pose/UUID 不变。最终位姿见 `evidence/pcbnew-readback.json` 与 board 本体。
3. **丝印收口**：36 件参考位号 0.65 mm；H1-H4 位号 0.65 mm；J25 入界；J24 F.SilkS 三行警示与跳向；8 接口功能标注；8 接口 Value 功能名与 BOM 一致；text_height ledger 具名。
4. **Keepout 清障**：R2.6 禁区内 track/via/pad 残留清零；GND 铜皮 refill 后重连；GND stitch 总数 303（floor 219）；E4 raw gate 212→0、unconnected 15→0。

## 3. 机械/工艺披露

- 本板有 **4×M3 NPTH 机械安装孔**（不是器件孔）；孔距 70×45 mm，支架压接位置与最终孔距仍待机械确认。
- 现有 NPTH 共 12 个：H1-H4 4×3.2 mm + 8 个连接器/器件 NPTH。
- 4 层 HDI：0.10 mm 激光微孔、盲/埋孔、顺序压合；具体见 `STACKUP_IMPEDANCE_FINISH.md`。
- 表面处理/阻焊颜色/铜厚属 PO 变量；建议 ENIG；J24 警示要求红油墨，其余白油墨；若 fab 不能双色，全白 + 加粗边框。
- BOM 仍是 Value/Footprint 口径，MPN/lifecycle/RoHS/REACH 未锁定；下单前 owner/监理需复核。

## 4. 生成与红线

- 主引擎 clean binary：`/mnt/nvme/cargo-target/ec9-e3-clean/release/rcore-cli`
- 主引擎 commit：`da21b2849aff46feadd2418d77a5b6574039c081`
- 主引擎 binary sha256：`1786baea488fdfb221f2f03e4b0ea9a340743a7753304e3ccd4366ff14734e0e`
- P1 `sch-emit` 兼容复现使用已冻结的 EC-5 混合引擎（sha256 `3fff07e4779b7bd7c395edfa4bfd31bce0bd2621034d79334208a667f09e09b2`），仅用于 netlist 回归；最终板/Gerber/BOM/CPL 均以 E3 board 与 E3 BOM truth 为准。
- k1ep 仓 0 commit / 0 push；rcore 0 push；golden 只读；未付款、未下单、未对外发送。
