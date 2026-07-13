# FoodExpress — Restaurant & Menu Service

> **Texnologiya:** Python / FastAPI · PostgreSQL (`restaurant_db`) · Port `8001`
> **Markaziy hujjatlar:** [foodexpress-docs](https://github.com/javlonbek16/foodexpress-docs)

## 1. Servis maqsadi

Restoranlar, kategoriyalar, menyu va taomlar katalogi. Mijoz ilovasi shu yerdan o'qiydi; Order servis buyurtma yaratishda bu servisдан narx/mavjudlikni tekshiradi.

## 2. Talablar (intern nima qilishi kerak)

### Funksional
- [ ] Restoran CRUD (`menu.manage`), ro'yxat va bitta restoran o'qish (`restaurant.read`).
- [ ] Kategoriya CRUD.
- [ ] Menyu/taom CRUD (`menu.manage`): nom, narx, kategoriya, `is_available`, rasm URL.
- [ ] Restoran menyusini olish (`GET /restaurants/{id}/menu`).
- [ ] Order servis uchun ichki tekshiruv endpointi: menu item mavjud va narxini qaytarish.

### Texnik
- [ ] JWT lokal tekshiruv (`JWT_SECRET`, `permissions[]`) — [RBAC.md](https://github.com/javlonbek16/foodexpress-docs/blob/main/RBAC.md).
- [ ] RESTAURANT roli faqat **o'z** restoranini boshqaradi (ownership).
- [ ] Swagger: `http://localhost:8001/docs` (FastAPI avtomatik). CORS yoqilgan.
- [ ] Pydantic validatsiya, yagona xatolik formati.

## 3. Ma'lumotlar modeli (`restaurant_db`)

**restaurants** — `id` (UUID), `owner_user_id`, `name`, `description`, `address`, `is_open`, `created_at`
**categories** — `id`, `restaurant_id` (FK), `name`, `sort_order`
**menu_items** — `id`, `restaurant_id` (FK), `category_id` (FK), `name`, `description`, `price`, `currency`, `is_available`, `image_url`

> `owner_user_id` — Auth servisдаги userId (reference, FK emas).

## 4. Asosiy endpointlar

| Method | Path | Permission |
|---|---|---|
| GET | `/restaurants` | `restaurant.read` |
| GET | `/restaurants/{id}` | `restaurant.read` |
| POST | `/restaurants` | `menu.manage` |
| GET | `/restaurants/{id}/menu` | `restaurant.read` |
| GET | `/categories` | `restaurant.read` |
| POST | `/categories` | `menu.manage` |
| POST | `/menu-items` | `menu.manage` |
| PATCH | `/menu-items/{id}` | `menu.manage` |
| GET | `/internal/menu-items/{id}` | auth | Order servis uchun narx/mavjudlik |

## 5. Acceptance criteria
- ✅ RESTAURANT roli boshqa restoran menyusini tahrirlay olmaydi (`403`).
- ✅ `restaurant.read` bo'lgan har kim menyuni o'qiy oladi.
- ✅ `is_available=false` taom buyurtma uchun rad etiladi (Order tekshiruvda).
- ✅ Swagger to'liq, API-CONTRACTS.md ga mos.

## 6. Arxitektura chegaralari
- ❌ API Gateway yo'q. ❌ Boshqa baza yo'q. ✅ Faqat lokal.

## 7. O'rganish maqsadi
FastAPI + SQLAlchemy/Pydantic, RESTful katalog dizayni, JWT tekshiruv, ownership asosida avtorizatsiya, servislararo ichki API.


# Deployed in Aws: https://product.foodex.uz/docs
