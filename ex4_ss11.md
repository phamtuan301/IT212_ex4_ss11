# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt

```text
Đóng vai Senior Java Developer và Senior QA Automation Engineer có nhiều kinh nghiệm kiểm thử hệ thống Enterprise Java.

## Mục tiêu
Tự động sinh dữ liệu giả lập (Mock Data) và mã nguồn Unit Test để kiểm thử phương thức:

login(String username, String password)

## Ngữ cảnh
Đây là chức năng đăng nhập của hệ thống TechShop.

Hiện tại:
- Chưa có Database Test.
- Chưa có Source Code của phương thức login().
- Hãy tự giả định logic đăng nhập hợp lý dựa trên tên phương thức và các kịch bản kiểm thử.

## Logic giả định
- Username và password đúng → Login thành công.
- Sai password → Login thất bại.
- Tài khoản bị khóa → Login thất bại.
- Username hoặc password chứa chuỗi SQL Injection → Login thất bại.
- Password rỗng → Login thất bại.

## Yêu cầu Mock Data
Sinh dữ liệu JSON gồm đúng 5 user tương ứng với 5 kịch bản:

1. Đăng nhập thành công.
2. Sai mật khẩu.
3. Tài khoản bị khóa.
4. SQL Injection.
5. Mật khẩu rỗng.

Mỗi object phải có:

- id
- username
- password
- accountLocked
- expectedResult
- description

## Yêu cầu Unit Test

Sinh mã Java sử dụng:

- Java 17
- JUnit 5
- Jackson ObjectMapper

Test phải:

- Đọc file users.json.
- Parse thành List<UserTestData>.
- Chạy test cho từng user.
- Tự giả lập UserAuthentication.
- Assert đúng expectedResult.
- Có comment giải thích từng bước.

## Ràng buộc

- Không sử dụng Database.
- Không sử dụng Spring Boot.
- Không sử dụng Mockito.
- Mã nguồn phải compile được.
- Chỉ trả về theo đúng thứ tự sau:

1. JSON Mock Data
2. Java Unit Test

Không giải thích thêm ngoài hai code block.
```

---

# 2. Mock Data (JSON)

```json
[
  {
    "id": 1,
    "username": "admin",
    "password": "Admin@123",
    "accountLocked": false,
    "expectedResult": true,
    "description": "Đăng nhập thành công"
  },
  {
    "id": 2,
    "username": "admin",
    "password": "WrongPassword",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Sai mật khẩu"
  },
  {
    "id": 3,
    "username": "lockedUser",
    "password": "Locked@123",
    "accountLocked": true,
    "expectedResult": false,
    "description": "Tài khoản bị khóa"
  },
  {
    "id": 4,
    "username": "' OR '1'='1",
    "password": "123456",
    "accountLocked": false,
    "expectedResult": false,
    "description": "SQL Injection"
  },
  {
    "id": 5,
    "username": "admin",
    "password": "",
    "accountLocked": false,
    "expectedResult": false,
    "description": "Mật khẩu rỗng"
  }
]
```

---

# 3. Mã nguồn JUnit 5

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;

import java.io.File;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

class UserAuthenticationTest {

    /**
     * Lớp mô phỏng dữ liệu đọc từ file JSON.
     */
    static class UserTestData {
        public int id;
        public String username;
        public String password;
        public boolean accountLocked;
        public boolean expectedResult;
        public String description;
    }

    /**
     * Lớp giả lập chức năng đăng nhập.
     */
    static class UserAuthentication {

        public boolean login(String username,
                             String password,
                             boolean accountLocked) {

            // Kiểm tra tài khoản bị khóa
            if (accountLocked) {
                return false;
            }

            // Password rỗng
            if (password == null || password.isBlank()) {
                return false;
            }

            // SQL Injection đơn giản
            if (username.contains("'")
                    || username.contains("--")
                    || username.toLowerCase().contains("or")) {
                return false;
            }

            // Tài khoản hợp lệ giả định
            return username.equals("admin")
                    && password.equals("Admin@123");
        }
    }

    @Test
    void testLoginUsingMockJson() throws Exception {

        // Đọc dữ liệu JSON
        ObjectMapper mapper = new ObjectMapper();

        List<UserTestData> users =
                mapper.readValue(
                        new File("users.json"),
                        new TypeReference<List<UserTestData>>() {
                        });

        UserAuthentication authentication =
                new UserAuthentication();

        // Kiểm thử từng bộ dữ liệu
        for (UserTestData user : users) {

            boolean actual =
                    authentication.login(
                            user.username,
                            user.password,
                            user.accountLocked);

            assertEquals(
                    user.expectedResult,
                    actual,
                    "Failed Test: " + user.description);
        }
    }
}
```
