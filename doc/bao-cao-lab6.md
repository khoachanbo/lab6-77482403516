# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyen Anh Khoa  MSSV: 77482403516

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: Latch o tin hieu tong (theo log make synth).
- Dong RTL sai va cach sua: Sua khoi gan tong sang always_comb voi cac nhanh gan day du.
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Kiem tra chuc nang chua phat hien het hanh vi giu latch.
- Sau khi sua - tong so cell (Number of cells): <dien tu log synth>
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): <dien tu log synth>, 0 latch

## Buoc 3 - Chay flow

- Ten thu muc run: RUN_2026-12-19_09-13-04
- Thoi gian chay (phut): : <dien tu log>
- Flow ket thuc voi dong nao: <dien dong cuoi log>

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) |<metrics.json> |
| Dien tich cell (um^2) |<metrics.json> |
| Dien tich die (um^2) |<metrics.json> |
| Setup worst slack (ns) |<metrics.json> |
| Hold worst slack (ns) |<metrics.json> |
| So vi pham setup / hold |<metrics.json> |

Thu chu ky ngan (CLOCK_PERIOD = .... ns): Chua chay thu

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | - |
| So vi pham setup | - |
| Goc PVT xau nhat (setup) | - |

- Tan so toi da uoc luong (MHz): <tinh tu slack neu co>

## Buoc 5 - Layout

- Kich thuoc die (um x um): <metrics.json / floorplan>
- Mo ta ngan: Cell dat trong core, PDN 1 lop (FP_PDN_MULTILAYER: false), CTS tao cay clock cho clk.Cell dat trong core, PDN 1 lop (FP_PDN_MULTILAYER: false), CTS tao cay clock cho clk.

## Buoc 6 - DRC va LVS

- So loi DRC Magic: <bao cao / chua co>
- So loi DRC KLayout: <bao cao / chua co>
- Dong ket luan cua Netgen LVS: <bao cao / chua co>
- So vi pham antenna: <bao cao / chua co>
doc/bao-cao-lab6.md
