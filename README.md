<div dir="rtl">

<h1 align="center">Delivery Online Shop Backend</h1>

<p align="center">
  <b>بک‌اند فروشگاه اینترنتی چندفروشنده‌ای، کاملاً داکرایز شده</b>
</p>

<p align="center">
  <img alt="Django" src="https://img.shields.io/badge/Django-4.0-092E20?logo=django&logoColor=white">
  <img alt="DRF" src="https://img.shields.io/badge/DRF-3.13-A30000">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Nginx" src="https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white">
</p>

---

## درباره‌ی پروژه

یک API برای فروشگاه اینترنتی که چند فروشنده (multivendor) دارد: هر فروشنده فروشگاه خودش را در سایت ثبت می‌کند و محصولاتش را می‌فروشد.
مشتری‌ها محصول را پیدا می‌کنند، نظر و امتیاز می‌دهند، به علاقه‌مندی‌ها اضافه می‌کنند و از سبد خرید سفارش می‌دهند.

## امکانات

- **کاربر**: مدل کاربر سفارشی با ورود با شماره موبایل و رمز، کد پیامکی
- **فروشگاه**: ثبت فروشگاه توسط فروشنده‌ها
- **محصول**: دسته‌بندی سه‌سطحی، برند، تگ، چند عکس برای هر محصول
- **تاریخچه**: نظر، امتیاز و علاقه‌مندی‌ها
- **سبد خرید**: سبد و آیتم‌های سبد برای هر مشتری
- اجرای کامل با Docker Compose: Django + gunicorn، PostgreSQL، Nginx و pgAdmin

## معماری

```mermaid
flowchart LR
    U[کلاینت] --> N[Nginx :8000]
    N --> B[Django + gunicorn]
    B --> P[(PostgreSQL)]
    A[pgAdmin :5051] --> P
```

## API

| پیشوند | اپ |
|---|---|
| `/user/` | ثبت‌نام، ورود، پروفایل |
| `/store/` | فروشگاه‌ها |
| `/product/` | محصولات، دسته‌بندی، برند، تگ |
| `/history/` | نظر، امتیاز، علاقه‌مندی |
| `/cart/` | سبد خرید |

## اجرا با Docker (پیشنهادی)

```bash
docker compose up --build
```

| سرویس | آدرس |
|---|---|
| API (از طریق Nginx) | `http://localhost:8000` |
| pgAdmin | `http://localhost:5051` |

## اجرای بدون Docker

```bash
python -m venv venv
venv\Scripts\activate             # لینوکس/مک: source venv/bin/activate
cd django
pip install -r req.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## ساختار پروژه

```
Delivery_Online_shop_backend/
├── django/
│   ├── delivery/   تنظیمات و URLها
│   ├── user/       کاربر و ورود
│   ├── store/      فروشگاه‌ها
│   ├── product/    محصولات و دسته‌بندی‌ها
│   ├── history/    نظر، امتیاز، علاقه‌مندی
│   └── cart/       سبد خرید
├── nginx/          Dockerfile و تنظیمات Nginx
└── docker-compose.yml
```

## اسکیمای دیتابیس

![اسکیمای دیتابیس](django/Database_Schema.png)

</div>
