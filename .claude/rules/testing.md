---
paths:
  - "**/*.test.ts"
  - "**/*.test.tsx"
  - "**/*.spec.ts"
  - "**/*.spec.tsx"
---

# Testing Rules

- Đặt tên test theo dạng: `"should [expected behavior] when [condition]"`
- Mock external dependencies (HTTP, DB, file system), không mock internal modules
- Dọn dẹp side effects trong `afterEach` / `afterAll`
- Mỗi `describe` block chỉ test một unit duy nhất
- Dùng `vi.fn()` (Vitest) hoặc `jest.fn()` cho mock functions
- Coverage phải đạt tối thiểu 80% cho mọi module mới
