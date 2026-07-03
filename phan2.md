
---

##  FILE 02: Mã Nguồn Tổng Hợp API Spring Boot (Dự án Mẫu)

Dưới đây là toàn bộ mã nguồn cấu trúc dự án chuẩn chỉnh mà AI đã thiết kế, bạn có thể copy toàn bộ nội dung này lưu thành file tài liệu tổng hợp hoặc chia nhỏ thành các file `.java` tương ứng trong cấu trúc thư mục dự án của mình.

### 1. Sơ đồ kiến trúc hệ thống (Mermaid Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor Client as Mobile App (Client)
    participant Ctrl as EkycController
    participant Svc as EkycServiceImpl
    participant Repo as AccountRepository
    database DB as CSDL (Database)

    Client->>Ctrl: Gửi HTTP POST /api/v1/ekyc/register (EkycRequest)
    Note over Ctrl: Thực hiện Data Validation<br>(@NotBlank, @Email, @Pattern)
    
    alt Dữ liệu không hợp lệ (Lỗi Validation)
        Ctrl-->>Client: Trả về lỗi 400 Bad Request
    else Dữ liệu hợp lệ
        Ctrl->>Svc: Gọi registerEkycAccount(requestDto)
        Note over Svc: 1. Kiểm tra trùng lặp SĐT/CCCD<br>2. Sinh Số tài khoản tự động<br>3. Khởi tạo thực thể AccountEntity
        Svc->>Repo: save(accountEntity)
        Repo->>DB: Thực hiện câu lệnh INSERT SQL
        DB-->>Repo: Xác nhận lưu trữ thành công
        Repo-->>Svc: Trả về đối tượng Entity đã lưu
        Note over Svc: Ánh xạ Entity sang EkycResponse
        Svc-->>Ctrl: Trả về EkycResponse đối tượng
        Ctrl-->>Client: Trả về HTTP 201 Created + EkycResponse JSON
    end

```

### 2. Thành phần chi tiết mã nguồn Java

#### 2.1. Lớp DTO (Data Transfer Object)

**EkycRequest.java**

```java
package com.abcbank.ekyc.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import lombok.Data;

/**
 * Đối tượng DTO đại diện cho dữ liệu yêu cầu đăng ký tài khoản eKYC từ Client.
 */
@Data
public class EkycRequest {

    @NotBlank(message = "Họ và tên không được để trống")
    private String fullName;

    @NotBlank(message = "Số điện thoại không được để trống")
    @Pattern(regexp = "^(0[3|5|7|8|9])+([0-9]{8})$", message = "Số điện thoại không đúng định dạng Việt Nam")
    private String phone;

    @NotBlank(message = "Email không được để trống")
    @Email(message = "Địa chỉ email không hợp lệ")
    private String email;

    @NotBlank(message = "Số CCCD không được để trống")
    @Pattern(regexp = "^[0-9]{12}$", message = "Số CCCD bắt buộc phải bao gồm đúng 12 chữ số")
    private String citizenId;
}

```

**EkycResponse.java**

```java
package com.abcbank.ekyc.dto;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * Đối tượng DTO đại diện cho dữ liệu phản hồi sau khi hệ thống xử lý eKYC thành công.
 */
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class EkycResponse {
    private Long accountId;
    private String accountNumber;
    private String status; // PENDING hoặc ACTIVE
}

```

#### 2.2. Lớp Entity (Cơ sở dữ liệu)

**AccountEntity.java**

```java
package com.abcbank.ekyc.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;

/**
 * Thực thể ánh xạ trực tiếp xuống bảng dữ liệu 'accounts' trong Cơ sở dữ liệu.
 */
@Entity
@Table(name = "accounts")
@Data
public class AccountEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "full_name", nullable = false)
    private String fullName;

    @Column(name = "phone", nullable = false, unique = true)
    private String phone;

    @Column(name = "email", nullable = false, unique = true)
    private String email;

    @Column(name = "citizen_id", nullable = false, unique = true, length = 12)
    private String citizenId;

    @Column(name = "account_number", nullable = false, unique = true)
    private String accountNumber;

    @Column(name = "status", nullable = false)
    private String status;

    @Column(name = "created_at")
    private LocalDateTime createdAt;
}

```

#### 2.3. Lớp Repository (Tầng kết nối CSDL)

**AccountRepository.java**

```java
package com.abcbank.ekyc.repository;

import com.abcbank.ekyc.entity.AccountEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

/**
 * Giao tiếp Repository cung cấp các hàm CRUD cơ bản với bảng dữ liệu Account.
 */
@Repository
public interface AccountRepository extends JpaRepository<AccountEntity, Long> {
    
    // Kiểm tra xem số CCCD đã tồn tại trong hệ thống chưa
    boolean existsByCitizenId(String citizenId);
    
    // Kiểm tra xem số điện thoại đã đăng ký tài khoản chưa
    boolean existsByPhone(String phone);
}

```

#### 2.4. Lớp Service (Tầng xử lý Logic nghiệp vụ)

**EkycService.java (Interface)**

```java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.EkycRequest;
import com.abcbank.ekyc.dto.EkycResponse;

/**
 * Giao diện định nghĩa các nghiệp vụ xử lý hệ thống định danh trực tuyến.
 */
public interface EkycService {
    EkycResponse registerEkycAccount(EkycRequest request);
}

```

**EkycServiceImpl.java (Implementation)**

```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.EkycRequest;
import com.abcbank.ekyc.dto.EkycResponse;
import com.abcbank.ekyc.entity.AccountEntity;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.EkycService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.time.LocalDateTime;
import java.util.Random;

/**
 * Lớp triển khai chi tiết các logic nghiệp vụ mở tài khoản tự động (Zero manual operation).
 */
@Service
public class EkycServiceImpl implements EkycService {

    @Autowired
    private AccountRepository accountRepository;

    @Override
    public org.springframework.transaction.annotation.Transactional
    public EkycResponse registerEkycAccount(EkycRequest request) {
        
        // LUỒNG NGOẠI LỆ 1: Kiểm tra trùng lặp thông tin số điện thoại
        if (accountRepository.existsByPhone(request.getPhone())) {
            throw new RuntimeException("Số điện thoại này đã được đăng ký tài khoản tại ABC Bank!");
        }

        // LUỒNG NGOẠI LỆ 2: Kiểm tra trùng lặp thông tin Số CCCD
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new RuntimeException("Số CCCD này đã tồn tại trên hệ thống ngân hàng!");
        }

        // LUỒNG CHÍNH: Tạo mới hồ sơ thực thể tài khoản khách hàng
        AccountEntity account = new AccountEntity();
        account.setFullName(request.getFullName());
        account.setPhone(request.getPhone());
        account.setEmail(request.getEmail());
        account.setCitizenId(request.getCitizenId());
        
        // Nghiệp vụ giả định: Sinh tự động số tài khoản ngân hàng gồm 9 chữ số ngẫu nhiên
        String generatedAccountNumber = generateRandomAccountNumber();
        account.setAccountNumber(generatedAccountNumber);
        
        // Dựa theo tiêu chí tự động của ABC Bank, trạng thái mặc định được kích hoạt hoạt động ngay
        account.setStatus("ACTIVE");
        account.setCreatedAt(LocalDateTime.now());

        // Thực hiện ghi dữ liệu xuống Hệ quản trị CSDL thông qua JPA Repository
        AccountEntity savedAccount = accountRepository.save(account);

        // Chuyển đổi dữ liệu từ dạng Entity sang đối tượng Response DTO để trả về Client
        return EkycResponse.builder()
                .accountId(savedAccount.getId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .build();
    }

    /**
     * Hàm phụ trợ sinh số tài khoản ngẫu nhiên phục vụ mô phỏng nghiệp vụ Core Banking.
     */
    private String generateRandomAccountNumber() {
        Random random = new Random();
        long number = 100000000L + random.nextInt(900000000);
        return String.valueOf(number);
    }
}

```

#### 2.5. Lớp Controller (Tầng tiếp nhận Request)

**EkycController.java**

```java
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.EkycRequest;
import com.abcbank.ekyc.dto.EkycResponse;
import com.abcbank.ekyc.service.EkycService;
import jakarta.validation.Valid;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * Lớp điều hướng tiếp nhận các truy vấn mạng REST API từ phía ứng dụng Mobile Client.
 */
@RestController
@RequestMapping("/api/v1/ekyc")
public class EkycController {

    @Autowired
    private EkycService ekycService;

    /**
     * Endpoint API tiếp nhận xử lý yêu cầu đăng ký thông tin mở tài khoản cơ bản.
     * Sử dụng @Valid để kích hoạt kiểm tra dữ liệu đầu vào tự động.
     */
    @PostMapping("/register")
    public ResponseEntity<?> registerAccount(@Valid @RequestBody EkycRequest requestDto) {
        try {
            // Gọi tầng Service xử lý bài toán nghiệp vụ
            EkycResponse response = ekycService.registerEkycAccount(requestDto);
            
            // Trả về mã trạng thái thành công HTTP 201 CREATED kèm gói tin kết quả
            return new ResponseEntity<>(response, HttpStatus.CREATED);
            
        } catch (RuntimeException e) {
            // Trả về mã trạng thái lỗi HTTP 400 BAD REQUEST nếu vi phạm quy tắc nghiệp vụ (trùng lặp dữ liệu)
            return ResponseEntity.badRequest().body(e.getMessage());
        }
    }
}

```

---

