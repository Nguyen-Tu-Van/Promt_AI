# Bug Notes

> Ghi chú các bug đã gặp và cách giải quyết trong quá trình phát triển.

---

## Bug #1: WebSocket Reconnect

**Problem:** WebSocket mất kết nối không tự reconnect, gây mất realtime updates.
**Solution:** Sử dụng exponential backoff strategy cho reconnect logic.

---

## Bug #2: Cart State Lost After Refresh

**Problem:** Cart state bị mất sau khi refresh trang.
**Solution:** Persist Redux cart state vào localStorage, rehydrate khi app khởi động.

---

## Template — Thêm Bug Mới

```
## Bug #N: [Tiêu đề ngắn]

**Problem:** [Mô tả vấn đề]
**Root Cause:** [Nguyên nhân gốc, nếu biết]
**Solution:** [Cách giải quyết]
**Status:** [Fixed / In Progress / Investigating]
**Related:** [File, API endpoint, hoặc feature liên quan]
```