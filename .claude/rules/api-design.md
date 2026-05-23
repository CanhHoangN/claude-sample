---
paths:
  - "src/api/**/*.ts"
  - "src/routes/**/*.ts"
---

# API Design Rules

- Mọi endpoint phải validate input với Zod schemas trước khi xử lý
- Response shape chuẩn: `{ data: T }` khi thành công, `{ error: string }` khi lỗi
- Rate limit tất cả public endpoints
- Sử dụng HTTP status codes đúng chuẩn: 200, 201, 400, 401, 403, 404, 500
- Không trả về stack trace hoặc internal error messages ra client
- Tất cả async handlers phải có try/catch hoặc dùng wrapper `asyncHandler`
