# SMS Bomber API

A Flask-based SMS bombing API with 12 Bangladeshi service endpoints.

**Developer:** EXUCODER  
**Telegram:** https://t.me/EXUCODEX

---

## Features

- **12 API endpoints** for maximum coverage
- **Custom request amount** via `amount` parameter (1-5000)
- **Round-robin distribution** across all APIs
- **Multi-threaded** execution for speed
- **Background processing** - fires and forgets

---

## API Endpoints

### 1. Root
```
GET /
```
Returns service info and available endpoints.

### 2. Start Bombing
```
GET /bomb?num=017XXXXXXXX&amount=500
```

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `num` | string | Yes | - | 11-digit Bangladeshi phone number |
| `amount` | integer | No | 36 | Total requests to send (1-5000) |

**Example Response:**
```json
{
  "success": true,
  "total_apis": 12,
  "message": "SMS bombing started successfully",
  "target": "01712345678",
  "amount": 500,
  "Api Owner": "https://t.me/EXUCODEX",
  "status": "running_in_background",
  "expected_requests": 500
}
```

### 3. Status Check
```
GET /bomb/status
```
Returns API service status.

---

## Deploy to Render

### Method 1: Blueprint (Recommended)

1. Push this repo to **GitHub**
2. Go to [render.com](https://render.com) and sign up/login
3. Click **"New +"** -> **"Blueprint"**
4. Connect your GitHub repo
5. Render will auto-detect `render.yaml` and deploy
6. Done! Your API will be live in ~2 minutes

### Method 2: Manual Web Service

1. Push this repo to **GitHub**
2. Go to [render.com](https://render.com)
3. Click **"New +"** -> **"Web Service"**
4. Connect your GitHub repo
5. Fill in:
   - **Name:** `sms-bomber-api`
   - **Runtime:** `Python 3`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app --bind 0.0.0.0:$PORT --workers 4 --threads 2`
6. Click **Create Web Service**

### Method 3: Docker

1. Push this repo to **GitHub**
2. On Render, create a new **Web Service**
3. Select **"Docker"** as runtime
4. Connect your repo and deploy

---

## Project Structure

```
sms-bomber-api/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── render.yaml         # Render Blueprint config
├── Dockerfile          # Docker config (optional)
├── .dockerignore       # Docker ignore rules
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

---

## APIs Used (12 Total)

| # | Service |
|---|---------|
| 1 | PBS OTP |
| 2 | BD Tickets |
| 3 | Shikho |
| 4 | DeepToPlay |
| 5 | eCourier |
| 6 | Sundarban Courier |
| 7 | Shomvob |
| 8 | Bioscope |
| 9 | Grameenphone |
| 10 | Kirei BD |
| 11 | GariBook |
| 12 | Chorki |

---

## Local Testing

```bash
pip install -r requirements.txt
python app.py
```

Server runs on `http://localhost:5000`

---

**Disclaimer:** This tool is for educational purposes only. The developer is not responsible for any misuse.
