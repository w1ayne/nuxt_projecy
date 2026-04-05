# FastAPI + MariaDB

## 1) ติดตั้งแพ็กเกจ

```powershell
pip install -r backend/requirements.txt
```

## 2) ตั้งค่า environment

```powershell
copy backend/.env.example .env
```

แก้ค่าในไฟล์ `.env` ให้ตรงกับ MariaDB ของคุณ

## 3) รันเซิร์ฟเวอร์

```powershell
uvicorn main:app --reload
```

## 4) ทดสอบ

- http://127.0.0.1:8000/
- http://127.0.0.1:8000/health
- http://127.0.0.1:8000/docs

## 5) Login API

`POST /auth/login`

ตัวอย่าง body:

```json
{
	"username": "admin",
	"password": "admin123"
}
```

ตัวอย่าง response:

```json
{
	"access_token": "<token>",
	"token_type": "bearer",
	"expires_in": 3600
}
```
