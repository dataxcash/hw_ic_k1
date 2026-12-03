# K1EP EC-9 E5 打样包 — 交付说明

- 日期：2026-12-03
- 执行：SCOUT-5（k1ep 线工头；SCOUT-3→SCOUT-4→SCOUT-5 血统）
- 状态：**包已生成，待 owner/监理放行下单；未付款、未下单、未对外发送**
- 板文件：`board/k1ep_ec9_routed_20261203.kicad_pcb`
- 板文件 sha256：`a7dcd6d87be3a2b9e8a066d24c94735632295babbaf451c3f13740c356f02c49`
- 基线：`docs/ec9/e3/routed.kicad_pcb`（E3 ACCEPT；E4 keepout ACCEPT）

## 1. 板身份与终验摘要

| 项 | 值 |
|---|---|
| 板名 | `k1ep_ec9_routed_20261203` |
| 层数 / 板厚 | 4 层 / 1.6 mm |
| 板框 | 80.0 × 55.0 mm |
| Footprint / unique ref | 141 / 137（+ H1-H4 NPTH） |
| Nets | 109（板级）；网表 150 nets / 137 components |
| 装配 | 126 SMD（正面）+ 11 THT + J1 mixed；背面无 SMT |
| 安装孔 | H1-H4 4×M3 NPTH，3.2 mm，70×45 mm 孔距 |
| NPTH 总数 | 12（H1-H4 4×3.2 + 8 器件/连接器孔） |
| DRC gate | PASS：new_hard=0 / unconnected=0 / 3 baseline exempt |
| 双跑 | 27/27 关键文件通过（`evidence/e5-v0-dual-run.json`） |

## 2. 包内容

- `board/`：最终 routed PCB + KiCad project/prl。
- `gerbers/`：F.Cu/In1.Cu/In2.Cu/B.Cu、F/B Paste、F/B Silkscreen、F/B Mask、Edge.Cuts、F/B Fab + `.gbrjob`。
- `drill/`：PTH/NPTH、层对钻孔、drill report、drill map PDF。**NPTH 含 H1-H4 4×3.2 mm**。
- `bom/`：137 ref 逐位号 BOM、装配 BOM、分组 BOM、refset、summary；H1-H4 排除。
- `pos/`：正面/双面 SMD CPL（126 行）、THT 手焊清单（12 行）；H1-H4 排除。
- `stencil/`：F.Paste/B.Paste 钢网 Gerber + 说明。
- `assembly/`：top/bottom 装配图、top/bottom layer PDF/SVG。
- `renders/2d/`：装配/层图 PNG；`renders/3d/`：top/bottom/iso PNG。
- `test/`：IPC-D-356、测试点 CSV/MD、board stats。
- `stackup/`：叠层/阻抗/表面处理说明（同根目录 `STACKUP_IMPEDANCE_FINISH.md`）。
- `evidence/`：E3/E4/E5 DRC、readback、silk ledger、ECN、v0 dual-run 证据副本。
- 说明文档：`AS_BUILT_NOTES.md`、`OUTLINE_AND_BRACKET.md`、`BOM_MPN_NOTES.md`、`FAB_ENGINEERING_CONFIRMATION.md`、`RELEASE_NOTE.md`。
- `package_manifest.json`：包内文件 sha256/bytes 与板身份/DRC 摘要。
- `SHA256SUMS.txt`：包内自校验清单。
- `k1ep_ec9_fab_package_20261203.zip` + `PACKAGE_ZIP.sha256`。

## 3. 关键制造披露（下单前必须确认）

1. **4 层 HDI / 顺序压合**：0.10 mm 激光微孔、盲孔、埋孔；PTH 754、NPTH 12（含 4×3.2 mm M3）。fab 必须确认 4 层 HDI + sequential lamination；不能做时不得擅自改孔/改层，退回监理/owner。
2. **安装孔**：H1-H4 4×M3 NPTH，70×45 mm 孔距；支架压接位置待机械确认。不得在 fab/装配现场自行钻孔。
3. **叠层/阻抗未编码**：沿用 R24 已验收 fab 叠层/阻抗，或由 fab 出受控阻抗建议书并复算；换 fab 必须提交阻抗 coupon。
4. **表面处理/阻焊颜色**：建议 ENIG；J24 警示红油墨、其余白油墨；双色不可行时全白+加粗边框。0.65 mm 字高需 fab 确认能力。
5. **BOM/MPN**：BOM 只有 Value/Footprint，未锁定 MPN/lifecycle/RoHS/REACH；下单前 owner/监理需完成可采购性复核并回填 MPN。
6. **SI/热/机械**：本闸未做 SI 仿真、热仿真、振动/插拔寿命验证；打样后按测试点清单 bring-up。

## 4. 复验命令

在 `docs/ec9/e5/fab_package/`：

```bash
sha256sum -c SHA256SUMS.txt
unzip -t k1ep_ec9_fab_package_20261203.zip
sha256sum -c PACKAGE_ZIP.sha256
```

核对板文件：

```bash
sha256sum board/k1ep_ec9_routed_20261203.kicad_pcb
# 期望 a7dcd6d87be3a2b9e8a066d24c94735632295babbaf451c3f13740c356f02c49
```

核对 NPTH 3.2 mm：

```bash
grep -A8 'NPTH.drl' drill/drill_report.txt
# 期望 T4 3.200mm (4 holes)
```

## 5. Owner/监理放行项

- [ ] 确认 fab 4 层 HDI/顺序压合/0.10 mm 激光微孔/盲埋孔能力与报价。
- [ ] 确认叠层、阻抗、表面处理、阻焊颜色、铜厚与测试 coupon。
- [ ] 确认 4×M3 NPTH、70×45 mm 孔距与支架压接位置。
- [ ] 确认 BOM 可采购性、替代料与最终 MPN。
- [ ] 确认 J24 红油墨/其余白油墨（或全白+加粗边框）与 0.65 mm 字高能力。
- [ ] owner 单点放行下单/付款。

## 6. 红线

- 不付款、不下单、不对外发送。
- k1ep 仓保持 0 commit / 0 push；rcore 本地 commit 不得 push。
- golden 只读；不得覆盖 EC-8D/EC-8A/B/C 既有证据。
- 任何改板、改孔、改层、改叠层必须退回 RCORE/ECN 流程，不得由 fab 或人工静默修改。
