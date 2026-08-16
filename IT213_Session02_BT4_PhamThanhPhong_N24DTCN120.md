# Bài tập 4: Thực hành cấu hình — Cài đặt Hybrid AI Runtime trong Spring Boot

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Thanh Phong
- **Mã sinh viên / Lớp:** N24DTCN120
- **Môn học:** IT213
- **Session:** Session 02 - Bài tập 4

---

## 1. File `build.gradle` (Gradle Dependency Management)

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.3.4'
    id 'io.spring.dependency-management' version '1.1.6'
}

group = 'com.rikkei.ai'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
    // Maven repository bổ sung cho các bản Spring AI Milestone/Snapshot
    maven { url 'https://repo.spring.io/milestone' }
    maven { url 'https://repo.spring.io/snapshot' }
}

ext {
    set('springAiVersion', "1.0.0-M2")
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'

    // Spring AI Starter cho Ollama (chạy Local)
    implementation 'org.springframework.ai:spring-ai-ollama-spring-boot-starter'

    // Spring AI Starter cho OpenAI (kết nối OpenRouter Cloud)
    implementation 'org.springframework.ai:spring-ai-openai-spring-boot-starter'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

dependencyManagement {
    imports {
        // Sử dụng BOM (Bill of Materials) quản lý tập trung phiên bản các thư viện Spring AI
        mavenBom "org.springframework.ai:spring-ai-bom:${springAiVersion}"
    }
}
```

---

## 2. Các File Cấu hình Properties

### 2.1. File `application.properties` (Cấu hình mặc định)

```properties
# ===================================================================
# SPRING BOOT DEFAULT CONFIGURATION
# ===================================================================
spring.application.name=hybrid-ai-service

# Mặc định kích hoạt profile 'local' cho môi trường phát triển
spring.profiles.active=local
```

---

### 2.2. File `application-local.properties` (Môi trường Local - Ollama)

```properties
# ===================================================================
# LOCAL AI RUNTIME CONFIGURATION (Ollama - Qwen2.5 Coder)
# ===================================================================
# Đường dẫn kết nối dịch vụ Ollama chạy local tại cổng 11434
spring.ai.ollama.base-url=http://localhost:11434

# Mô hình local chỉ định cho tác vụ lập trình/tóm tắt
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b

# Tham số độ sáng tạo mô hình
spring.ai.ollama.chat.options.temperature=0.7
```

---

### 2.3. File `application-cloud.properties` (Môi trường Cloud - OpenRouter / Gemini)

```properties
# ===================================================================
# CLOUD AI AGGREGATOR CONFIGURATION (OpenRouter - Gemini 2.5 Flash)
# ===================================================================
# URL tương thích với chuẩn OpenAI API của OpenRouter Aggregator
spring.ai.openai.base-url=https://openrouter.ai/api/v1

# Tên mô hình Gemini 2.5 Flash thông qua OpenRouter
spring.ai.openai.chat.options.model=google/gemini-2.5-flash

# API Key được nạp bảo mật thông qua biến môi trường OPENROUTER_API_KEY
spring.ai.openai.api-key=${OPENROUTER_API_KEY}

# Tham số độ sáng tạo mô hình
spring.ai.openai.chat.options.temperature=0.7
```

---

## 3. Hướng dẫn kích hoạt & Chạy ứng dụng ở Profile Cloud từ CLI

Để chuyển đổi ứng dụng sang chạy mô hình Cloud (OpenRouter / Gemini 2.5 Flash) mà **không cần chỉnh sửa bất kỳ dòng mã nguồn nào**, lập trình viên có thể thực hiện theo các cách sau:

### Cách 1: Sử dụng Gradle Task `bootRun` (Khuyên dùng khi dev)

#### Trình chạy PowerShell (Windows):
```powershell
# Bước 1: Gán biến môi trường API Key
$env:OPENROUTER_API_KEY="sk-or-v1-your-actual-openrouter-key-here"

# Bước 2: Chạy ứng dụng với tham số kích hoạt profile cloud
.\gradlew bootRun --args='--spring.profiles.active=cloud'
```

#### Trình chạy Bash / Linux / macOS:
```bash
# Gán biến môi trường và chạy ứng dụng trong 1 câu lệnh
OPENROUTER_API_KEY="sk-or-v1-your-actual-openrouter-key-here" ./gradlew bootRun --args='--spring.profiles.active=cloud'
```

---

### Cách 2: Chạy trực tiếp từ file `.jar` đã đóng gói (Production deployment)

```bash
# Bước 1: Đóng gói ứng dụng thành file JAR
.\gradlew bootJar

# Bước 2: Chạy file JAR với System Property (-D)
java -Dspring.profiles.active=cloud -DOPENROUTER_API_KEY="sk-or-v1-your-key" -jar build/libs/hybrid-ai-service-0.0.1-SNAPSHOT.jar

# Hoặc truyền qua command-line arguments:
java -jar build/libs/hybrid-ai-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=cloud --OPENROUTER_API_KEY="sk-or-v1-your-key"
```

---

### Cách 3: Sử dụng biến môi trường chuẩn của Spring Boot (`SPRING_PROFILES_ACTIVE`)

Spring Boot tự động ánh xạ biến môi trường `SPRING_PROFILES_ACTIVE` vào thuộc tính `spring.profiles.active`:

```powershell
# Thiết lập biến môi trường ở mức Session
$env:SPRING_PROFILES_ACTIVE="cloud"
$env:OPENROUTER_API_KEY="sk-or-v1-your-key"

# Chạy ứng dụng bình thường
.\gradlew bootRun
```

---

## 4. Kiểm tra nguyên lý hoạt động của Hybrid AI Runtime

1. **Khi chạy không truyền tham số (`.\gradlew bootRun`):**
   - Profile `local` được kích hoạt theo mặc định.
   - Spring AI nạp `application-local.properties` $\rightarrow$ Khởi tạo `OllamaChatModel` kết nối `http://localhost:11434`.

2. **Khi chạy truyền `--spring.profiles.active=cloud`:**
   - Profile `cloud` ghi đè profile `local`.
   - Spring AI nạp `application-cloud.properties` $\rightarrow$ Đọc `${OPENROUTER_API_KEY}` từ biến môi trường $\rightarrow$ Khởi tạo `OpenAiChatModel` kết nối `https://openrouter.ai/api/v1`.
