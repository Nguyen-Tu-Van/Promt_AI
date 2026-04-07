# Bug Notes

Tài liệu ghi lại các pattern bug hay xảy ra và history bug trong quá trình phát triển.

---

# Phần 1: Common Error Patterns

## N+1 Query

**Problem:** Query trong loop → chậm, nhiều query thừa.

**Solution:** Use eager loading.

```php
// Bad
$users = User::all();
foreach ($users as $user) {
    $user->orders; // N+1
}

// Good
$users = User::with('orders')->get();
```

---

## Transaction Missing

**Problem:** Multiple DB writes nhưng không transaction → data inconsistent khi lỗi giữa chừng.

**Solution:**
```php
DB::transaction(function () {
    // tất cả write operations ở đây
});
```

---

## Oversell Inventory (Race Condition)

**Problem:** 2 order cùng mua 1 sản phẩm, stock chỉ còn 1 → cả 2 đều thành công.

**Solution:** `lockForUpdate()` inside transaction.
```php
DB::transaction(function () {
    $product = Product::lockForUpdate()->find($id);
    if ($product->stock < $quantity) {
        throw new InsufficientStockException();
    }
    $product->decrement('stock', $quantity);
});
```

---

## Double Submit (Duplicate Order)

**Problem:** User bấm nhanh thanh toán 2 lần liên tiếp → tạo 2 order giống nhau.

**Solution:** Idempotency key.
```php
// Client gửi header: X-Idempotency-Key: <uuid>
// Server check key đã tồn tại chưa trước khi tạo order
// Lưu idempotency key vào cache/DB với TTL (ví dụ 24h)
```

---

## API Response Inconsistency

**Problem:** Controller trả JSON format khác nhau giữa các API.

**Solution:** Luôn dùng API Resource + response format chuẩn.

---

## Race Condition Khi Update Inventory

**Problem:** Đọc stock → tính toán → ghi lại → giá trị sai khi concurrent.

**Solution:** Dùng `decrement()` / `increment()` thay vì read-then-write.
```php
// Bad
$product->stock = $product->stock - $quantity;
$product->save();

// Good
$product->decrement('stock', $quantity);
```

---

# Phần 2: Security Checklist

1. **SQL Injection** → Luôn dùng Eloquent/Query Builder, không raw query với user input
2. **XSS** → Escape output, validate input, dùng `htmlspecialchars()`
3. **CSRF** → Laravel tự bảo vệ với middleware VerifyCsrfToken (stateful), API dùng Sanctum token thì không cần
4. **Rate Limiting** → Áp dụng throttle cho login, register, OTP, password reset
5. **Broken Authentication** → Validate token, check permission mọi request, không expose sensitive data trong response

---

# Phần 3: Bug History

Ghi lại các bug gặp phải trong quá trình phát triển.

**Format mẫu:**

## Bug: [Tên bug ngắn gọn]

**Date:** yyyy-mm-dd
**Status:** open | fixed
**Severity:** low | medium | high | critical
**Related files:** [file liên quan]

**Mô tả:**
[Bug xảy ra như thế nào]

**Cause:**
[Nguyên nhân root cause]

**Fix:**
[Cách sửa]

**Lesson learned:**
[Rút kinh nghiệm gì]

---
