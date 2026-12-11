# OneDay GEO & SEO Writer (AI Agent Skill)

> **AI Agent Skill giúp viết bài blog & landing page chuẩn SEO + GEO (Generative Engine Optimization) cho mọi website, giúp Google AI Overviews, ChatGPT, Gemini và Perplexity dễ đọc và trích dẫn nguyên văn.**  
> Chia sẻ miễn phí bởi **[OneDay Software (oneday.vn)](https://oneday.vn/ai-skills-plugins/)**.

---

## 1. Dùng làm gì?
- **Chuẩn hóa cấu trúc bài viết cho AI Search (GEO):** Tự động ép AI mở đầu bằng đoạn **Answer-First (2–3 câu)** trả lời thẳng vào câu hỏi của người tìm kiếm.
- **Tăng tỷ lệ hiển thị Rich Results & trích dẫn:** Tự động tạo bảng so sánh, quy trình từng bước, **4–6 câu FAQ** (`40–80` từ/câu) và **JSON-LD Schema** (`Article` / `SoftwareApplication` + `FAQPage`).
- **Chống AI bịa đặt số liệu:** Ràng buộc AI chỉ dùng thông số/tính năng từ tài liệu nguồn thật của doanh nghiệp.
- **Áp dụng cho mọi ngành & mọi nền tảng:** WordPress, Next.js, Shopify, Web tĩnh...

---

## 2. Cài đặt & Cấu hình

### Bước 1: Copy thư mục Skill vào AI Agent của bạn
Tải repo này về và copy thư mục chứa `SKILL.md` vào đúng vị trí theo công cụ bạn đang dùng:

- **Antigravity / Gemini:**
  - Dùng cho riêng 1 dự án: `<thu-muc-du-an>/.agents/skills/oneday-geo-seo-writer/`
  - Dùng toàn cục mọi dự án: `~/.gemini/config/skills/oneday-geo-seo-writer/`
- **Claude Code / Cursor / Codex:**
  - Đặt vào `<thu-muc-du-an>/.agents/skills/oneday-geo-seo-writer/` (hoặc `.claude/skills/oneday-geo-seo-writer/`).

### Bước 2: Chuẩn bị tài liệu nguồn (Khuyến nghị)
Đặt 1 file mô tả sản phẩm/dịch vụ thật của doanh nghiệp bạn (ví dụ `llms-full.txt` hoặc `product-brief.md`) trong thư mục dự án để AI lấy đúng số liệu, tránh bịa đặt.

### Bước 3: Tùy biến Schema mẫu cho thương hiệu của bạn
Mở file `templates/schema-article-faq.json` và thay `"OneDay Software"` / `"https://oneday.vn/"` bằng tên công ty và domain của bạn.

---

## 3. Cách thực hiện & Ví dụ mẫu

### Bước thực hiện
1. Mở AI Agent trong dự án đã cài Skill.
2. Gọi tên skill `oneday-geo-seo-writer` kèm chủ đề bài viết, từ khóa chính và link tài liệu nguồn của bạn.
3. AI sẽ tự động xuất ra: **Tiêu đề SEO (`<= 60` ký tự) + Meta Description (`<= 155` ký tự) + Bài viết HTML/Markdown chuẩn GEO + Bảng so sánh + 4–6 FAQ + JSON-LD Schema**.

### Ví dụ Prompt mẫu
```text
Hãy dùng skill oneday-geo-seo-writer để viết bài blog chuẩn SEO & GEO:
- Chủ đề: Phần mềm quản lý bảo trì thiết bị CMMS cho nhà máy vừa và nhỏ
- Từ khóa chính: phần mềm quản lý bảo trì thiết bị
- Nguồn dữ liệu thật: đọc file ./product-brief.md (không tự bịa số liệu khách hàng)
- Liên kết nội bộ cần chèn: /san-pham/cmms/, /bang-gia/, /lien-he/
- Định dạng đầu ra: HTML sạch để dán vào WordPress + JSON-LD Schema ở cuối bài.
```

### Ví dụ Cấu trúc Đầu ra Mẫu (Tóm tắt)
```html
<!-- Answer-First: 2-3 câu trả lời trực tiếp để AI trích dẫn -->
<p><strong>Phần mềm quản lý bảo trì thiết bị (CMMS)</strong> giúp doanh nghiệp số hóa lịch bảo dưỡng định kỳ, theo dõi phiếu sửa chữa và kiểm soát tồn kho phụ tùng theo thời gian thực. Thay vì ghi chép Excel rời rạc, hệ thống tự động nhắc lịch bảo trì phòng ngừa giúp giảm thời gian dừng máy ngoài kế hoạch.</p>

<h2>So sánh Quản lý bảo trì bằng Excel vs Phần mềm CMMS</h2>
<table>
  <thead><tr><th>Tiêu chí</th><th>Excel / Giấy tờ</th><th>Phần mềm CMMS</th></tr></thead>
  <tbody>
    <tr><td>Nhắc lịch bảo dưỡng</td><td>Kiểm tra thủ công, dễ sót lịch</td><td>Tự động cảnh báo trước hạn</td></tr>
    <tr><td>Lịch sử sửa chữa máy</td><td>Phân tán theo từng file</td><td>Lưu tập trung theo mã QR từng thiết bị</td></tr>
  </tbody>
</table>

<h2>Câu hỏi thường gặp (FAQ)</h2>
<h3>1. Nhà máy có 20–50 thiết bị có cần dùng CMMS không?</h3>
<p>Có. Với quy mô 20–50 thiết bị, việc quản lý lịch thay dầu, kiểm định an toàn và phụ tùng bằng Excel dễ gây bỏ sót hoặc trùng lặp. Triển khai CMMS gọn nhẹ giúp kỹ thuật viên quét QR kiểm tra lịch sử máy ngay tại xưởng và lưu vết đầy đủ.</p>
```

---
Phát triển bởi **Công ty TNHH Giải pháp Doanh nghiệp OneDay** — [https://oneday.vn](https://oneday.vn)
