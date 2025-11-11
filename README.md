# Finance API

Deskripsi singkat
-----------------
Project ini adalah sebuah API backend berbasis Django dan Django REST Framework untuk manajemen keuangan sederhana (kategori dan transaksi). Proyek menggunakan JSON Web Tokens (JWT) untuk otentikasi (dengan package `djangorestframework-simplejwt`).

Struktur singkat
----------------
- `manage.py` — entry-point Django.
- `finance_api/` — konfigurasi project (settings, urls, wsgi/asgi).
- `transactions/` — aplikasi utama yang berisi model, serializer, viewset, dan endpoint API.

Teknologi
---------
- Python 3.10+ (disarankan)
- Django 4.x/5.x
- Django REST Framework
- djangorestframework-simplejwt

Persyaratan
-----------
Pastikan Python dan pip tersedia di sistem. Disarankan menggunakan virtual environment.

Instalasi (PowerShell)
----------------------
Buat virtual environment dan aktifkan, lalu install dependency. Jika repository tidak menyediakan `requirements.txt` gunakan perintah instal paket berikut:

```powershell
# di direktori project (di mana manage.py berada)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
# Jika Anda memiliki requirements.txt
if (Test-Path requirements.txt) { pip install -r requirements.txt } else { pip install django djangorestframework djangorestframework-simplejwt }
```

Migrate database
----------------
```powershell
# Buat/menerapkan migrasi
python manage.py makemigrations
python manage.py migrate
```

Buat superuser (opsional, untuk admin)
------------------------------------
```powershell
python manage.py createsuperuser
```

Menjalankan server
------------------
```powershell
python manage.py runserver 0.0.0.0:8000
```

Endpoint utama
---------------
Berdasarkan `finance_api/urls.py`, endpoint yang tersedia:
- Admin: `/admin/`
- API base router: `/api/`
  - `GET/POST/PUT/PATCH/DELETE /api/categories/` — resource kategori (via `CategoryViewSet`).
  - `GET/POST/PUT/PATCH/DELETE /api/transactions/` — resource transaksi (via `TransactionViewSet`).
- JWT Auth:
  - `POST /api/token/` — dapatkan access & refresh token (kirim username & password).
  - `POST /api/token/refresh/` — tukar refresh token untuk access token baru.

Otentikasi
----------
Gunakan JWT untuk endpoint yang dilindungi. Contoh: setelah menerima `access` token, sertakan header:

```
Authorization: Bearer <access_token>
```

Contoh permintaan (PowerShell / curl)
------------------------------------
Mendapatkan token:
```powershell
curl -X POST "http://127.0.0.1:8000/api/token/" -H "Content-Type: application/json" -d '{"username":"youruser","password":"yourpass"}'
```
Membuat kategori (mis. jika endpoint memerlukan autentikasi):
```powershell
curl -X POST "http://127.0.0.1:8000/api/categories/" -H "Authorization: Bearer <access_token>" -H "Content-Type: application/json" -d '{"name":"Makanan"}'
```

Model dan kode sumber
---------------------
Model dan implementasi detail berada di `transactions/models.py`, serializer di `transactions/serializers.py`, dan viewset di `transactions/views.py`.

Menjalankan tes
---------------
Untuk menjalankan test unit (jika ada):

```powershell
python manage.py test
# atau untuk hanya app transactions
python manage.py test transactions
```

Troubleshooting
---------------
- Jika ada error migrasi, hapus file database (hanya untuk development) dan ulang migrasi.
- Pastikan virtualenv aktif saat menjalankan perintah `manage.py`.
- Jika dependensi belum lengkap, tambahkan `requirements.txt` dan jalankan `pip install -r requirements.txt`.

Catatan
------
README ini dibuat berdasarkan struktur proyek yang tersedia (terutama `finance_api/urls.py` yang menunjukkan router untuk `categories` dan `transactions` serta endpoint JWT). Untuk detail field model dan payload JSON, lihat `transactions/serializers.py` dan `transactions/models.py`.
