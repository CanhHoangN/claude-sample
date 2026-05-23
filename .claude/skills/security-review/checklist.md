# Security Review Checklist

## Input Validation
- [ ] Tất cả user input được sanitize trước khi query DB
- [ ] File upload: validate MIME type và kích thước
- [ ] Path traversal được ngăn chặn trong file operations
- [ ] Parameterized queries hoặc ORM được dùng thay vì string concatenation

## Authentication
- [ ] JWT tokens có expiry sau tối đa 24 giờ
- [ ] API keys được lưu trong environment variables, không hardcode
- [ ] Passwords được hash bằng bcrypt hoặc argon2 (không dùng MD5/SHA1)
- [ ] Session tokens đủ entropy (>= 128 bits)

## Authorization
- [ ] Mọi protected route đều kiểm tra authentication middleware
- [ ] Resource ownership được kiểm tra (không chỉ authentication)
- [ ] Admin endpoints có rate limiting riêng

## Data Exposure
- [ ] Response không trả về fields nhạy cảm (password hash, internal IDs)
- [ ] Logs không chứa PII hay credentials
- [ ] Error messages không leak stack trace ra client

## Dependencies
- [ ] Không có package có CVE nghiêm trọng (chạy `npm audit`)
- [ ] Versions được pin cụ thể trong package.json
