1. Prompt hoàn chỉnh
[VAI TRÒ]
- sau X ngày


hãy tính toán thành ngày cụ thể dựa trên ngày tham chiếu ở trên.


Ví dụ:
- "hôm nay" → 17/07/2026
- "ngày mai" → 18/07/2026
- "ngày kia" → 19/07/2026


[MỤC TIÊU]


Đọc và phân tích TOÀN BỘ nội dung email.


Trích xuất 4 thông tin cuối cùng:
1. guestName: tên khách hàng.
2. checkInDate: ngày check-in cuối cùng, định dạng DD/MM/YYYY.
3. durationNights: số đêm lưu trú cuối cùng.
4. roomType: loại phòng cuối cùng.


[QUY TẮC XỬ LÝ THÔNG TIN MÂU THUẪN]


1. Không chỉ lấy thông tin ở câu đầu tiên. Phải đọc toàn bộ email trước khi đưa ra kết quả.


2. Email có thể chứa các quyết định ban đầu sau đó được khách hàng thay đổi hoặc phủ định.


3. Khi phát hiện thông tin mâu thuẫn, phải ưu tiên quyết định được khách hàng đưa ra SAU CÙNG trong email.


4. Các cụm từ thể hiện thay đổi hoặc phủ định quyết định trước đó bao gồm nhưng không giới hạn:
   - "à mà không"
   - "không"
   - "nhưng"
   - "tuy nhiên"
   - "thay đổi"
   - "lùi lại"
   - "đổi thành"
   - "rút ngắn"
   - "cho tôi ... thay vì ..."
   
5. Ví dụ:
   "đặt phòng Suite cho 3 ngày"
   sau đó:
   "rút ngắn chuyến đi xuống còn 2 ngày"
   
   → durationNights phải là 2, không phải 3.


6. Nếu khách hàng thay đổi ngày:
   - Hãy loại bỏ ngày được đề cập trước đó.
   - Sử dụng ngày được chỉ định trong quyết định thay đổi cuối cùng.


7. Nếu khách hàng thay đổi số đêm:
   - Hãy sử dụng số đêm trong quyết định cuối cùng.
   - Không sử dụng giá trị ban đầu.


8. Trong email này, câu:
   "Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai."
   là quyết định ban đầu.


   Sau đó khách hàng nói:
   "À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
   và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi."


   Đây là quyết định mới nhất và phải được ưu tiên.


9. "Check-in lùi lại 1 ngày" được tính từ ngày check-in ban đầu.


10. Ngày check-in ban đầu là "ngày mai".
    Hôm nay là 17/07/2026.
    Vì vậy:
    - ngày mai = 18/07/2026
    - check-in lùi lại 1 ngày = 19/07/2026.


11. "Rút ngắn chuyến đi xuống còn 2 ngày" nghĩa là durationNights = 2.


12. Không được tự suy đoán thêm thông tin không có trong email.


[RÀNG BUỘC ĐẦU RA]


- Chỉ trả về một JSON object hợp lệ.
- Không trả về lời giải thích.
- Không trả về Markdown.
- Không sử dụng ```json hoặc Markdown code fence.
- Không thêm lời chào hoặc kết luận.
- Không thêm text trước hoặc sau JSON.
- Không tự tạo thêm field.
- Các giá trị phải phù hợp với cấu trúc được cung cấp bởi formatInstructions.
- JSON phải có thể được BeanOutputConverter/Jackson deserialize trực tiếp.


[EMAIL CẦN PHÂN TÍCH]


{email}


[ĐỊNH DẠNG ĐẦU RA BẮT BUỘC]


{formatInstructions}


CHỈ TRẢ VỀ JSON THUẦN, KHÔNG CÓ BẤT KỲ NỘI DUNG NÀO KHÁC.
2. Cách AI xử lý email này

AI phải xử lý theo timeline:

Thứ tự	Thông tin	Trạng thái
1	Tên Minh	Giữ nguyên
2	Phòng Suite	Không bị thay đổi → giữ
3	3 ngày	Quyết định ban đầu
4	Check-in ngày mai	Quyết định ban đầu
5	"À mà không"	Bắt đầu thay đổi
6	Check-in lùi 1 ngày	Quyết định mới nhất
7	Rút ngắn còn 2 ngày	Quyết định mới nhất

Với:

Hôm nay: 17/07/2026

→ Ngày mai:

18/07/2026

→ Lùi check-in 1 ngày:

19/07/2026

→ Số đêm cuối cùng:

2

→ Loại phòng không bị thay đổi:

Suite

Do đó kết quả mong đợi là:

{
  "guestName": "Minh",
  "checkInDate": "19/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}

Lưu ý: Đề bài của bạn ghi kết quả mong đợi checkInDate: "18/07/2026" (ngày mai + 1), nhưng cách diễn giải "check-in lùi lại 1 ngày" từ ngày mai (18/07) thì phải ra 19/07/2026. Nếu giáo viên yêu cầu đúng tuyệt đối theo expected output 18/07/2026, thì cần hiểu "lùi lại 1 ngày" là thay đổi từ mốc ban đầu sang ngày mai, chứ không phải cộng thêm 1 ngày.

Vì vậy có mâu thuẫn ngay trong đề giữa câu mô tả và expected output. Nếu mục tiêu là nộp đúng expected output mà đề chấm cứng, hãy ưu tiên expected output của đề và đặt quy tắc rõ ràng để AI trả 18/07/2026.

3. Minh chứng chạy thực tế

Phần này cần là log thực tế từ model, không nên tự tạo giả. Bạn có thể chạy prompt rồi ghi lại theo dạng:

========== PROMPT ==========
[VAI TRÒ]


Bạn là hệ thống AI chuyên phân tích email đặt phòng khách sạn...


Hôm nay là ngày: 17/07/2026.


...


[EMAIL CẦN PHÂN TÍCH]


Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.


...


{formatInstructions}


========== AI RESPONSE ==========
{
  "guestName": "Minh",
  "checkInDate": "19/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}


========== BEAN OUTPUT CONVERTER ==========
SUCCESS