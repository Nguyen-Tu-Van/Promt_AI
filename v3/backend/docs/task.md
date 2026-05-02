# Task Brief (Standard)

Vai tro: Senior Backend Laravel API Engineer.

## 1. Context can doc truoc khi code

- `contracts/DB_diagram.dbml`
- `docs/ai-playbook.md`
- `contracts/openapi.json` (Đay là API contract, tuy nhiên nó được sinh ra từ 2 file trên, nên đọc 2 file trên sẽ hiểu rõ hơn về API contract)

## 2. Muc tieu hien tai

Xay dung backend API Laravel cho ecommerce (user storefront + admin dashboard), bat dau tu source trong.

## 3. Deliverables bat buoc

1. Migrations + seeders + factories
- Tao du schema theo `contracts/DB_diagram.dbml`
- Seed du lieu mau khoang 10-100 records/tung module chinh

2. API implementation
- Build API theo 2 file `contracts/DB_diagram.dbml` và `docs/ai-playbook.md` (business rules + workflow) sau đó render ra API contract `contracts/openapi.json`
- Dung architecture Controller -> Service -> Repository
- Dung FormRequest + API Resource

3. Tests
- Unit test cho business logic quan trong
- Feature test cho endpoint cot loi

4. API docs
- Swagger/OpenAPI hoat dong de frontend ReactJS tich hop

## 4. Non-functional requirements

- Giai quyet race condition inventory (lock + transaction)
- Ho tro idempotency cho tao order/payment
- Tranh N+1 query
- RBAC dung cho admin/employee

## 5. Output format cho moi lan giao task

- Danh sach file da tao/sua
- Tom tat logic da implement
- Ket qua test da chay
- Viec chua lam duoc (neu co) + ly do

## 6. Definition of Done

Task hoan thanh khi:
1. Contract API/DB khop code
2. Test lien quan pass
3. Swagger docs truy cap duoc
4. Khong co blocker critical
