# Swan AI Clone - Backend API

Deploy this to Railway.app to receive tracking data from your website.

## Quick Deploy to Railway

### Step 1: Create Railway Account
1. Go to [railway.app](https://railway.app)
2. Sign up with GitHub

### Step 2: Create New Project
1. Click "New Project"
2. Select "Deploy from GitHub repo"
3. Connect this repository

### Step 3: Add Environment Variables
In Railway dashboard, go to Variables tab and add:

```
APOLLO_API_KEY=your_apollo_key
HUNTER_API_KEY=your_hunter_key
OPENAI_API_KEY=your_openai_key
IPINFO_TOKEN=your_ipinfo_token (optional)
SLACK_WEBHOOK_URL=your_slack_webhook (optional)
```

### Step 4: Deploy
Railway will auto-deploy. You'll get a URL like:
`https://swan-backend-production.up.railway.app`

### Step 5: Update Website Tracking Script
Update the tracking script in your website with your Railway URL.

## API Endpoints

- `GET /` - Health check
- `POST /webhook/visitor` - Receive tracking data
- `GET /api/leads` - Get all leads
- `GET /api/leads/{id}` - Get single lead
- `GET /api/stats` - Dashboard stats
- `POST /api/test-visitor?domain=X` - Test enrichment

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| APOLLO_API_KEY | Yes | Company enrichment |
| HUNTER_API_KEY | Yes | Contact finding |
| OPENAI_API_KEY | Yes | AI scoring |
| IPINFO_TOKEN | No | IP lookup (works without) |
| SLACK_WEBHOOK_URL | No | Hot lead alerts |
