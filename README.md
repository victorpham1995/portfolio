# Victor Pham — Senior QA Engineer Portfolio

Portfolio tĩnh (Static HTML5 + CSS + Vanilla JS) cho **Victor Pham (Pham Hoang Long)** — Senior Quality Assurance Engineer & Test Lead, triển khai trên GitHub Pages (`/portfolio/`).

## Tính năng chính
- **Pair 1 Studio Theme + Auto System Theme Mode:** Tự động nhận diện `prefers-color-scheme` không nháy trang (FOUC-free) giữa **Swiss Obsidian** (`#0A0A0C` + `#10B981`) và **Warm Paper** (`#F6F4EF` + `#0F766E`), kèm nút chuyển `System / Dark / Light`.
- **Kiến trúc tĩnh gọn nhẹ:** Một file `index.html` (kèm bản fallback `404.html` và bản nén `index.html.gz`), `manifest.json`, `sitemap.xml`, `robots.txt` và `assets/`.

## Chạy local & nén bản build
```bash
npm start      # Chạy server tại http://localhost:8080/ và /portfolio/
npm run compress  # Tạo lại index.html.gz từ index.html
```
