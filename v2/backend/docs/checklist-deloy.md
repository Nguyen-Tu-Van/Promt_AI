# Checklist Deploy

Trước khi deploy cần kiểm tra các mục sau.

---

## Environment

```
APP_ENV=production
APP_DEBUG=false
```

---

## Cache

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## Queue

- Use Redis queue worker
- Supervisor manage workers

---

## Database

- Check indexes
- Run migrations

---

## Security

- Disable debug
- Check CORS
- Enable rate limiting

---

## Performance

- Use Redis cache
- Optimize queries
- Avoid N+1
- Use eager loading
