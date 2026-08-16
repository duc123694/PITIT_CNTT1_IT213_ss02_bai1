## Đáp án tối ưu: Phương án B

---

## 1. Phân tích lý do chọn Phương án B (Tối ưu nhất)

Phương án B là thiết kế chuẩn mực nhất dựa trên các nguyên tắc phát triển ứng dụng với **Spring Boot** và **Spring AI**:

* **Cơ chế nạp Profile chuẩn (`application-{profile}.properties`):**
  Spring Boot tự động kích hoạt và nạp các thuộc tính từ file cấu hình tương ứng với profile đang hoạt động (`spring.profiles.active`).
    * **Môi trường Local/Dev:** Khi `spring.profiles.active=local`, Spring Boot nạp `application.properties` và `application-local.properties`.
    * **Môi trường Staging/Production:** Khi kích hoạt profile `cloud` (thông qua biến môi trường `SPRING_PROFILES_ACTIVE=cloud` hoặc tham số command-line `-Dspring.profiles.active=cloud`), Spring Boot chỉ nạp `application-cloud.properties`.
* **Kích hoạt Auto-Configuration chính xác:**
  Spring AI dựa vào các thuộc tính có mặt trong `Environment` để tự động khởi tạo các Bean tương ứng (`OllamaChatModel` hoặc `OpenAiChatModel`). Việc tách riêng cấu hình giúp Spring AI chỉ tạo đúng Bean phục vụ cho môi trường đó, tránh lãng phí tài nguyên và xung đột.
* **Tuân thủ yêu cầu "Zero Code Change":**
  Hoàn toàn không cần sửa bất kỳ dòng code Java nào. Việc chuyển đổi giữa chạy Qwen local và Gemini qua OpenRouter được quyết định 100% bằng việc đổi profile cấu hình.
* **Bảo mật và Tính đóng gói (Encapsulation):**
  Môi trường Local không cần quan tâm hay yêu cầu khai báo biến môi trường `${OPENROUTER_API_KEY}`, giúp lập trình viên chạy project local dễ dàng mà không gặp lỗi thiếu API Key.

---

## 2. Phân tích điểm hạn chế & lỗi kỹ thuật của Phương án A

Phương án A mang lại rủi ro lớn nhất về mặt vận hành ứng dụng trong Spring Framework:

* **Lỗi xung đột Bean (`NoUniqueBeanDefinitionException`):**
  Do khai báo cả cấu hình `spring.ai.ollama.*` và `spring.ai.openai.*` trong cùng một file `application.properties`, Spring AI Auto-Configuration sẽ khởi tạo đồng thời cả 2 Bean triển khai interface `ChatModel`: `OllamaChatModel` và `OpenAiChatModel`.
  Khi một Service trong ứng dụng tiêm (`@Autowired`) interface `ChatModel`, Spring Container sẽ không biết chọn Bean nào và ném ra lỗi:
  > `org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type 'org.springframework.ai.chat.model.ChatModel' available: expected single matching bean but found 2: ollamaChatModel, openAiChatModel`
* **Lỗi nạp biến môi trường ở Local:**
  Môi trường Local bắt buộc phải đọc thuộc tính `spring.ai.openai.api-key=${OPENROUTER_API_KEY}`. Nếu máy dev không set biến `OPENROUTER_API_KEY`, ứng dụng sẽ văng lỗi ngay trong quá trình khởi động (Startup failure) do không giải mã được placeholder.
* **Vi phạm nguyên tắc phân tách môi trường:**
  Gộp chung toàn bộ cấu hình vào một file khiến cấu hình cồng kềnh, khó quản lý và làm mất đi giá trị cốt lõi của tính năng Spring Profiles.

---

## 3. Phân tích điểm hạn chế & lỗi kỹ thuật của Phương án C

Phương án C vi phạm trực tiếp các quy chuẩn của Spring AI và yêu cầu đề bài:

* **Sai Naming Convention chuẩn của Spring AI:**
    * `spring.ai.active-model-type`: Key tự đặt, **không tồn tại** trong cơ chế Auto-Configuration chuẩn của Spring AI.
    * `spring.ai.ollama.url`: Sai thuộc tính chuẩn. Key đúng của Spring AI phải là `spring.ai.ollama.base-url`.
    * `spring.ai.openai.url`: Sai thuộc tính chuẩn. Key đúng của Spring AI phải là `spring.ai.openai.base-url`.
* **Bắt buộc phải sửa mã nguồn Java (Vi phạm ràng buộc đề bài):**
  Vì Spring AI không thể tự động nhận diện các key cấu hình tùy chỉnh này, lập trình viên sẽ **bắt buộc phải viết thêm code Java** (tạo lớp `@Configuration`, định nghĩa `@Bean ChatModel` thủ công và sử dụng `@Value` hoặc `@ConditionalOnProperty` để chọn model). Điều này làm phá vỡ yêu cầu *"không cần sửa đổi bất kỳ dòng mã nguồn Java nào"*.

---
