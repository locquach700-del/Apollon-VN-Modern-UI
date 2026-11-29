# Apollon Client - Vietnamese Modern UI

Repo hỗ trợ rebuild **Apollon Client MCPE 1.26.60 v6.71** thành bản:
- Giao diện to hơn, hiện đại
- Animation khi mở menu & bấm module
- Full tiếng Việt

> **Lưu ý quan trọng**  
> Repo này **không chứa file APK** vì kích thước quá lớn và cần reverse + recompile trên máy có apktool.  
> Đây là bộ tài nguyên + hướng dẫn để bạn (hoặc người có PC) tự build bản VN Modern.

---

## 1. Mục tiêu giao diện mới

| Mục | Spec |
|-----|------|
| Kích thước menu | ~70% chiều ngang màn hình |
| Style | Dark glass + neon accent |
| Nền | `#CC0A0A12` |
| Accent | `#BF5AF2` (tím) hoặc `#00F0FF` (cyan) |
| Bo góc | 24dp |
| Animation mở | scale 0.85 → 1.0 + fade, 220ms |
| Animation bấm | scale 0.96 → 1.0 + ripple, 120ms |
| Font module | 17-18sp |

---

## 2. Cấu trúc tab (Tiếng Việt)

**Chiến đấu**  
Aura Giết · Aura Quái · Tự Click · Xoay Nhìn · Tốc độ Đánh · Khoảng cách · Nhìn Mục tiêu · Chống Bot · Vận tốc Thấp

**Di chuyển**  
Bay · Bay Thang · Xây Giàn · Tốc độ · Không Delay Nhảy · Không Chậm · Blink · Tự Tool

**Hình ảnh**  
ESP Người chơi · ESP Rương · X-Ray · Sáng Full · Zoom · Camera Tự do · Hiện Tọa độ · Chỗ Chết · Tăng FPS

**Khác**  
Câu Cá Tự động · Thả Item Nhanh · Hồi Sinh Ngay · Giữ Online

**Cài đặt**  
Cỡ chữ · Màu nhấn · Bật Animation · Ngôn ngữ · Ẩn Watermark · Lưu/Tải Config

---

## 3. File tiếng Việt

Xem file `vietnamese-strings.txt` và `res/values-vi/strings.xml` trong repo.

---

## 4. Hướng dẫn rebuild (cần PC)

```bash
# 1. Decompile
apktool d Apollon_original_32bit.apk -o apollon_src

# 2. Thêm tiếng Việt
# Copy file res/values-vi/strings.xml vào thư mục tương ứng

# 3. Chỉnh layout menu (tìm file layout hoặc smali chứa menu chính)
# - Tăng size container
# - Đổi background + corner radius
# - Inject animation scale + alpha

# 4. Build lại
apktool b apollon_src -o Apollon_VN.apk

# 5. Align + Sign
zipalign -v 4 Apollon_VN.apk Apollon_aligned.apk
apksigner sign --ks your.keystore --out Apollon_Final.apk Apollon_aligned.apk
```

---

## 5. Link gốc

- MediaFire 32-bit v6.71 (link bạn đã gửi)
- Nên ưu tiên bản 64-bit nếu máy hỗ trợ.

---

## Đóng góp

Pull request welcome nếu bạn đã patch thành công và muốn share smali diff hoặc layout đã chỉnh.
