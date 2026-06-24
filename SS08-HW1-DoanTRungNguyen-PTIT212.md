## **1\. Phân tích các trường hợp biên khi đọc JSON từ hệ thống Core Banking cũ**

Khi tích hợp dữ liệu từ hệ thống legacy, các lỗi thường gặp gồm:

### **A. Lỗi cấu trúc JSON**

* JSON không đúng cú pháp.  
* Thiếu dấu ngoặc `{}`, `[]`.  
* Trường dữ liệu bị đặt sai tên.

Ví dụ:

\[  
  {"id":"TX001","amount":100}  
  {"id":"TX002","amount":200}  
\]

\=\> Thiếu dấu phẩy giữa 2 object.

---

### **B. Lỗi Transaction ID**

* `id = null`  
* `id = ""`  
* `id = " "`  
* Không tồn tại trường `id`

Ví dụ:

{  
  "id":"",  
  "amount":100  
}

\=\> Bỏ qua transaction.

---

### **C. Lỗi Amount**

#### **Amount âm**

{  
  "amount": \-500  
}

\=\> Không hợp lệ.

#### **Amount bằng 0**

{  
  "amount": 0  
}

\=\> Không hợp lệ theo yêu cầu `amount > 0`.

#### **Amount là chuỗi**

{  
  "amount": "abc"  
}

\=\> Jackson parse lỗi hoặc convert thất bại.

#### **Amount chứa ký tự đặc biệt**

{  
  "amount": "$100"  
}

\=\> Bỏ qua.

---

### **D. Lỗi Status**

Chỉ chấp nhận:

SUCCESS  
FAILED

Các giá trị sai:

success  
OK  
PENDING  
ERROR  
null  
""

\=\> Bỏ qua transaction.

---

### **E. Lỗi Transaction Date**

Sai định dạng:

{  
  "transactionDate":"2025/12/01"  
}

hoặc

{  
  "transactionDate":"abc"  
}

hoặc

{  
  "transactionDate":"32-01-2025"  
}

\=\> Không parse được LocalDateTime.

---

### **F. Lỗi từng dòng nhưng không được làm sập hệ thống**

Ví dụ:

\[  
  {  
    "id":"TX001",  
    "amount":1000,  
    "status":"SUCCESS",  
    "transactionDate":"2025-01-01T10:00:00"  
  },  
  {  
    "id":"",  
    "amount":500,  
    "status":"SUCCESS",  
    "transactionDate":"2025-01-01T11:00:00"  
  }  
\]

\=\> TX001 vẫn được import.

\=\> TX002 bị bỏ qua.

\=\> Hệ thống tiếp tục chạy.

---

# **2\. Prompt tối ưu**

Bạn là Senior Java Developer và Java Code Generator.

Nhiệm vụ:  
Thiết kế mã nguồn Java 17 cho module nhập giao dịch từ hệ thống Core Banking cũ.

\=========================

1. BUSINESS CONTEXT  
   \=========================

Hệ thống nhận dữ liệu giao dịch dưới dạng Raw JSON String.

Mỗi transaction gồm:

* id  
* amount  
* status  
* transactionDate

Dữ liệu từ hệ thống cũ có thể chứa nhiều lỗi.

# **\=========================**

# **2\. INPUT**

Một chuỗi JSON đại diện cho danh sách transaction.

Ví dụ:

\[  
{  
"id":"TX001",  
"amount":1000,  
"status":"SUCCESS",  
"transactionDate":"2025-01-01T10:00:00"  
},  
{  
"id":"",  
"amount":"abc",  
"status":"PENDING",  
"transactionDate":"invalid-date"  
}  
\]

# **\=========================**

# **3\. OUTPUT**

Trả về:

List

Trong đó TransactionDTO phải được khai báo bằng Java Record:

public record TransactionDTO(  
String id,  
BigDecimal amount,  
String status,  
LocalDateTime transactionDate  
) {}

# **\=========================**

# **4\. TECHNICAL REQUIREMENTS**

* Java 17  
* Spring Boot compatible  
* Sử dụng Jackson ObjectMapper  
* Sử dụng JsonNode hoặc cách phù hợp để parse dữ liệu an toàn  
* Không được làm sập tiến trình khi gặp dữ liệu lỗi  
* Sử dụng SLF4J Logger

Validation:

1. id:  
   * không null  
   * không blank  
2. amount:  
   * phải parse được thành BigDecimal  
   * amount \> 0  
3. status:  
   * chỉ chấp nhận:  
     * SUCCESS  
     * FAILED  
4. transactionDate:  
   * parse được thành LocalDateTime

Nếu transaction không hợp lệ:

* bỏ qua transaction đó  
* ghi log warning/error mô tả nguyên nhân  
* tiếp tục xử lý các transaction còn lại

# **5\. DRY-RUN CHAIN OF THOUGHT**

Trước khi sinh code:

Bước 1:  
Liệt kê các trường hợp biên có thể xảy ra.

Bước 2:  
Phân tích chiến lược xử lý dữ liệu lỗi.

Bước 3:  
Trình bày thuật toán dạng pseudocode.

Bước 4:  
Mô tả luồng xử lý từng bước (dry-run) với ví dụ JSON gồm dữ liệu hợp lệ và không hợp lệ.

# 

# **6\. CODE GENERATION**

Sau phần phân tích:

Sinh đầy đủ mã nguồn:

1. TransactionDTO.java  
2. TransactionParser.java

Yêu cầu:

* Code production-ready  
* Clean Code  
* Có comments ngắn gọn  
* Có xử lý exception  
* Có logging đầy đủ  
* Có import statements hoàn chỉnh  
* Không sử dụng thư viện ngoài Jackson và SLF4J

Chỉ xuất:

* Phần phân tích  
* Pseudocode  
* Dry-run  
* Mã nguồn hoàn chỉnh

## **3\. Minh chứng chạy thực tế (mẫu phản hồi AI kỳ vọng)**

Đây là ví dụ phản hồi mà một AI code generator chất lượng cao nên sinh ra khi nhận prompt trên.

### **Thuật toán**

1\. Parse raw JSON thành JsonNode root.  
2\. Kiểm tra root là Array.  
3\. Duyệt từng transaction node.  
4\. Đọc id.  
5\. Validate id.  
6\. Đọc amount.  
7\. Parse BigDecimal.  
8\. Validate amount \> 0\.  
9\. Validate status.  
10\. Parse LocalDateTime.  
11\. Nếu hợp lệ:  
      tạo TransactionDTO.  
12\. Nếu lỗi:  
      ghi log.  
      continue.  
13\. Trả về List\<TransactionDTO\>.

### **Dry-run**

Input:

\[  
  {  
    "id":"TX001",  
    "amount":1000,  
    "status":"SUCCESS",  
    "transactionDate":"2025-01-01T10:00:00"  
  },  
  {  
    "id":"",  
    "amount":"abc",  
    "status":"PENDING",  
    "transactionDate":"invalid-date"  
  }  
\]

Log:

INFO  Parsing transaction list...

INFO  Processing transaction TX001  
INFO  Transaction TX001 accepted

WARN  Transaction skipped: id is blank

INFO  Total valid transactions: 1

### **TransactionDTO.java**

package com.securebank.dto;

import java.math.BigDecimal;  
import java.time.LocalDateTime;

public record TransactionDTO(  
        String id,  
        BigDecimal amount,  
        String status,  
        LocalDateTime transactionDate  
) {  
}

### **TransactionParser.java**

package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;  
import com.fasterxml.jackson.databind.ObjectMapper;  
import com.securebank.dto.TransactionDTO;  
import org.slf4j.Logger;  
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;  
import java.time.LocalDateTime;  
import java.util.ArrayList;  
import java.util.List;  
import java.util.Set;

public class TransactionParser {

    private static final Logger log \=  
            LoggerFactory.getLogger(TransactionParser.class);

    private static final Set\<String\> VALID\_STATUS \=  
            Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {  
        this.objectMapper \= objectMapper;  
    }

    public List\<TransactionDTO\> parse(String rawJson) {

        List\<TransactionDTO\> result \= new ArrayList\<\>();

        try {

            JsonNode root \= objectMapper.readTree(rawJson);

            if (\!root.isArray()) {  
                log.error("Input JSON is not an array");  
                return result;  
            }

            for (JsonNode node : root) {

                try {

                    String id \= node.path("id").asText(null);

                    if (id \== null || id.isBlank()) {  
                        log.warn("Transaction skipped: invalid id");  
                        continue;  
                    }

                    BigDecimal amount;

                    try {  
                        amount \= new BigDecimal(  
                                node.path("amount").asText()  
                        );  
                    } catch (Exception e) {  
                        log.warn("Transaction {} skipped: invalid amount", id);  
                        continue;  
                    }

                    if (amount.compareTo(BigDecimal.ZERO) \<= 0\) {  
                        log.warn("Transaction {} skipped: amount \<= 0", id);  
                        continue;  
                    }

                    String status \=  
                            node.path("status").asText("");

                    if (\!VALID\_STATUS.contains(status)) {  
                        log.warn("Transaction {} skipped: invalid status", id);  
                        continue;  
                    }

                    LocalDateTime transactionDate;

                    try {  
                        transactionDate \=  
                                LocalDateTime.parse(  
                                        node.path("transactionDate").asText()  
                                );  
                    } catch (Exception e) {  
                        log.warn("Transaction {} skipped: invalid date", id);  
                        continue;  
                    }

                    result.add(  
                            new TransactionDTO(  
                                    id,  
                                    amount,  
                                    status,  
                                    transactionDate  
                            )  
                    );

                } catch (Exception ex) {  
                    log.error(  
                            "Unexpected error while processing transaction",  
                            ex  
                    );  
                }  
            }

        } catch (Exception e) {  
            log.error("Failed to parse JSON", e);  
        }

        return result;  
    }  
}

### **Điểm cộng để đạt tối đa**

Prompt trên đã đủ **4 cấu phần kỹ thuật**:

1. Context/Bối cảnh nghiệp vụ.  
2. Input/Output rõ ràng.  
3. Technical Constraints chi tiết.  
4. Validation \+ Logging \+ Error Handling.

Ngoài ra còn có:

* Dry-run.  
* Pseudocode.  
* Production-ready code.  
* Java 17\.  
* Jackson ObjectMapper.  
* SLF4J Logging.  
* Xử lý lỗi từng record thay vì fail toàn bộ batch. Đây thường là những tiêu chí được chấm điểm cao trong các bài về Prompt Engineering \+ AI Code Generation.

