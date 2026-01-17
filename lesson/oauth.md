# OAuth2   

Trong ngữ cảnh Spring (Spring Security)


## 1️⃣ OAuth2 là gì trong thực tế 

**OAuth2 ≠ Authentication framework**  
OAuth2 **chỉ là Authorization framework**.

👉 OAuth2 trả lời câu hỏi:

> “Client này có được phép gọi API này với scope nào không?”

❌ OAuth2 **không đảm bảo**:

* Ai là user (identity)
* User có login hay chưa

👉 **OIDC (OpenID Connect)** mới là cái bổ sung **authentication** trên OAuth2.

📌 Trong Spring:

* `spring-security-oauth2-client` → login bằng Google / Keycloak
* `spring-security-oauth2-resource-server` → bảo vệ API bằng token

---

## 2️⃣ Các role bắt buộc phải phân biệt rõ

| Role                 | Trong thực tế                           |
| -------------------- | --------------------------------------- |
| Resource Owner       | User (con người)                        |
| Client               | Frontend / Mobile app / Backend service |
| Authorization Server | Keycloak, Auth0, Okta                   |
| Resource Server      | API Spring Boot                         |

⚠️ **Sai lầm phổ biến**:  
Gọi **API Spring** là “OAuth server” ❌  
→ Spring API thường chỉ là **Resource Server**

---

## 3️⃣ OAuth2 Grant Types – cái nào dùng trong Spring?

### ❌ Những cái KHÔNG nên dùng

* `password` grant → **deprecated**
* `implicit` → **deprecated**

### ✅ Những cái dùng trong thực tế Spring

### 🔹 Authorization Code + PKCE (login user)

* Frontend redirect user → Auth Server
* Nhận `authorization_code`
* Đổi sang `access_token`

👉 Spring dùng trong:

```yaml
spring.security.oauth2.client
```

---

### 🔹 Client Credentials (service-to-service)

* Không có user
* Backend gọi backend

👉 Spring API:

```yaml
spring.security.oauth2.resourceserver.jwt
```

---

## 4️⃣ Token là gì trong Spring context?

### Access Token

* Gửi kèm mỗi request
* Thường là **JWT**

### Refresh Token

* Chỉ dùng ở client
* **KHÔNG BAO GIỜ** gửi tới Resource Server

⚠️ Spring Resource Server **chỉ quan tâm access token**

---

## 5️⃣ JWT – cần hiểu sâu khi dùng OAuth2

Bạn **phải biết đọc JWT**:

```json
{
  "sub": "user123",
  "scope": "order.read order.write",
  "iss": "https://keycloak/auth",
  "exp": 1700000000
}
```

Hiểu rõ:

* `iss` → issuer
* `aud` → token dành cho ai
* `scope` / `scp`
* `exp`

⚠️ Spring **KHÔNG TRUST token vì nó là JWT**, mà:

* Verify chữ ký
* Verify issuer
* Verify audience

---

## 6️⃣ Spring Resource Server hoạt động như thế nào?

Flow chuẩn:

```
Request
 → BearerTokenAuthenticationFilter
 → JwtDecoder
 → JwtAuthenticationToken
 → SecurityContext
 → @PreAuthorize
```

📌 Cấu hình cơ bản:

```java
http
  .authorizeHttpRequests(auth -> auth
      .requestMatchers("/public/**").permitAll()
      .anyRequest().authenticated()
  )
  .oauth2ResourceServer(oauth2 -> oauth2.jwt());
```

---

## 7️⃣ Authorities vs Scope – rất hay nhầm

### JWT:

```json
"scope": "order.read order.write"
```

### Spring mapping:

```text
SCOPE_order.read
SCOPE_order.write
```

👉 Check quyền:

```java
@PreAuthorize("hasAuthority('SCOPE_order.read')")
```

❌ Không phải `ROLE_`

---

## 8️⃣ Custom Jwt → Authorities (bắt buộc trong dự án thật)

Ví dụ Keycloak trả:

```json
"realm_access": {
  "roles": ["ADMIN"]
}
```

Phải map thủ công:

```java
@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtGrantedAuthoritiesConverter converter = new JwtGrantedAuthoritiesConverter();
    converter.setAuthoritiesClaimName("realm_access.roles");
    converter.setAuthorityPrefix("ROLE_");

    JwtAuthenticationConverter jwtConverter = new JwtAuthenticationConverter();
    jwtConverter.setJwtGrantedAuthoritiesConverter(converter);
    return jwtConverter;
}
```

---

## 9️⃣ OAuth2 Client vs Resource Server (rất dễ lẫn)

| Module                 | Dùng khi            |
| ---------------------- | ------------------- |
| oauth2-client          | Login, gọi API khác |
| oauth2-resource-server | Protect API         |

👉 Một app có thể **cả hai**

---

## 🔟 Method Security trong OAuth2

```java
@PreAuthorize("hasAuthority('SCOPE_order.write')")
```

Hoặc:

```java
@PreAuthorize("#userId == authentication.name")
```

📌 `authentication.name` thường map từ `sub`

---

## 1️⃣1️⃣ Những lỗi kinh điển khi dùng OAuth2 + Spring

❌ Tin JWT mà không verify issuer  
❌ Check role nhưng token chỉ có scope  
❌ Dùng refresh token gọi API  
❌ Viết auth logic trong controller  
❌ Không phân biệt authN và authZ  
❌ Nhầm OAuth2 = JWT

---

## 1️⃣2️⃣ Tư duy đúng khi dùng OAuth2 trong Spring

> Spring **KHÔNG login user**
> Spring **CHỈ tin Authorization Server**

Spring chỉ làm:

* Verify token
* Map claims → authorities
* Enforce authorization

---

## 🧠 Liên kết

Bạn nên nắm thêm:

* Token introspection vs JWT
* Audience-based authorization
* Multi-tenant issuer
* OAuth2 cho microservices
* Zero-trust + OAuth2

---
# Handling the OAuth2 callback

**“Handling the OAuth2 callback”** là cách nói **xử lý bước Auth Server redirect user quay về ứng dụng của bạn** sau khi user đã login & consent.

Nói ngắn gọn:

> 👉 **OAuth2 callback = nơi ứng dụng nhận `authorization_code` và đổi nó lấy token**

---

## 1️⃣ OAuth2 callback xảy ra ở bước nào?

Flow chuẩn **Authorization Code**:

```
1. Client → redirect user tới Authorization Server
2. User login + consent
3. Authorization Server → redirect BACK về client
       ↓
   OAuth2 CALLBACK (code, state)
4. Client → exchange code → access token
```

Ví dụ redirect:

```
GET /login/oauth2/code/google?code=abc123&state=xyz
```

➡️ **URL `/login/oauth2/code/{registrationId}` chính là OAuth2 callback**

---

## 2️⃣ Trong Spring Security, “handling callback” nghĩa là gì?

👉 **Spring Security tự động handle phần này cho bạn**

Bạn **KHÔNG viết controller** cho callback.

Spring làm:

* Validate `state`
* Lấy `authorization_code`
* Gọi token endpoint
* Nhận `access_token`, `id_token`
* Load user info
* Tạo `Authentication`
* Lưu vào `SecurityContext`

📌 Tất cả nằm trong filter:

```
OAuth2LoginAuthenticationFilter
```

---

## 3️⃣ Callback URL mặc định của Spring là gì?

```text
/login/oauth2/code/{registrationId}
```

Ví dụ:

* Google: `/login/oauth2/code/google`
* Keycloak: `/login/oauth2/code/keycloak`

👉 **URL này phải khai báo ở Authorization Server**

---

## 4️⃣ Bạn có cần tự viết callback không?

### ❌ Hầu hết là KHÔNG

Chỉ cần:

```java
http
  .oauth2Login();
```

Spring tự handle callback.

---

### ✅ Khi nào bạn CẦN can thiệp callback?

| Trường hợp                | Cách làm                       |
| ------------------------- | ------------------------------ |
| Custom redirect sau login | `AuthenticationSuccessHandler` |
| Lưu user vào DB           | `OAuth2UserService`            |
| Map role từ IdP           | `GrantedAuthoritiesMapper`     |
| SPA cần token             | Custom success handler         |
| Login + JWT cho backend   | OAuth2 Login + issue own JWT   |

---

## 5️⃣ Ví dụ: Custom logic sau OAuth2 callback

```java
http
  .oauth2Login(oauth2 -> oauth2
      .successHandler((request, response, authentication) -> {
          OAuth2User user = (OAuth2User) authentication.getPrincipal();
          // save user, generate jwt, redirect...
          response.sendRedirect("/home");
      })
  );
```

👉 Đây **chính là handling OAuth2 callback theo nghĩa nghiệp vụ**, không phải protocol.

---

## 6️⃣ Callback trong SPA + Backend tách rời

### Pattern phổ biến:

```
Browser
 → Backend (/oauth2/authorization/google)
 → Google
 → Backend (/login/oauth2/code/google)
 → Backend generate JWT
 → Redirect SPA with JWT
```

👉 Backend **handle callback**, SPA **KHÔNG**

---

## 7️⃣ Những nhầm lẫn rất hay gặp

❌ “Callback là API mình tự viết”  
→ Sai, Spring đã có filter

❌ “OAuth2 callback là login API”  
→ Sai, nó là redirect endpoint

❌ “Frontend phải handle callback”  
→ Không nếu backend dùng Spring Security

---

## 8️⃣ Tóm tắt một câu

> **Handling the OAuth2 callback**  
> = xử lý bước Authorization Server redirect user quay về app,
> nơi Spring Security nhận `authorization_code`, đổi token và tạo `Authentication`.

---

# So sánh OAuth2 vs API Key vs mTLS

---

## 1️⃣ Tổng quan nhanh (bảng so sánh)

| Tiêu chí                 | OAuth2                  | API Key       | mTLS                   |
| ------------------------ | ----------------------- | ------------- | ---------------------- |
| Bản chất                 | Authorization framework | Shared secret | Mutual authentication  |
| Xác thực client          | Token (Bearer)          | Key tĩnh      | Certificate            |
| Có user context          | ✅ (OIDC)                | ❌             | ❌                      |
| Fine-grained permission  | ✅ (scope/claim)         | ❌             | ❌                      |
| Token rotation           | ✅                       | ❌             | ❌ (cert rotation nặng) |
| Revoke                   | ✅                       | ❌             | ❌ (phải revoke cert)   |
| Phù hợp public API       | ✅                       | ⚠️            | ❌                      |
| Phù hợp internal service | ✅                       | ⚠️            | ✅                      |
| Zero-trust ready         | ✅                       | ❌             | ⚠️                     |

---

## 2️⃣ API Key – đơn giản nhưng nhiều rủi ro

### Cách hoạt động

```
Client → X-API-KEY: abc123 → API
```

### Ưu điểm

* Rất dễ implement
* Không cần auth server
* Tốt cho PoC / internal tool

### Nhược điểm (rất nặng)

* Key là **static secret**
* Không scope, không user
* Leak là **toang**
* Không revoke per request
* Không audit tốt

### Trong Spring

```java
OncePerRequestFilter
```

👉 **Không phải security framework thực sự**

📌 Khi dùng:

* Internal admin tool
* Read-only API
* Temporary solution

---

## 3️⃣ OAuth2 – tiêu chuẩn cho distributed systems

### Cách hoạt động (JWT phổ biến)

```
Client → Authorization Server → access_token → API
```

### Ưu điểm

* Chuẩn industry
* Scope, role, claim
* Token ngắn hạn
* Revoke được
* Phù hợp Zero-trust
* Có thể có user context

### Nhược điểm

* Setup phức tạp
* Cần Auth Server
* Cần hiểu rõ flow

### Trong Spring

```java
.oauth2ResourceServer().jwt()
```

### OAuth2 phù hợp khi:

* SPA / Mobile
* Public API
* Microservices
* Multi-tenant
* External partners

---

## 4️⃣ mTLS – bảo mật cao nhất cho machine-to-machine

### Cách hoạt động

```
Client cert ↔ Server cert
```

### Ưu điểm

* Không bearer token
* Chống MITM rất tốt
* Xác thực ở TLS layer
* Không thể giả mạo request

### Nhược điểm

* Cert lifecycle phức tạp
* Không user context
* Không scope
* Khó scale ngoài org

### Trong Spring

* Thường cấu hình ở **reverse proxy**
* Spring chỉ đọc cert info

📌 Phù hợp:

* Internal microservices
* Bank / fintech
* High-trust network

---

## 5️⃣ Mức độ bảo mật (từ thấp → cao)

```
API Key < OAuth2 < mTLS
```

Nhưng:

> **Bảo mật cao ≠ phù hợp nhất**

---

## 6️⃣ Khi nào dùng cái nào? (Decision table)

### ✅ Dùng OAuth2 khi:

* Có user
* Có nhiều client
* Cần permission chi tiết
* Internet-facing API
* Microservices

---

### ⚠️ Dùng API Key khi:

* PoC
* Internal tooling
* Không cần authZ
* Chấp nhận risk

---

### ✅ Dùng mTLS khi:

* Service-to-service
* High security
* Network controlled
* Không public

---

## 7️⃣ Pattern thực tế (rất hay dùng)

### 🔹 OAuth2 + mTLS (BEST PRACTICE)

* mTLS xác thực service
* OAuth2 xác thực quyền

```
mTLS → trust service
OAuth2 → authorize action
```

---

### 🔹 OAuth2 cho user, mTLS cho internal

* User API: OAuth2
* Internal API: mTLS

---

## 8️⃣ Trong Spring Security – mapping tư duy

| Mục tiêu          | Giải pháp                           |
| ----------------- | ----------------------------------- |
| Login user        | OAuth2 + OIDC                       |
| Protect REST API  | OAuth2 Resource Server              |
| Backend ↔ Backend | OAuth2 client credentials hoặc mTLS |
| Internal admin    | API Key                             |

---

## 9️⃣ Những hiểu lầm kinh điển

❌ API Key là authentication  
→ Nó chỉ là identification

❌ OAuth2 = JWT  
→ OAuth2 có thể dùng opaque token

❌ mTLS thay thế OAuth2  
→ Không, nó giải quyết vấn đề khác

---

## 🔟 Review

> “OAuth2 giải quyết authorization ở application layer,  
> mTLS giải quyết authentication ở transport layer,  
> API Key chỉ là shared secret không đủ cho hệ thống lớn.”

---
# Zero-Trust Architecture

**Zero-Trust Architecture (ZTA)** không phải là một công nghệ, mà là **một triết lý thiết kế hệ thống**.

> ❝ *Never trust, always verify* ❞  
> **Không có vùng “đã vào là an toàn”** — mọi request đều phải được xác minh.

---

## 1️⃣ Vấn đề mà Zero-Trust giải quyết

### ❌ Mô hình cũ: Perimeter security

```
Internet → Firewall → Internal Network (trusted)
```

Giả định:

* Vào được mạng nội bộ = đáng tin ❌
* Service trong cùng VPC = trusted ❌

👉 Chỉ cần **1 service bị compromise** → lateral movement toàn hệ thống.

---

## 2️⃣ Zero-Trust là gì?

### ✅ Giả định cốt lõi

* Network **luôn hostile**
* Không có “internal” vs “external”
* Mọi request đều phải:

    * Authenticate
    * Authorize
    * Be contextual

```
Service A → (verify identity + permission) → Service B
```

---

## 3️⃣ Ba trụ cột của Zero-Trust

### 🔐 1. Identity-centric

* Trust dựa trên **identity**, không phải IP/network
* Identity có thể là:

    * User
    * Service
    * Device

---

### 🛂 2. Continuous verification

* Không chỉ check lúc login
* Check **mỗi request**

Ví dụ:

* Token hết hạn
* Cert bị revoke
* Scope không đủ

---

### 🎯 3. Least privilege

* Chỉ cấp quyền **tối thiểu**
* Scope-based / claim-based

---

## 4️⃣ Zero-Trust nhìn dưới góc kiến trúc

### Trước (Perimeter)

```
[User] → [API Gateway] → [Internal Services] (trusted)
```

### Sau (Zero-Trust)

```
[User] → [Gateway] → [Service A] → [Service B]
                ↑        ↑           ↑
           authZ/token  authZ/token  authZ/token
```

👉 **Không service nào tin service khác mặc định**

---

## 5️⃣ Zero-Trust KHÔNG phải là gì

❌ Không phải chỉ là HTTPS  
❌ Không phải chỉ là OAuth2  
❌ Không phải chỉ là VPN  
❌ Không phải một sản phẩm cụ thể

👉 Nó là **tập hợp nhiều cơ chế**

---

## 6️⃣ Công nghệ thường dùng trong Zero-Trust

| Mục tiêu         | Công nghệ         |
| ---------------- | ----------------- |
| Xác thực user    | OAuth2 + OIDC     |
| Xác thực service | mTLS              |
| Authorization    | Scope / policy    |
| Context aware    | Device, IP, time  |
| Network          | No implicit trust |
| Observability    | Audit, logging    |

---

## 7️⃣ Zero-Trust trong Spring (rất thực tế)

### 🔹 OAuth2 Resource Server

* Mỗi request verify token
* Không session
* Stateless

```java
http
  .oauth2ResourceServer(oauth2 -> oauth2.jwt())
  .sessionManagement(s -> s.sessionCreationPolicy(STATELESS));
```

---

### 🔹 Method-level security

```java
@PreAuthorize("hasAuthority('SCOPE_order.write')")
```

---

### 🔹 Service-to-Service

* Client Credentials
* hoặc mTLS

---

## 8️⃣ Ví dụ thực tế

### ❌ Không Zero-Trust

```
Service A gọi Service B (vì cùng cluster)
```

### ✅ Zero-Trust

```
Service A
 → access_token (client_credentials)
 → Service B verify token + scope
```

---

## 9️⃣ OAuth2 + mTLS trong Zero-Trust

> **Best practice**

* mTLS: xác thực service identity
* OAuth2: xác thực quyền hành động

```
TLS: Are you Service A?
OAuth2: Are you allowed to do this?
```

---

## 🔟 Những sai lầm thường gặp

❌ Tin network nội bộ  
❌ Hard-code shared secret  
❌ Token không expire  
❌ Không audit authorization  
❌ Chỉ bảo vệ Gateway, bỏ service phía sau

---

## 1️⃣1️⃣ Review

> “Zero-Trust là kiến trúc trong đó mọi request đều phải được xác thực và phân quyền dựa trên identity và context, không phụ thuộc vào network location.”

---



Google Authentication:
- Visit http://localhost:8080/login/oauth2/code/google
- Authenticate using your Google account.

GitHub Authentication:
- Visit http://localhost:8080/login/oauth2/code/github
- Authenticate using your GitHub account.

Reference:
- https://console.cloud.google.com/