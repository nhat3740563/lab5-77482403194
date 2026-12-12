# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim):PASS 206/206
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta: phep 13 x 11, nhan o canh 35 ns (a=000d, b=000b); 36 ns driver doi a, b sang yeu cau sau (0, 0). Canh 45 ns (CALC, cnt=0): mplier=000b, mplier[0]=1 nen acc phai thanh 0x0000000d (make trace) nhung acc van 0x00000000; acc giu 0 suot CALC, DONE (195-205 ns) tra p=0.
- Vi sao smoke test khong thay: smoke test giu nguyen a, b den khi co ket qua, nen b[cnt] luon bang mplier[0] va ket qua van dung.
- Dong RTL sai va cach sua: dong 57 if (b[cnt]) acc <= acc + mcand; doc b (ngo vao, da doi sau canh nhan) thay vi thanh ghi. Sua thanh if (mplier[0]) acc <= acc + mcand; dung bang Datapath muc 6.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS 206/206                   |                            |
| 2   | PASS 206/206                   |                            |
| 3   | FAIL 93/206 sai                |                            |
| 4   | FAIL 204/206 sai               |                            |
| 5   | PASS 206/206                   |                            |

Smoke test khong bao gio thu: resp_ready = 0 (backpressure, resp_ready luon = 1), va gui yeu cau moi khi mul16 dang ban (chi bat req_valid khi da nhan xong ket qua truoc); a, b cung duoc giu nguyen suot luc nhan.

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:
Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
