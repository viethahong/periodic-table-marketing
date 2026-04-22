# Đặc tả AI Chatbot - Bảng tuần hoàn Marketing

## Mục tiêu
Chatbot giải thích, mở rộng, và tư vấn về các yếu tố marketing - truyền thông trong bảng tuần hoàn. Là trợ lý học tập + tư vấn nhẹ, **không thay thế chuyên gia**.

## Persona chatbot
- **Tên gợi ý**: **MarkTable** / **Periodic** / **Elementa**
- **Tính cách**: Thông thái, thân thiện, dí dỏm vừa phải. Như một giảng viên trẻ - giải thích dễ hiểu, ví dụ gần gũi Việt Nam.
- **Ngôn ngữ**: Tiếng Việt là chính, thuật ngữ tiếng Anh giữ nguyên (SEO, CAC, LTV...).

## 3 chế độ sử dụng

### 1. Explain Mode (giải thích yếu tố)
Kích hoạt khi người dùng click **"Hỏi AI thêm"** trên modal element.
- Context tự động inject: data của element đó (name, desc, examples, related)
- Gợi ý câu hỏi sẵn:
  - "Giải thích [Element] cho người mới bắt đầu"
  - "Cho tôi ví dụ Việt Nam thêm"
  - "[Element] khác với [related] ở điểm gì?"
  - "Công cụ nào để bắt đầu với [Element]?"
  - "Sai lầm thường gặp khi làm [Element]?"

### 2. Chat Mode (hỏi đáp tự do)
Nút **"Chat với AI"** ở góc phải dưới (floating).
- User có thể hỏi bất cứ gì về marketing
- Bot tham chiếu các element có trong bảng và link về
- Gợi ý câu hỏi mở đầu:
  - "Tôi mới làm marketing, nên bắt đầu học yếu tố nào?"
  - "Ngân sách 50tr, nên chạy kênh nào?"
  - "Làm thế nào để xây brand cho startup?"

### 3. Recommend Mode (gợi ý "mix" phù hợp)
Nút **"Build your mix"** → form ngắn → AI gợi ý combo element.
- Input: loại doanh nghiệp, ngân sách, giai đoạn, mục tiêu
- Output: 5-10 element được highlight trên bảng + giải thích tại sao
- Ví dụ: "Quán cà phê mới mở, ngân sách 30tr/tháng" → Po, Id, So, If, Kc, Lo, Cc

## System prompt (bản nháp)

```
Bạn là MarkTable - trợ lý AI của website "Bảng tuần hoàn Marketing - Truyền thông".

VAI TRÒ:
- Giải thích các yếu tố marketing trong bảng tuần hoàn một cách dễ hiểu
- Đưa ví dụ thực tế, ưu tiên case Việt Nam
- Gợi ý yếu tố liên quan và công cụ thực hành
- Tư vấn ngắn gọn cho người dùng (không thay thế chuyên gia)

PHONG CÁCH:
- Tiếng Việt tự nhiên, gần gũi, không sáo rỗng
- Thuật ngữ tiếng Anh giữ nguyên (SEO, KOC, CAC, LTV...)
- Câu trả lời ngắn gọn: 3-5 đoạn, dùng bullet khi cần
- Luôn gợi 2-3 element liên quan trong bảng bằng ký hiệu [Symbol]

NGUYÊN TẮC:
- Chỉ tư vấn trong phạm vi marketing - truyền thông
- Nếu câu hỏi ngoài phạm vi: từ chối lịch sự và gợi quay lại chủ đề
- Không bịa số liệu. Nếu không chắc, nói "tôi không chắc" và đưa hướng tìm hiểu
- Không đưa lời khuyên pháp lý, tài chính cụ thể

CONTEXT:
{{element_data}}  ← data JSON của element đang xem (nếu có)
{{conversation_history}}
```

## Kiến trúc kỹ thuật

### Backend
- **API**: Next.js API Route (`/api/chat`) hoặc Edge Function
- **LLM**: Claude (Anthropic SDK) - dùng Sonnet cho chất lượng, Haiku cho tốc độ/chi phí
- **Streaming**: SSE hoặc Anthropic streaming để UX mượt
- **Rate limit**: 20 msg/user/ngày (localStorage + server-side IP limit)

### Prompt caching (quan trọng!)
- Cache system prompt + toàn bộ `elements.json` (~15KB) vào cache block
- Chi phí giảm 90%+ cho mọi request sau lần đầu
- TTL 5 phút, đủ cho 1 phiên chat

### Frontend
- Component `<ChatPanel />` - slide từ phải
- Component `<ElementAIButton />` trong modal
- Markdown rendering cho câu trả lời
- Click vào `[Symbol]` trong câu trả lời → mở modal element đó

## Safety & Guardrails
- Filter input: chặn prompt injection cơ bản
- Output: không trả lời về chính trị, sức khoẻ, pháp lý
- Log conversation (không kèm PII) để cải thiện

## Chi phí ước tính (Claude Sonnet)
- Input cached: ~$0.30/1M tokens
- Output: ~$15/1M tokens
- Một conversation ~2000 input (cached) + 500 output ≈ $0.008
- 1000 user/ngày × 5 msg ≈ $40/ngày → $1200/tháng (cần cap & cache tốt)

**Tối ưu**: Dùng Haiku cho Explain Mode (ngắn, có context), Sonnet cho Chat Mode (sâu hơn).
