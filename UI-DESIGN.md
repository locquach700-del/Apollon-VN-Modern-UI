# UI & Animation Design Spec - Apollon VN Modern

## Màu sắc

- Background menu: `#CC0A0A12` (80% đen)
- Accent chính: `#BF5AF2` (tím neon)
- Accent phụ: `#00F0FF` (cyan)
- Text chính: `#FFFFFF`
- Text phụ: `#A0A0B0`
- Toggle ON: accent
- Toggle OFF: `#3A3A4A`

## Kích thước

- Menu width: 70% màn hình
- Menu height: 80% màn hình
- Corner radius: 24dp
- Padding trong: 16-20dp
- Module height: 48-52dp
- Tab bar height: 48dp
- Font title: 22sp
- Font module: 17-18sp

## Animation

### Mở menu
```
scaleX/Y: 0.85 → 1.0
alpha: 0 → 1
duration: 220ms
interpolator: cubic-bezier(0.2, 0, 0, 1)
```

### Đóng menu
```
scaleX/Y: 1.0 → 0.88
alpha: 1 → 0
duration: 180ms
```

### Bấm module / toggle
```
scale: 1.0 → 0.96 → 1.0
duration: 80ms + 120ms
+ ripple hoặc glow flash màu accent
```

### Chuyển tab
```
slide ngang + fade 150ms
```

## Layout gợi ý

```
[ Header: APOLLON · v6.71 · 1.26.60 ]
[ Search bar ]
[ Tab: Chiến đấu | Di chuyển | Hình ảnh | Khác | Cài đặt ]
[ Danh sách module (scroll) ]
[ Footer: Config / Watermark (có thể ẩn) ]
```
