# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim):
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien:
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta:
- Vi sao smoke test khong thay:
- Dong RTL sai va cach sua:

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
