:g/^## Ban/+6,+10d# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim):PASS 206/206
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta: phep 13 x 11, nhan o canh 35 ns (a=000d, b=000b); 36 ns driver doi a, b sang yeu cau sau (0, 0). Canh 45 ns (CALC, cnt=0): mplier=000b, mplier[0]=1 nen acc phai thanh 0x0000000d (make trace) nhung acc van 0x00000000; acc giu 0 suot CALC, DONE (195-205 ns) tra p=0.
- Vi sao smoke test khong thay: smoke test giu nguyen a, b den khi co ket qua, nen b[cnt] luon bang mplier[0] va ket qua van dung.
- Dong RTL sai va cach sua: dong 57 if (b[cnt]) acc <= acc + mcand; doc b (ngo vao, da doi sau canh nhan) thay vi thanh ghi. Sua thanh if (mplier[0]) acc <= acc + mcand; dung bang Datapath muc 6.

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   | PASS 206/206 				   | FAIL 291 loi (A1)			|
| 2	  | PASS 206/206				   | FAIL 348 loi (A2)			|
| 3   | FAIL 93/206	sai				   | FAIL 459 loi (A3)			|
| 4   | FAIL 204/206 sai			   | FAIL 307 loi (scoreboard)	|
| 5   | PASS 206/206 				   | FAIL 148 loi (A1)			|

Smoke test khong bao gio thu: resp_ready = 0 (backpressure, resp_ready luon = 1), va gui yeu cau moi khi mul16 dang ban (chi bat req_valid khi da nhan xong ket qua truoc); a, b cung duoc giu nguyen suot luc nhan.

## Ban 1

- Dong LOI dau tien: LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)
- Kiem tra nao bat duoc: A1
- Tren dang song: canh 1455 ns vao DONE, resp_valid=1; canh 1465 ns resp_ready=0 nhung state van ve IDLE, canh 1475 ns resp_valid=0 du ket qua chua duoc nhan
- Gia thuyet: FSM roi DONE khong cho resp_ready: nhanh DONE thieu if (resp_ready)
- Xac nhan: mul16_l1.sv dong 44: DONE: state_next = IDLE; (dung: if (resp_ready) state_next = IDLE;)

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc: A2
- Tren dang song: canh 205 ns state=DONE, resp_valid=1 ma req_ready=1; yeu cau 0x0 bi tb coi la da nhan nhung datapath chi nap o IDLE nen mat, ket qua lech thu tu
- Gia thuyet: assign req_ready sai, bang 1 ca o DONE
- Xac nhan: mul16_l2.sv dong 65: assign req_ready = (state != CALC); (dung: state == IDLE)

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta la 16
- Kiem tra nao bat duoc: A3
- Tren dang song: nhan 13x11 o canh 35 ns; canh 185 ns cnt=14 da sang DONE, resp_valid=1 o canh 195 ns (som 1 chu ky), vong cnt=15 khong chay
- Gia thuyet: dieu kien roi CALC sai: LAST nho hon 1
- Xac nhan: mul16_l3.sv dong 23: localparam int LAST = W - 2; (dung: W - 1)

## Ban 4

- Dong LOI dau tien: LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000
- Kiem tra nao bat duoc: scoreboard (khong co LOI A)
- Tren dang song: nhan phep 0x0 o canh ~215 ns: acc phai ve 0 (dac ta muc 6) nhung van 0x0000008f cua phep truoc, DONE tra p=8f
- Gia thuyet: nhanh nap datapath khong xoa acc
- Xac nhan: mul16_l4.sv: nhanh if (state == IDLE && req_valid) (dong 51) thieu dong acc <= '0;

## Ban 5

- Dong LOI dau tien: LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)
- Kiem tra nao bat duoc: A1 (cung luc scoreboard: ket qua thu 21)
- Tren dang song: canh 3825 ns vao DONE, p=599f047b; canh 3835 ns van DONE, resp_ready=0, req_valid=1 -> datapath nap yeu cau moi (mplier=529a, acc=0), p doi thanh 0 khi chua duoc nhan
- Gia thuyet: nhanh nap datapath chay ca o DONE
- Xac nhan: mul16_l5.sv dong 51: if (state != CALC && req_valid) (dung: state == IDLE)

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
