# Du Học Đài Loan - EIM Landing Page (Modular Structure)

## 📁 Cấu trúc thư mục

```
stitch_landing_page_study_abroad_taiwan (1)/
├── index.html                 # File chính - load tất cả sections
├── code.html                  # File gốc (backup)
└── sections/                  # Thư mục chứa các section riêng biệt
    ├── header.html           # Navigation bar
    ├── hero.html             # Hero section với CTA
    ├── stats.html            # Thành tựu & con số biết nói
    ├── why-taiwan.html       # Tại sao chọn Đài Loan
    ├── programs.html         # Các chương trình du học
    ├── roadmap.html          # Lộ trình du học
    ├── gallery.html          # EIM trong mắt đối tác
    ├── team.html             # Đội ngũ founder & cố vấn
    ├── testimonials.html     # Học sinh nói gì về EIM
    ├── contact.html          # Form đăng ký tư vấn
    └── footer.html           # Footer với thông tin liên hệ
```

## 🚀 Cách sử dụng

### 1. Chạy local (cần web server)

Do sử dụng JavaScript `fetch()` để load sections, bạn cần chạy qua web server:

**Option A: Sử dụng Python**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Option B: Sử dụng Node.js**
```bash
npx http-server -p 8000
```

**Option C: Sử dụng PHP**
```bash
php -S localhost:8000
```

Sau đó truy cập: `http://localhost:8000`

### 2. Deploy lên hosting

Upload toàn bộ thư mục lên hosting, đảm bảo giữ nguyên cấu trúc thư mục.

## 📝 Chỉnh sửa nội dung

Mỗi section là một file HTML độc lập trong thư mục `sections/`:

- **HTML**: Nội dung chính của section
- **CSS**: Trong thẻ `<style>` ở cuối mỗi section
- **JavaScript**: Trong thẻ `<script>` ở cuối mỗi section

### Ví dụ chỉnh sửa Hero Section:

1. Mở file `sections/hero.html`
2. Tìm và sửa nội dung cần thay đổi
3. Lưu file
4. Refresh trình duyệt

## 🎨 Tùy chỉnh theme

Màu sắc và font được định nghĩa trong `index.html`:

```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: "#FF4F4F",        // Màu chính
                "background-light": "#F8FAFC",
                "background-dark": "#0F172A",
            },
        },
    },
};
```

## 🔧 Tính năng của từng section

### Header (header.html)
- Navigation menu responsive
- Dark mode toggle
- Sticky header với scroll effect

### Hero (hero.html)
- Hero banner với gradient background
- CTA button
- Social proof (1000+ học sinh)

### Stats (stats.html)
- 4 thẻ thống kê với hover effects
- Responsive grid layout

### Why Taiwan (why-taiwan.html)
- 4 lý do chọn Đài Loan
- Image cards với overlay text

### Programs (programs.html)
- 2 chương trình chính
- Hover effects và animations

### Roadmap (roadmap.html)
- Timeline 7 bước
- Vertical layout với connecting line

### Gallery (gallery.html)
- Masonry layout (3 columns)
- 14 ảnh đối tác & học sinh

### Team (team.html)
- 3 founder profiles
- Avatar với badges

### Testimonials (testimonials.html)
- Carousel slider
- 5 testimonials
- Navigation arrows & dots

### Contact (contact.html)
- Contact form với validation
- VibePress compatible (data-vibe="form")
- Responsive 2-column layout

### Footer (footer.html)
- Company info
- Social media links
- QR code Zalo

## 🌐 Tương thích WordPress

File `contact.html` sử dụng `data-vibe="form"` để tương thích với VibePress/WordPress.

Khi import vào WordPress, form sẽ tự động chuyển đổi sang Contact Form 7.

## 📱 Responsive Design

Tất cả sections đều responsive với breakpoints:
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 🎯 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📞 Hỗ trợ

Nếu cần hỗ trợ, liên hệ:
- Hotline: 093 66 99 458
- Email: contact@eim.edu.vn

---

**Phiên bản**: 1.0.0  
**Cập nhật**: 27/12/2025
