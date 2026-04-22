# Bố cục Bảng tuần hoàn Marketing - Truyền thông

## Tổng quan
- **81 nguyên tố** chia thành **9 nhóm màu** (group)
- Bố cục mô phỏng periodic table: hàng ngang = chu kỳ (period), cột dọc = nhóm chức năng
- Ký hiệu: **Tiếng Anh** (2-4 ký tự) - Tên đầy đủ: **Tiếng Việt**

## Phân nhóm & mã màu

| # | Nhóm | Tiếng Anh | Màu | Số nguyên tố |
|---|------|-----------|-----|---|
| 1 | Chiến lược & Thương hiệu | Strategy & Brand | 🔴 `#E63946` | 9 (Br, Po, St, Us, Va, Mx, Id, Vo, Pu) |
| 2 | Nghiên cứu & Insight | Research & Insight | 🟠 `#F4A261` | 6 (In, Re, Pe, Co, Sw, Tr) |
| 3 | Nội dung & Sáng tạo | Content & Creative | 🟡 `#E9C46A` | 9 (Cw, Ct, Ss, Vi, Sh, Pd, Ug, De, Me) |
| 4 | Kênh truyền thông | Media Channels | 🟢 `#2A9D8F` | 13 (Se, Sa, So, Ad, Em, If, Kc, Lv, Af, Oo, Tv, Yt, Wa) |
| 5 | Hiệu quả & Đo lường | Performance | 🔵 `#264653` | 10 (Ro, Ri, Ca, Lt, Cr, Ct2, Cv, Fu, At, Eq) |
| 6 | Công nghệ & Dữ liệu | MarTech & Data | 🟣 `#6A4C93` | 9 (Cm, Cd, An, Au, Ai, Cb, Da, Ab, Ps) |
| 7 | Khách hàng & Trải nghiệm | Customer & CX | 🟦 `#1982C4` | 8 (Cj, Cx, Ux, Lo, Rn, Nps, Cs, Cc) |
| 8 | PR & Quan hệ công chúng | PR & Comms | 🟪 `#8338EC` | 8 (Pr, Me2, Cs2, Ev, Sp, Cs3, Nr, Th) |
| 9 | Xu hướng mới | Emerging Trends | 🌸 `#FF006E` | 9 (Sl, Es, Ge, We, Ec, Vr, Ec2, Zc, Ai2) |

## Bố cục bảng (gợi ý layout grid)

```
Chu kỳ 1  [Br] [Po] [St] [Us] [Va] [Mx] [Id] [Vo] [Pu]
                                    ── Chiến lược ──
Chu kỳ 2  [In] [Re] [Pe] [Co] [Sw] [Tr]
                                    ── Research ──
Chu kỳ 3  [Cw] [Ct] [Ss] [Vi] [Sh] [Pd] [Ug] [De] [Me]
                                    ── Content ──
Chu kỳ 4  [Se] [Sa] [So] [Ad] [Em] [If] [Kc] [Lv] [Af] [Oo] [Tv] [Yt] [Wa]
                                    ── Channels ──
Chu kỳ 5  [Ro] [Ri] [Ca] [Lt] [Cr] [Ct2][Cv] [Fu] [At] [Eq]
                                    ── Performance ──
Chu kỳ 6  [Cm] [Cd] [An] [Au] [Ai] [Cb] [Da] [Ab] [Ps]
                                    ── MarTech ──
Chu kỳ 7  [Cj] [Cx] [Ux] [Lo] [Rn] [Nps][Cs] [Cc]
                                    ── Customer ──
Chu kỳ 8  [Pr] [Me2][Cs2][Ev] [Sp] [Cs3][Nr] [Th]
                                    ── PR ──
Chu kỳ 9  [Sl] [Es] [Ge] [We] [Ec] [Vr] [Ec2][Zc] [Ai2]
                                    ── Trends ──
```

**Biến thể layout**: có thể dùng layout giống periodic table thật - mỗi ô là một element card, chia làm khối lớn như main block + transition block (như 'trends' để riêng giống lanthanide/actinide).

## Cấu trúc mỗi ô (element card)

```
┌─────────────┐
│ 1         🔴│   ← số thứ tự + màu nhóm
│             │
│     Br      │   ← symbol (English, lớn, đậm)
│             │
│ Thương hiệu │   ← tên tiếng Việt
│             │
└─────────────┘
```

## Modal khi click

```
╔══════════════════════════════════════╗
║  [🔴] 1  |  Br  |  Thương hiệu       ║
║            Brand                      ║
╠══════════════════════════════════════╣
║  📖 Định nghĩa ngắn                   ║
║  Tổng hợp cảm nhận, liên tưởng...    ║
║                                       ║
║  💡 Giải thích chi tiết               ║
║  Brand không phải logo hay slogan... ║
║                                       ║
║  🎯 Ví dụ thực tế                     ║
║  Apple = sáng tạo, cao cấp...        ║
║                                       ║
║  🔗 Liên quan đến:                    ║
║  [Po] [Id] [Vo] [Eq]                  ║
║                                       ║
║  🛠 Công cụ phổ biến                  ║
║  Brand Guidelines, Brand Audit        ║
║                                       ║
║  🤖 [Hỏi AI thêm về yếu tố này]      ║
╚══════════════════════════════════════╝
```
