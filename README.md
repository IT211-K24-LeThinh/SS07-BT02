# Phân tích bài 2 - Chặn hành động bằng ngoại lệ

## Vấn đề

Chỉ ghi log trong `@Before` không thể ngăn method gốc chạy vì advice vẫn kết thúc bình thường.

## Giải pháp

Để chặn method gốc, cần:

1. Ném ngoại lệ trong `@Before`, hoặc
2. Dùng `@Around` và không gọi `proceed()`.

Trong bài này, cách phù hợp là ném `RuntimeException` khi role hiện tại không phải `ADMIN`.

## Kết quả

Ngoại lệ làm dừng luồng thực thi ngay tại advice, nên method `add*` sẽ không được gọi.