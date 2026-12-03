# K1EP EC-9 钢网说明

- 源板：`board/k1ep_ec9_routed_20261203.kicad_pcb`
- 正面钢网：`k1ep_ec9_F_Paste_stencil.gbr`
- 背面钢网：`k1ep_ec9_B_Paste_stencil.gbr`
- 背面无 SMT 装配件；B_Paste 仅保留封装焊盘定义，实际 SMT 全在正面。
- 钢网厚度建议 0.10 mm（0402/0.4 mm pitch QFN 区域）；J1 mixed 件的通孔/机械焊盘不走钢网。
- 任何钢网开孔补偿由 fab 按 IPC-7525 提出；不得改变 PCB 焊盘/阻焊/铜层。
