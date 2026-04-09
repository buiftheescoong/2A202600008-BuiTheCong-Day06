# Individual reflection — Bùi Thế Công (2A202600008)

---

## 1. Role
Trong dự án này, em đảm nhận vai trò **Backend Developer** và cùng team trao đổi, hoàn thiện spec. Ngoài code tính năng, em tập trung vào việc thiết kế cấu trúc luồng người dùng (User Flow), phân tích yêu cầu sản phẩm dựa trên nguyên lý Augmentation (trợ lý ảo giáo dục), và vạch ra các kịch bản tương tác cốt lõi để đảm bảo hệ thống có khả năng xử lý rủi ro khi AI sai lệch.

## 2. Đóng góp cụ thể

**2.1. Hoàn thiện tài liệu đặc tả "2. User Stories — 4 paths" trong file `spec-final.md`**
*   **Vấn đề:** Các tài liệu spec AI thường chỉ vẽ ra chức năng khi AI làm đúng ("Happy path") nhưng lại bỏ qua trường hợp AI ảo giác (Hallucination), dẫn đến việc người dùng mất lòng tin và hệ thống không có luồng thu thập data để cải thiện.
*   **Giải pháp & Kỹ thuật:** Em đã vạch ra bảng 4 kịch bản tương tác: *Happy path, Low-confidence (AI không chắc chắn), Failure (AI sai) và Correction (Cơ chế người dùng tự báo sai/sửa)* cho toàn bộ 5 luồng tính năng cốt lõi (Tải tài liệu, Tóm tắt, Sinh Quiz, Hint, Chat).
*   **Output:** Hoàn thiện mục 2 trong file `spec-final.md` với thiết kế flow chặt chẽ, định hình tư duy phát triển tránh rủi ro, tạo nền tảng rõ ràng cho "Data Flywheel" để AI tự học lại từ correction log.

**2.2. Xây dựng bộ nhớ hội thoại (Memory conservation system)**
*   **Vấn đề:** Ở luồng Chat hỏi đáp tài liệu, nếu nối nguyên lịch sử nói chuyện (chat history) vào đầu vào của prompt trong thời gian dài sẽ đối mặt với rủi ro tràn context, khiến model tốn tài nguyên và tăng độ trễ response.
*   **Giải pháp & Kỹ thuật:** Cài đặt cơ chế nhận thức cửa sổ động (Sliding Window memory). Hệ thống tự đo lường giới hạn mức độ ghi nhớ để cắt giảm / tóm tắt bớt các câu không giá trị ở xa trong chuỗi message, chỉ giữ các context mới nhất nạp vào agent state.
*   **Output:** Trợ lý ảo AI Chatbot học tập luôn nhận diện được câu hỏi follow-up từ mạch trước đó một cách nối tiếp, đồng thời giữ chi phí gọi API được giới hạn (tối ưu token), không còn xảy ra lỗi tràn bộ nhớ ngữ cảnh. Đồng thời UI tự khôi phục đoạn Chat cũ khi User tải lại trình duyệt.

**2.3. Tối ưu luồng RAG và kiến trúc Streaming Pipeline**
*   **Vấn đề:** Khi tiến hành nạp các file tài liệu lớn vào hệ thống, quá trình đọc và vector hóa dữ liệu (embedding) mất nhiều thời gian và chạy block trên main loop, dẫn đến block UI (ứng dụng bị đơ), làm gián đoạn trải nghiệm người dùng.
*   **Giải pháp & Kỹ thuật:** Triển khai luồng xử lý bất đồng bộ kết hợp Streaming Generator trong Backend. Em đã tách các tác vụ tạo vector index mảng lớn chạy ngầm không block process chờ trả lời chat trên UI.
*   **Output:** Khắc phục triệt để lỗi đơ giao diện (Non-blocking UI), hệ thống thao tác mượt mà, phản hồi Chatbot RAG nhanh chóng.

**2.4. Sửa lỗi chức năng tự động sinh câu hỏi (Fix bug gen quiz)**
*   **Vấn đề:** Khi yêu cầu AI Tạo Quiz, nếu LLM sinh ra output quá dài sẽ vượt quá giới hạn token, output không phải 1 json hoàn chỉnh khiến hàm json.loads văng lỗi Crash hệ thống hỏng toàn bộ Quiz.
*   **Giải pháp & Kỹ thuật:** Cắm cờ response_mime_type="application/json", cưỡng chế 100% LLM không được sinh ký tự dư thừa (như Markdown/Câu chào hỏi) và thiết kế thuật toán dò chuỗi ngược: giữ lại đến phần json hoàn chỉnh cuối cùng được gen. Đồng thời bổ sung exception handling để fallback an toàn.
*   **Output:** Giải quyết hoàn toàn crash app do lỗi parse dữ liệu; tính năng quiz hiển thị đúng format.

## 3. SPEC mạnh/yếu
*   **Phần mạnh nhất:** Việc thiết kế **4 Paths cho từng User Story** là điểm mạnh nhất. Trong thiết kế sản phẩm AI truyền thống, làm "Happy path" thì dễ, nhưng AI rất hay bị Hallucination. Việc phân tích chi tiết *Failure mode* và *Correction mechanism* giúp sản phẩm thực tế hơn nhiều, tránh tình trạng mất trust từ học sinh.
*   **Phần yếu nhất:** Phần định lượng kỹ thuật ở *Feedback log pipeline* (ví dụ: `quiz_correction_log`, `hint_feedback_log`). Dù đã thiết kế trên Spec, nhưng để mapping cơ sở dữ liệu này mượt mà với RAG retrieval ở tầng Backend thực tế đang diễn ra khá khó và còn nhiều rủi ro khi scale.

## 4. Đóng góp khác 
Bên cạnh việc viết phần 2 của Spec và tham gia xây dựng và cải tiến luồng Backend, em còn tham gia vào các hoạt động sau:
*   **Test luồng sản phẩm**: test Frontend - Backend, thử nghiệm các thao tác với file PDF dài, kiểm tra nội dung tóm tắt, phần sinh câu hỏi và gợi ý hint, chat hỏi đáp, đặc biệt trong trường hợp 1 buổi học có nhiều file => Từ đó phát hiện được lỗi tóm tắt/sinh câu hỏi đang mặc định cho file thứ nhất (dù có click chọn file khác). Ngoài ra, thử nghiệm các failure mode để xem AI xử lý các trường hợp không mong muốn như thế nào.

## 5. Điều học được
*   **Về Product/Spec:** Em nhận ra **"Cách thiết kế AI Product khi thất bại (Failure-driven design)"**. Trước đây, em hay nghĩ "làm sao để AI làm đúng 100%". Nhưng qua dự án, em học được rằng: quan trọng không kém là thiết kế UI/UX sao cho *người dùng biết AI đang sai* và có nút/luồng thao tác rõ ràng để *báo sai/sửa sai*.
*   **Về Kỹ thuật Backend:** Em học được cách triển khai luồng **Streaming Generator kết hợp Asynchronous Processing**. Thay vì API xử lý đồng bộ làm nghẽn UI hệ thống, giờ em biết cách trả dữ liệu mượt mà. Bên cạnh đó, em học được kỹ năng **xử lý lỗi định dạng LLM** thông qua việc cắm cờ `response_mime_type` và viết thuật toán dò chuỗi ngược thay vì phụ thuộc hoàn toàn vào output của model.

## 6. Nếu làm lại
*   **Về Testing:** Em sẽ **thay đổi cách test Prompt**. Thay vì test sinh Quiz và Hint thủ công trên UI làm mất nhiều thời gian, em sẽ viết test-script tự động chạy ngầm trên nhiều mặt tài liệu khó/dễ khác nhau ngay từ lúc dev để đo lường Grounded Answer Rate.
*   **Về Hệ thống RAG:** Với phát hiện lỗi "chỉ tóm tắt mặc định file thứ nhất dù buổi học có nhiều file", nếu được làm lại, em sẽ thiết kế lại **cấu trúc nhận diện Metadata trong Vector Database**. Qua đó đảm bảo Router của AI nhận dạng rạch ròi context theo từng mã Document ID cụ thể, thay vì chỉ load gộp list các file.

## 7. AI giúp gì? AI sai/mislead ở đâu? 
*   **AI giúp gì:**
    *   **Về Spec:** Trợ giúp rất tốt trong việc *brainstorming*, sinh các form bảng markdown và gợi ý bộ tính năng thô.
    *   **Về Code:** Cung cấp nhanh các đoạn boilerplate code, hỗ trợ fix bug nhanh chóng (gợi ý cách cắm cờ enforce JSON trong prompt và hỗ trợ suy luận logic thuật toán dò chuỗi ngược an toàn để parse đáp án). Ngoài ra, AI cũng gợi ý khá tốt 1 số tính năng cải tiến như auto-polling hook tại Frontend. 
*   **AI sai/mislead ở đâu:**
    *   **Về Spec:** Trong quá trình sinh nội dung mục User Stories, AI liên tục rơi vào lối mòn tự động hóa đưa đáp án ngay thay vì đóng vai trò hỗ trợ gợi ý. Em đã phải loại bỏ nhiều ý tưởng, tự điều chỉnh cơ chế **Gợi ý (Hint)** và thiết lập rule ép trích dẫn nguồn. 
    *   **Về Hệ thống:** Khi gợi ý code xử lý chuỗi trả về từ RAG, AI thường chủ quan khi đề xuất sử dụng `json.loads()` cơ bản. Điều này đã trực tiếp làm sập ứng dụng khi LLM chạy quá token dẫn đến đứt gãy text. Đồng thời, AI cũng thỉnh thoảng mix sai các hàm Synchronous và Asynchronous trong generator pipeline gây lỗi deadlock, buộc em phải rà soát và tự cấu trúc lại kiến trúc try/catch dự phòng nhằm bảo vệ luồng tương tác của người dùng.
