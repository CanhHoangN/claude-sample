---
description: Review code changes for security vulnerabilities, authentication gaps, and injection risks
disable-model-invocation: true
argument-hint: <branch-or-path>
---

## Diff cần review

!`git diff $ARGUMENTS`

Kiểm tra các thay đổi ở trên để tìm:

1. **Injection vulnerabilities** — SQL injection, XSS, command injection
2. **Authentication & Authorization gaps** — missing auth checks, IDOR, privilege escalation
3. **Hardcoded secrets hoặc credentials** — API keys, passwords, tokens trong code
4. **Insecure dependencies** — packages có CVE đã biết
5. **Data exposure** — log chứa PII, response trả về quá nhiều thông tin

Dùng `checklist.md` trong thư mục skill này để có danh sách review đầy đủ.

Báo cáo kết quả với **severity** (Critical / High / Medium / Low) và **bước khắc phục** cụ thể.
