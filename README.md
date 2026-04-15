# CCQ CVS Runbook — Quy Trình Đối Soát Mua

> Ứng dụng web Single-Page hiển thị quy trình vận hành mua Chứng Chỉ Quỹ (CCQ) trên đại lý CVS, dưới dạng Interactive Timeline.

## Tính năng

- **Timeline Carousel** — 23 milestone theo thứ tự thời gian từ T-1 → T → T+1, điều hướng bằng mũi tên trái/phải
- **Auto-focus thời gian thực** — Khi mở trang, hệ thống lấy giờ hiện tại và tự động highlight & cuộn đến milestone tiếp theo trong ngày T
- **Chi tiết Milestone** — Click vào bất kỳ milestone nào để xem đầy đủ: Thời gian, Mô tả công việc, PIC
- **Màu theo loại** — Phân biệt trực quan 3 nhóm thực hiện:
  - 🔴 Kế toán AF
  - 🔵 Hệ thống CVS
  - 🟢 Operations
- **Responsive** — Hiển thị tốt trên cả desktop và mobile

## Cấu trúc Project

```
ccq-cvs-runbook/
├── index.html       # Toàn bộ app (HTML + CSS + JS trong 1 file)
├── vercel.json      # Cấu hình Vercel static deployment
├── .gitignore
└── README.md
```

## Chạy Local

Không cần build, không cần server. Chỉ cần mở file:

```bash
open index.html
# hoặc drag & drop file vào trình duyệt
```

## Deploy lên Vercel

### Cách 1 — Qua GitHub (Recommended)

1. Push repo lên GitHub:
   ```bash
   git init
   git add .
   git commit -m "feat: CCQ CVS runbook - doi soat mua timeline"
   git remote add origin https://github.com/<username>/<repo-name>.git
   git push -u origin main
   ```

2. Vào [vercel.com](https://vercel.com) → **Add New Project** → Import repo vừa push

3. Vercel tự detect static site (không cần cấu hình thêm) → **Deploy**

### Cách 2 — Vercel CLI

```bash
npm i -g vercel
vercel --prod
```

## Milestones

| # | Thời gian | Công việc | PIC |
|---|-----------|-----------|-----|
| 1 | Sau COT T-1 | Nhận lệnh, giữ tại CVS | CVS System |
| 2 | 8h00 ngày T | AF MoMo gửi sao kê TK 505 | AF MoMo → AF CVS |
| 3 | 8h05 ngày T | CVS init lệnh ở Core Fund | CVS System |
| 4 | 8h06 ngày T | MOMO pending tiền user | MoMo System |
| 5 | 8h07 ngày T | CVS tạo điện lên VSD | CVS System |
| 6 | 8h08 ngày T | VSD xác nhận đặt lệnh | VSD |
| 7 | 9h30 ngày T | AF CVS forecast tiền mua | AF CVS |
| 8 | 10h00 ngày T | AF CVS báo AF MoMo topup TK 505 | AF CVS → AF MoMo |
| 9 | 11h00 ngày T | Check up lệnh DFVN vs forecast | AF CVS |
| 10 | 11h30 ngày T | COT quỹ DFVN với user | CVS + MoMo |
| 11 | 12h00 ngày T | CVS & MoMo commit lệnh DFVN T+1 | CVS & MoMo |
| 12 | 12h30 ngày T | Job đi tiền mua DFVN T+1 | CVS Job (Auto) |
| 13 | 13h30 ngày T | Check up lệnh KIM vs forecast | AF CVS |
| 14 | 14h40 ngày T | COT quỹ KIM với user | CVS + MoMo |
| 15 | 15h00 ngày T | CVS & MoMo commit lệnh KIM T+1 | CVS & MoMo |
| 16 | 17h00 ngày T | COT CVS với VSD | CVS & VSD |
| 17 | 17h05 ngày T | VSD gửi file SR0039.csv | VSD |
| 18 | 17h30 ngày T | Job đi tiền mua KIM T+1 | CVS Job (Auto) |
| 19 | 18h00 ngày T | Op đối soát lệch CVS – VSD | Operations |
| 20 | 8h00 ngày T+1 | AF MoMo gửi sao kê T; AF CVS đối soát NHGS | AF MoMo → AF CVS |
| 21 | 9h00 ngày T+1 | AF CVS refund lệnh bank fail | AF CVS |
| 22 | 14h00 ngày T+1 | VSD file SR0047; CVS allocate tài sản | VSD → CVS System |
| 23 | 15h00 ngày T+1 | Op kiểm tra phân bổ & xử lý bù | Operations |

---

*Nguồn: Sơ đồ [CCQ] Cashflow-Time Process - Đối soát mua.drawio*
