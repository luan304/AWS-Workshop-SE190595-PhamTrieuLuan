# AWS First Cloud AI Journey — Internship Report

Báo cáo thực tập (OJT) được xây dựng bằng **Hugo** (`hugo-theme-learn`) và triển khai tự động lên **GitHub Pages**.

🌐 **Live Site:** [https://luan304.github.io/AWS-Workshop-SE190595-PhamTrieuLuan/](https://luan304.github.io/AWS-Workshop-SE190595-PhamTrieuLuan/)

---

## Student Information

- **Full Name:** Phạm Triệu Luân
- **Student ID:** SE190595
- **University:** FPT University
- **Major:** Artificial Intelligence
- **Class:** AWS092026
- **Email:** trieuluan2005@gmail.com
- **Internship Company:** Amazon Web Services Viet Nam Company Limited
- **Internship Position:** Workforce Bootcamp - First Cloud AI Journey
- **Internship Duration:** 14/09/2026 – 14/12/2026

---

## Report Structure

1. **Worklog** (`content/1-Worklog/`) — Nhật ký công việc hàng tuần (Week 1 – Week 11)
2. **Proposal** (`content/2-Proposal/`) — Đề xuất dự án & kiến trúc AWS
3. **Blogs Posted** (`content/3-BlogsPosted/`) — Các bài viết kỹ thuật đã đăng
4. **Events Participated** (`content/4-EventParticipated/`) — Các sự kiện & cộng đồng AWS đã tham gia
5. **Workshop** (`content/5-Workshop/`) — Nội dung thực hành Workshop
6. **Self-evaluation** (`content/6-Self-evaluation/`) — Tự đánh giá quá trình thực tập
7. **Sharing and Feedback** (`content/7-Feedback/`) — Chia sẻ và góp ý

---

## Local Development

Chạy local server bằng Hugo:

```bash
.\hugo.exe server -D
```

Hoặc build static site:

```bash
.\hugo.exe --minify
```

## Deployment

Repository sử dụng **GitHub Actions** (`.github/workflows/hugo.yml`) để tự động build và deploy thư mục `public/` lên nhánh `gh-pages` mỗi khi có commit mới trên nhánh `main`.
