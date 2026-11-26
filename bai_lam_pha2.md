# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 08
- **Họ tên:**Nguyễn Thế Huy
- **Lớp:**CNTT3
- **Link repository Pha2:**https://github.com/mrwe08/HN-KS26-CNTT3_PromptAI_H02
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**KET QUA AI**

```text
```json
[
  {
    "ma_dich_vu": "TRAM",
    "ngay_hen": "2026-12-17",
    "nguoi_lon": 2,
    "tre_em": 1,
    "khung_gio": "chieu",
    "ghi_chu": null
  },
  {
    "ma_dich_vu": "CAOVOI",
    "ngay_hen": "2027-01-06",
    "nguoi_lon": 3,
    "tre_em": 0,
    "khung_gio": null,
    "ghi_chu": "1 người bị tiểu đường"
  },
  {
    "ma_dich_vu": "TAYTRANG",
    "ngay_hen": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "khung_gio": "sang",
    "ghi_chu": "1 người dị ứng thuốc tê"
  }
]

```
```

**Link trò chuyện:**https://share.gemini.google/9ZbVBDar4uSj

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
* **Tiền người lớn:** $6 \times 350.000 = 2.100.000\text{ đồng}$
* **Tiền trẻ em:** Trẻ 7 tuổi và 11 tuổi (từ 6 đến 12 tuổi) tính 80%: $2 \times 350.000 \times 80\% = 560.000\text{ đồng}$. Bé 4 tuổi (dưới 6 tuổi) miễn phí: $0\text{ đồng}$. Tổng tiền trẻ em: $560.000\text{ đồng}$.
* **Tổng dịch vụ:** $2.100.000 + 560.000 = 2.660.000\text{ đồng}$
* **Giảm giá nhóm:** Nhóm có 6 người lớn (từ 5 người lớn trở lên), giảm 10% trên tiền dịch vụ: $2.660.000 \times 10\% = 266.000\text{ đồng}$ (tiền dịch vụ sau giảm: $2.660.000 - 266.000 = 2.394.000\text{ đồng}$).
* **Phí X-quang:** $3 \times 150.000 = 450.000\text{ đồng}$
* **Tổng tiền:** $2.394.000 + 450.000 = 2.844.000\text{ đồng}$

[RESULT: 2.844.000 đồng]
```

**Link trò chuyện:**https://share.gemini.google/tcwI4rIZyd3C

### b) Kiểm tra kết quả AI

AI đúng
## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
```json
{
  "loai_su_co": "tre_hen",
  "thiet_bi": false,
  "bac_si": false,
  "khac": false,
  "so_khach": 3,
  "so_lan_hen_bi_tre": 2,
  "tom_tat": "Gia đình 3 người phải chờ hơn 1 tiếng trong cả 2 lần hẹn cạo vôi răng."
}

```
```

**Link trò chuyện:**https://share.gemini.google/XabO2r6tHV5I

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
```markdown
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| :--- | :--- | :--- | :--- |
| **Đúng thông tin (50%)** | 0/5 | - **Câu bị lỗi:** "Trám răng bên em 450k/răng thôi..."<br>- **Lý do sai:** Báo sai giá niêm yết của trung tâm (450.000đ thay vì 500.000đ/răng).<br>- **Câu bị lỗi:** "...Bong sau 8 tháng thì em làm lại free cho anh nha."<br>- **Lý do sai:** Sai chính sách bảo hành (sau 8 tháng thuộc giai đoạn từ tháng 7 đến tháng 12 nên chỉ được giảm 50%, không phải miễn phí). | "Dạ hiện tại dịch vụ trám răng thẩm mỹ bên em có giá 500.000 đồng/răng. Nếu miếng trám bị bong sau 8 tháng, anh sẽ được áp dụng chính sách bảo hành giảm 50% chi phí làm lại ạ." |
| **Đầy đủ (30%)** | 2/3 | - **Câu bị lỗi:** "Cần gì cứ inbox em ạ!"<br>- **Lý do sai:** Đã trả lời đủ 2 câu hỏi của khách nhưng thiếu bước mời khách cung cấp ngày hẹn và khung giờ cụ thể để đặt lịch. | "Anh dự định ghé phòng khám vào ngày nào và khung giờ nào để em hỗ trợ đặt lịch hẹn cho mình ạ?" |
| **Giọng điệu (20%)** | 0.5/2 | - **Câu bị lỗi:** "...450k/răng thôi...", "...làm lại free cho anh nha.", "Cần gì cứ inbox em ạ!"<br>- **Lý do sai:** Sử dụng nhiều từ ngữ viết tắt, tiếng lóng và khẩu ngữ suồng sã ("450k", "free", "nha", "inbox"), thiếu tính chuyên nghiệp. | Thay thế các từ ngữ suồng sã bằng văn phong chuẩn mực: "450k" -> "500.000 đồng", "free" -> "miễn phí", "nha" -> "ạ", "inbox" -> "nhắn tin". |
| **Tổng điểm** | **2.5/10** | | |

```
```

**Link trò chuyện:**https://share.gemini.google/ycpCYidpQUvh
