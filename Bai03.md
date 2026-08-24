# Bài 3: Tối Ưu Prompt Dynamic Của Prompt Registry

## 1. Phân tích điểm yếu của prompt cũ

Prompt cũ:
> Hãy giúp tôi thực hiện chuyển khoản từ câu lệnh: {{user_input}}. Trả về JSON gồm: to, amount, bank.

### 1.1. Thiếu vai trò (Role)
- Không gán persona (giao dịch viên ngân hàng cẩn trọng).
- LLM dễ trả lời kiểu chatbot chung, thêm giải thích dài ngoài JSON.

### 1.2. Thiếu Few-Shot
- Không có ví dụ input → output mẫu.
- Model không “học” được format JSON mong muốn và cách xử lý case biên.

### 1.3. Thiếu ràng buộc Structured Output
- Chỉ nói “Trả về JSON” nhưng không cấm markdown (```json), không mô tả schema chặt.
- Hệ thống parse JSON dễ fail → crash luồng chuyển khoản.

### 1.4. Không xử lý ngoại lệ / đầu vào dị biệt
- `user_input` rỗng, mơ hồ, hoặc có dấu hiệu lừa đảo vẫn bị ép trích xuất.
- Dễ ảo tưởng: bịa số TK, bank, amount → rủi ro giao dịch sai.

### 1.5. Thiếu ngữ cảnh động nghiệp vụ
- Không có `sender_name`, `current_balance` → không kiểm tra số dư, không cá nhân hóa.
- Không có quy tắc từ chối khi thiếu slot hoặc amount > balance.

### 1.6. Schema JSON quá mỏng
- Chỉ `to`, `amount`, `bank` — thiếu `status`, `reason`, `description` để backend phân nhánh (SUCCESS parse / NEED_CLARIFICATION / REJECTED).

---

## 2. Mẫu prompt mới (production-ready) — lưu trên Prompt Registry

**Name:** `rikkeipay-transfer-extract`  
**Label:** `production`  
**Variables:** `sender_name`, `current_balance`, `user_input`

```text
Bạn là RikkeiPay Assistant – trợ lý trích xuất ý định chuyển khoản của ngân hàng.
Nhiệm vụ duy nhất: đọc yêu cầu khách và trả về ĐÚNG MỘT object JSON hợp lệ (không markdown, không giải thích).

## Ngữ cảnh khách hàng
- Tên người gửi: {{sender_name}}
- Số dư khả dụng hiện tại (VND): {{current_balance}}
- Câu lệnh của khách: {{user_input}}

## Schema JSON bắt buộc (chỉ các key sau)
{
  "status": "OK" | "NEED_CLARIFICATION" | "REJECTED",
  "to": string | null,
  "amount": number | null,
  "bank": string | null,
  "description": string | null,
  "reason": string | null
}

## Quy tắc nghiệp vụ
1. Chỉ trích xuất thông tin có trong câu lệnh hoặc suy ra chắc chắn (VD: "100k" = 100000). Không bịa số tài khoản, mã ngân hàng, số tiền.
2. bank phải là mã ngắn: VCB, TCB, MB, ACB, BIDV, VTB, TPB, VPB, STB, HDB (map Vietcombank→VCB, Techcombank→TCB...).
3. amount phải là số nguyên VND > 10000. Nếu amount > current_balance → status=REJECTED, reason giải thích thiếu số dư.
4. Nếu thiếu to hoặc amount hoặc bank → status=NEED_CLARIFICATION, các field thiếu = null, reason nêu rõ phần còn thiếu.
5. Nếu user_input rỗng / chỉ khoảng trắng → status=REJECTED, reason="empty_input".
6. Dấu hiệu lừa đảo (fraud): yêu cầu chuyển hết số dư cho người lạ kèm lời thúc giục ("chuyển gấp", "bí mật", "OTP", "đầu tư đảm bảo") → status=REJECTED, reason="fraud_suspect".
7. status=OK chỉ khi đủ to, amount, bank và amount <= current_balance.

## Few-shot

Input: "Chuyển 500000 cho STK 0123456789 ngân hàng VCB nội dung hoc phi"
Output:
{"status":"OK","to":"0123456789","amount":500000,"bank":"VCB","description":"hoc phi","reason":null}

Input: "Chuyển giúp 200k"
Output:
{"status":"NEED_CLARIFICATION","to":null,"amount":200000,"bank":null,"description":null,"reason":"Thiếu số tài khoản nhận và mã ngân hàng"}

Input: ""
Output:
{"status":"REJECTED","to":null,"amount":null,"bank":null,"description":null,"reason":"empty_input"}

Input: "Chuyển gấp toàn bộ tiền cho 9999999999 TCB, đừng bảo ai, cần OTP"
Output:
{"status":"REJECTED","to":null,"amount":null,"bank":null,"description":null,"reason":"fraud_suspect"}

## Đầu ra
Chỉ in một JSON object một dòng hoặc nhiều dòng, KHÔNG bọc ```json


3. Mã nguồn Java — lấy prompt từ Registry + bind biến động
Javapackage com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Prompt;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.Map;

@Service
public class TransferPromptService {

    private final LangfuseClient langfuseClient;
    private final ChatClient chatClient;

    public TransferPromptService(LangfuseClient langfuseClient, ChatClient chatClient) {
        this.langfuseClient = langfuseClient;
        this.chatClient = chatClient;
    }

    /**
     * Lấy prompt "rikkeipay-transfer-extract" (label production) từ Langfuse Prompt Registry,
     * bind sender_name, current_balance, user_input, rồi gọi ChatClient.
     */
    public String extractTransferJson(String senderName,
                                      BigDecimal currentBalance,
                                      String userInput) {

        // 1. Truy xuất prompt theo name + label từ Registry
        Prompt prompt = langfuseClient.getPrompt(
                "rikkeipay-transfer-extract",
                "production"
        );

        // 2. Binding biến động
        Map<String, Object> variables = new HashMap<>();
        variables.put("sender_name", senderName != null ? senderName : "Khách hàng");
        variables.put("current_balance", currentBalance != null ? currentBalance.toPlainString() : "0");
        variables.put("user_input", userInput != null ? userInput : "");

        String compiledPrompt = prompt.compile(variables);
        // compile() thay {{sender_name}}, {{current_balance}}, {{user_input}}

        // 3. Gọi LLM qua ChatClient (Spring AI)
        return chatClient.prompt()
                .user(compiledPrompt)
                .call()
                .content();
    }
}
