# Bảng Tuần Hoàn Marketing - Marketing Periodic Table

![Preview](https://raw.githubusercontent.com/viethahong/periodic-table-marketing/main/preview.png) *(Vui lòng cập nhật link ảnh preview sau khi đẩy lên)*

Hệ sinh thái **81 Nguyên tố Tiếp thị & Truyền thông** được thiết kế dưới dạng Bảng tuần hoàn tương tác. Một công cụ giúp các Marketer, Content Creator và Chủ doanh nghiệp dễ dàng tra cứu, hệ thống hóa kiến thức và xây dựng chiến lược marketing bài bản.

## ✨ Tính năng nổi bật

- **81 Nguyên tố Marketing**: Được phân loại thành 9 nhóm màu sắc riêng biệt (Strategy, Content, Social, Digital, PR, Event, Metrics, Trends, tools).
- **Chi tiết Nguyên tố**: Xem định nghĩa, ví dụ thực tiễn và các công cụ hỗ trợ cho từng nguyên tố.
- **My Strategy Mix**: Xây dựng và phối hợp các nguyên tố để tạo thành một chiến lược Marketing cụ thể. Xuất chiến lược dưới dạng hình ảnh (PNG) để chia sẻ hoặc lưu trữ.
- **MarkTable AI**: Trợ lý AI tích hợp (hỗ trợ Claude, GPT, Gemini) giúp giải đáp thắc mắc, phân tích sâu về các nguyên tố và tư vấn chiến lược dựa trên dữ liệu bảng.
- **Thiết kế Cyber-Premium**: Giao diện hiện đại, hiệu ứng mượt mà, tối ưu trải nghiệm người dùng trên cả máy tính và thiết bị di động.

## 🛠 Công nghệ sử dụng

- **Frontend**: [Vue.js 3](https://vuejs.org/) (Composition API)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Animation**: [GSAP](https://greensock.com/gsap/) (GreenSock Animation Platform)
- **Icons**: [Lucide Icons](https://lucide.dev/)
- **AI Integration**: Tích hợp API của Anthropic (Claude), OpenAI (GPT) và Google (Gemini).
- **Utility**: `html2canvas` để xuất ảnh chiến lược.

## 🚀 Hướng dẫn sử dụng

1. **Tra cứu**: Nhấn vào bất kỳ nguyên tố nào trên bảng để xem chi tiết.
2. **Lọc theo nhóm**: Sử dụng các nút phân loại ở góc trên để lọc các nguyên tố cùng nhóm.
3. **Xây dựng chiến lược**:
   - Nhấn "Thêm vào chiến lược" trong cửa sổ chi tiết nguyên tố.
   - Nhấn nút "CHIẾN LƯỢC" ở thanh menu để quản lý danh sách đã chọn.
   - Nhấn "XUẤT CHIẾN LƯỢC (PNG)" để tải về file ảnh.
4. **Hỏi đáp với AI**:
   - Nhấn vào biểu tượng Chatbot ở góc dưới bên phải hoặc nút "Hỏi AI thêm" trong chi tiết nguyên tố.
   - Cần cấu hình **API Key** trong phần **Cài đặt** (biểu tượng bánh răng) để sử dụng tính năng này.

## 📦 Cấu trúc dự án

```text
.
├── index.html          # File giao diện chính
├── content/
│   ├── elements-data.js # Dữ liệu 81 nguyên tố và nhóm
│   └── ...             # Các tài liệu mô tả khác
└── README.md           # Hướng dẫn này
```

## 🤝 Đóng góp

Mọi ý đóng góp về nội dung (định nghĩa nguyên tố, ví dụ) hoặc tính năng kỹ thuật đều được chào đón. Vui lòng tạo Issue hoặc gửi Pull Request.

---
Phát triển bởi [Viet Ha Hong](https://github.com/viethahong)
