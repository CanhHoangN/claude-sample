# Project: Claude-sample

Dự án mẫu để tìm hiểu cấu trúc thư mục `.claude` của Claude Code.

## Commands

- Build: `npm run build`
- Test: `npm test`
- Lint: `npm run lint`
- Dev: `npm run dev`

## Stack

- TypeScript với strict mode
- Node.js / React (tuỳ module)
- Vitest cho unit tests

## Conventions

- Sử dụng named exports, không dùng default exports
- Test file đặt cạnh source: `foo.ts` → `foo.test.ts`
- Mọi API route trả về shape `{ data, error }`
- Commit message theo Conventional Commits: `feat:`, `fix:`, `chore:`, v.v.
- Giải thích ngắn gọn, show lệnh terminal để verify thay đổi

## Architecture

- Source code nằm trong `src/`
- Tests nằm trong `src/**/*.test.ts`
- API handlers nằm trong `src/api/`
