# Prompt: Deploy NEXUS to Production

Copy this prompt to deploy NEXUS to a cloud environment.

---

## Context

I have a working Streamlit dashboard called NEXUS. Current setup:
- Runs locally via `streamlit run app.py`
- Uses yfinance for data (free, rate-limited)
- No authentication
- No database (in-memory data)

I want to deploy this to production.

## Questions to Answer First

1. **Cloud Platform:**
   - [ ] Streamlit Cloud (easiest, free tier)
   - [ ] AWS (EC2, ECS, or Lambda)
   - [ ] Google Cloud Run
   - [ ] Azure Container Apps
   - [ ] Heroku
   - [ ] Self-hosted (specify: _____)

2. **Authentication:**
   - [ ] None needed (public dashboard)
   - [ ] Simple password protection
   - [ ] OAuth (Google, GitHub)
   - [ ] Enterprise SSO (SAML, OIDC)

3. **Data Persistence:**
   - [ ] None (fetch fresh each time)
   - [ ] Cache to Redis
   - [ ] PostgreSQL database
   - [ ] S3/Cloud Storage for files

4. **Data Feed:**
   - [ ] Keep yfinance (free but unreliable)
   - [ ] Upgrade to Polygon.io (paid, reliable)
   - [ ] Use Alpha Vantage
   - [ ] Other: _____

5. **Scaling:**
   - [ ] Single user (just me)
   - [ ] Small team (<10 users)
   - [ ] Department (~50 users)
   - [ ] Enterprise (100+ users)

## Deployment Options

### Option A: Streamlit Cloud (Recommended for MVP)

**Pros:** Free, easy, no DevOps
**Cons:** Limited customization, public URL

```bash
# 1. Push to GitHub
git init
git add .
git commit -m "Initial NEXUS deployment"
git remote add origin https://github.com/[user]/nexus.git
git push -u origin main

# 2. Go to share.streamlit.io
# 3. Connect GitHub repo
# 4. Deploy
```

**Secrets:** Add API keys in Streamlit Cloud dashboard.

### Option B: Docker + Cloud Run

**Pros:** Scalable, professional
**Cons:** More setup required

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8501
CMD ["streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

```bash
# Build and deploy
gcloud builds submit --tag gcr.io/[PROJECT]/nexus
gcloud run deploy nexus --image gcr.io/[PROJECT]/nexus --platform managed
```

### Option C: AWS ECS

**Pros:** Enterprise-ready, full control
**Cons:** Complex, costs money

See `instructions/aws-deploy.md` for full guide.

## Environment Variables

```bash
# Required for production
POLYGON_API_KEY=xxx          # If using Polygon.io
OPENAI_API_KEY=xxx           # If using RAG features

# Optional
STREAMLIT_SERVER_PORT=8501
STREAMLIT_SERVER_HEADLESS=true
```

## Security Checklist

- [ ] No API keys in code (use environment variables)
- [ ] No hardcoded passwords
- [ ] HTTPS enabled (automatic on most platforms)
- [ ] Rate limiting for data fetches
- [ ] Error handling for external API failures

## Monitoring

- [ ] Set up health check endpoint
- [ ] Configure logging (CloudWatch, Stackdriver)
- [ ] Set up alerts for errors
- [ ] Monitor API rate limits

---

Please deploy NEXUS to [PLATFORM] with [REQUIREMENTS].
