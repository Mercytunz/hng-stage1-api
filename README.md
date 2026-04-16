# Personal API - HNG Stage 1

A simple REST API built with Python/FastAPI by **Itunuoluwa Mercy Nwosu**.

## How to Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/Mercytunz/hng-stage1-api
cd hng-stage1-api

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the server
uvicorn main:app --host 0.0.0.0 --port 8000
```

## Endpoints

| Method | Endpoint  | Response |
|--------|-----------|----------|
| GET    | `/`       | `{"message": "API is running"}` |
| GET    | `/health` | `{"message": "healthy"}` |
| GET    | `/me`     | `{"name": "...", "email": "...", "github": "..."}` |

All endpoints return:
- `Content-Type: application/json`
- HTTP status `200`
- Response within 500ms

## Author

- **Name:** Itunuoluwa Mercy Nwosu
- **Email:** mercytunz@gmail.com
- **GitHub:** https://github.com/Mercytunz

## Live URL

http://your-server-ip (will be updated after deployment)
