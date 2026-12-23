# 🎄 Christmas Tree Share

> Website tạo cây thông Noel 3D tương tác, cho phép mọi người **upload ảnh riêng**, tạo **link + QR riêng** để chia sẻ.

Dựa trên dự án [Christmas Tree Ultra](https://github.com/FronNian/Christmas-Tree-Ultra) (fork từ [moleculemmeng020425/christmas-tree](https://github.com/moleculemmeng020425/christmas-tree)).

## ✨ Tính năng chính

- Cây thông 3D cao cấp với 45.000+ particle + hiệu ứng Bloom
- Ảnh Polaroid treo trên cây (double-sided)
- **Upload ảnh → tạo link riêng + QR code** để gửi bạn bè
- Điều khiển bằng cử chỉ tay (MediaPipe)
- Nhạc Giáng sinh + lyric
- Tối ưu mobile

## 🚀 Cách chạy nhanh

```bash
# Clone repo gốc đầy đủ (có sẵn ảnh demo + wasm)
git clone https://github.com/FronNian/Christmas-Tree-Ultra.git
cd Christmas-Tree-Ultra

# Cài dependency
pnpm install   # hoặc npm install

# Copy env
cp .env.example .env

# Chạy
pnpm dev
```

Mở trình duyệt → vào trang Share → upload ảnh của bạn → tạo link + QR.

## 📤 Chia sẻ (Share)

- Ảnh được lưu dạng base64 trong localStorage (giới hạn ~50MB, hết hạn 7 ngày)
- Muốn lưu lâu dài hơn: cấu hình Cloudflare R2 (xem thư mục `cloudflare-worker` và `r2-server`)

## 🖼️ Thay ảnh

1. Đặt ảnh vào `public/photos/`
2. Đặt tên `top.jpg` (ảnh đỉnh) + `1.jpg`, `2.jpg`...
3. Sửa số lượng trong code nếu cần

## 📄 License

GPL-3.0 (theo dự án gốc Ultra)

---

**Repo này** được tạo để bạn dễ theo dõi / deploy.  
Muốn bản đầy đủ (có ảnh demo + wasm) hãy clone từ [FronNian/Christmas-Tree-Ultra](https://github.com/FronNian/Christmas-Tree-Ultra).

Merry Christmas! 🎄✨
