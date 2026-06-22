# Edu-Data Nigeria — Deployment & Architecture Roadmap

---

## Phase 1 — What Was Built (Go Live Now)

**Single-file SPA** (`index.html`) with:
- Interactive Nigeria map (Leaflet.js + CartoDB dark tiles)
- 8 Chart.js visualizations (enrollment trends, regional breakdowns, budget, infrastructure)
- Full 36-state compliance leaderboard with filters
- Seeded realistic data for all 37 states + FCT
- Animated counters, scroll reveal, responsive design
- Zero backend dependency — deploys anywhere

---

## Deployment (5 minutes, FREE)

### Option A: Vercel (Recommended)
```bash
npm i -g vercel
vercel --name edudata-nigeria
# Done. Get your URL → share with partners/funders
```

### Option B: Netlify Drop
1. Go to https://app.netlify.com/drop
2. Drag & drop the `index.html` file
3. Done — live URL instantly

### Option C: GitHub Pages
```bash
git init
git add .
git commit -m "Edu-Data Phase 1"
git remote add origin https://github.com/your-org/edudata-nigeria
git push -u origin main
# Enable GitHub Pages in repo settings → Source: main branch
```

### Option D: Your Oracle Cloud VPS (for full stack later)
```bash
# Upload index.html to server
scp index.html ubuntu@YOUR_IP:/var/www/edudata/
# Serve with Nginx (config below)
```

**Nginx config snippet:**
```nginx
server {
    listen 80;
    server_name edudata.ng www.edudata.ng;
    root /var/www/edudata;
    index index.html;
    location / { try_files $uri $uri/ /index.html; }
}
```

---

## Full Architecture (What We Build Next)

```
┌─────────────────────────────────────────────────────────┐
│                     FRONTEND (Next.js)                   │
│  Dashboard · State Explorer · School Finder · API Docs   │
└─────────────────────────┬───────────────────────────────┘
                          │ REST + WebSocket
┌─────────────────────────▼───────────────────────────────┐
│               BACKEND API (Node.js / Express)            │
│  Auth · Rate Limiting · Caching (Redis) · Webhooks      │
└──────┬──────────────────┬──────────────────┬────────────┘
       │                  │                  │
┌──────▼──────┐  ┌────────▼──────┐  ┌───────▼───────┐
│ PostgreSQL  │  │  Data Jobs    │  │  File Storage │
│  Primary DB │  │  (Bull Queue) │  │  (S3/MinIO)   │
└─────────────┘  └────────┬──────┘  └───────────────┘
                          │
         ┌────────────────┼────────────────┐
         │                │                │
┌────────▼──────┐ ┌───────▼──────┐ ┌──────▼──────────┐
│ Python Crawl  │ │ Score Engine │ │ Brief Generator  │
│ (Scrapy/BS4)  │ │ (Compliance) │ │ (Claude API)     │
└───────────────┘ └──────────────┘ └─────────────────┘
```

---

## Phase 2 — Backend & Real Data (Month 2–4)

**Stack:** Node.js + Express · PostgreSQL · Redis · BullMQ

### 2.1 Database Schema (PostgreSQL)

```sql
-- Core tables
CREATE TABLE states (id, name, region, geom);
CREATE TABLE lgas (id, state_id, name, geom);
CREATE TABLE schools (id, lga_id, name, type, coordinates, emis_code);

-- Data tables
CREATE TABLE enrollment_records (
  id, school_id, year, level, male, female, total,
  data_source, collected_at
);
CREATE TABLE funding_records (
  id, state_id, year, federal_allocation, state_budget,
  lga_allocation, per_student_amount
);
CREATE TABLE infrastructure_records (
  id, school_id, year, has_water, has_electricity,
  has_internet, classroom_count, toilet_count, condition_score
);
CREATE TABLE compliance_scores (
  id, state_id, year, quarter, score, breakdown JSONB,
  computed_at
);
CREATE TABLE data_briefs (
  id, title, type, content, period, published_at, pdf_url
);
```

### 2.2 REST API Endpoints

```
GET /api/v1/states                          # All states summary
GET /api/v1/states/:id                      # State detail + history
GET /api/v1/states/:id/schools              # Schools in state
GET /api/v1/lgas                            # All LGA data
GET /api/v1/enrollment?year=2024&region=NW  # Filtered enrollment
GET /api/v1/funding?year=2024               # Funding data
GET /api/v1/infrastructure                  # Infrastructure index
GET /api/v1/compliance?sort=score&dir=desc  # Compliance leaderboard
GET /api/v1/briefs                          # Data briefs list
GET /api/v1/briefs/:id                      # Single brief
GET /api/v1/search?q=                       # Global search
GET /api/v1/export?format=csv&dataset=...   # Data export
```

### 2.3 Environment Variables

```bash
DATABASE_URL=postgresql://user:pass@localhost:5432/edudata
REDIS_URL=redis://localhost:6379
PORT=3001
JWT_SECRET=...
API_KEY_SALT=...
CLAUDE_API_KEY=...          # For brief generation
SENDGRID_KEY=...            # For alerts
```

---

## Phase 3 — Data Crawlers (Month 3–5)

**Stack:** Python · Scrapy · BeautifulSoup4 · Playwright (for JS-rendered sites)

### Target Data Sources

| Source | Data | Method |
|--------|------|--------|
| UBEC (ubec.gov.ng) | Basic education stats, infrastructure | HTTP scrape |
| FME (education.gov.ng) | Policy documents, budgets | HTTP scrape |
| NBS (nigerianstat.gov.ng) | Demographic & literacy data | API + scrape |
| WAEC (waec.org.ng) | BECE/WASSCE results by state | Scrape |
| JAMB (jamb.gov.ng) | UTME stats, admission data | Scrape |
| NERDC | Curriculum & textbook data | Scrape |
| State Ministry Sites | State-level budgets | Playwright |
| World Bank Open Data | Aid & development data | REST API |
| UNICEF MICS | Child welfare indicators | CSV download |

### Crawler Architecture

```python
# scrapy project structure
edudata_crawlers/
├── spiders/
│   ├── ubec_spider.py
│   ├── nbs_spider.py
│   ├── fme_spider.py
│   └── waec_spider.py
├── pipelines.py          # Data cleaning + DB write
├── middlewares.py        # Rate limiting, proxies
└── settings.py
```

### Sample Spider

```python
class UBECSpider(scrapy.Spider):
    name = "ubec"
    start_urls = ["https://ubec.gov.ng/statistics/"]

    def parse(self, response):
        for row in response.css('table.stats-table tr'):
            yield {
                'state': row.css('td:nth-child(1)::text').get(),
                'schools': row.css('td:nth-child(2)::text').get(),
                'enrollment': row.css('td:nth-child(3)::text').get(),
                'year': 2024,
                'source': 'UBEC'
            }
```

---

## Phase 4 — Cron Jobs (Month 4–5)

**Stack:** BullMQ (Node.js) + node-cron · Runs on Oracle Cloud

```javascript
// jobs/scheduler.js
const jobs = [
  { name: 'crawl-ubec',        cron: '0 2 * * *'  },  // Daily 2AM
  { name: 'crawl-nbs',         cron: '0 3 * * 0'  },  // Weekly Sunday
  { name: 'compute-compliance',cron: '0 6 1 * *'  },  // Monthly 1st
  { name: 'generate-brief',    cron: '0 8 1 * *'  },  // Monthly 1st
  { name: 'send-alerts',       cron: '0 9 1 * *'  },  // Monthly 1st
  { name: 'refresh-cache',     cron: '*/30 * * * *' }, // Every 30min
];
```

### Compliance Score Engine

```javascript
// Composite score formula
function computeCompliance(state) {
  const weights = {
    dataReporting:    0.25,   // Is data being submitted?
    enrollmentRate:   0.20,   // NER vs national benchmark
    infraScore:       0.20,   // Physical infrastructure
    budgetCompliance: 0.20,   // Education % of state budget
    teacherRatio:     0.15,   // Pupil-teacher ratio
  };
  return Object.entries(weights)
    .reduce((sum, [key, weight]) => sum + state[key] * weight, 0);
}
```

### AI Brief Generator (Claude API)

```javascript
// jobs/generateBrief.js
async function generateMonthlyBrief(month, data) {
  const response = await anthropic.messages.create({
    model: 'claude-opus-4-5',
    max_tokens: 4000,
    messages: [{
      role: 'user',
      content: `Generate a professional education data brief for Nigeria for ${month}.
      
      Key data: ${JSON.stringify(data)}
      
      Format: Executive summary, 5 key findings, 3 policy recommendations,
      state spotlights (top 3 and bottom 3), trend analysis.
      Use formal policy language suitable for government and NGO audiences.`
    }]
  });
  return response.content[0].text;
}
```

---

## Phase 5 — Full Next.js Frontend (Month 5–7)

**Stack:** Next.js 14 · TypeScript · TailwindCSS · Recharts · React-Leaflet

### Project Structure

```
apps/web/
├── app/
│   ├── page.tsx                 # Landing / hero
│   ├── dashboard/page.tsx       # National overview
│   ├── states/
│   │   ├── page.tsx             # States map
│   │   └── [slug]/page.tsx      # State detail
│   ├── schools/
│   │   ├── page.tsx             # School finder
│   │   └── [emis]/page.tsx      # School profile
│   ├── financing/page.tsx
│   ├── infrastructure/page.tsx
│   ├── briefs/
│   │   ├── page.tsx
│   │   └── [id]/page.tsx
│   └── api/                     # API route proxies
├── components/
│   ├── maps/NigeriaMap.tsx
│   ├── charts/
│   ├── dashboard/
│   └── ui/
└── lib/
    ├── api.ts
    └── types.ts
```

---

## Deployment (Full Stack — Oracle Cloud Always Free)

```bash
# Oracle Cloud Always Free: 4 OCPUs, 24GB RAM, 200GB storage

# 1. Provision VM (Ubuntu 22.04)
# 2. Install stack
sudo apt update && sudo apt install -y nodejs npm python3 python3-pip postgresql redis nginx certbot

# 3. Setup PostgreSQL
sudo -u postgres createuser edudata
sudo -u postgres createdb edudata_production

# 4. Clone and setup
git clone https://github.com/your-org/edudata-nigeria
cd edudata-nigeria
npm install && npm run build

# 5. PM2 process manager
npm i -g pm2
pm2 start ecosystem.config.js
pm2 startup && pm2 save

# 6. Nginx + SSL
sudo certbot --nginx -d edudata.ng

# ecosystem.config.js
module.exports = {
  apps: [
    { name: 'edudata-api',      script: 'apps/api/dist/server.js', instances: 2 },
    { name: 'edudata-web',      script: 'apps/web/.next/server.js' },
    { name: 'edudata-workers',  script: 'apps/workers/dist/index.js' },
  ]
};
```

---

## Budget Estimate (Full Stack)

| Item | Cost/Month | Notes |
|------|-----------|-------|
| Oracle Cloud VPS | **FREE** | Always Free tier |
| Domain (edudata.ng) | ~₦15,000/yr | ~$10/yr |
| SendGrid (alerts) | FREE | 100 emails/day |
| Claude API (briefs) | ~$5–10 | ~1M tokens/month |
| CDN (Cloudflare) | FREE | |
| **Total** | **~$10–15/mo** | **Essentially free** |

---

## What to Pitch to Funders

With Phase 1 live you can demonstrate:
- ✅ Full Nigeria state-level data portal
- ✅ Interactive map + 8 live visualizations
- ✅ Compliance scoring system for 37 states
- ✅ Working prototype at [your URL]
- ✅ Crawlers + AI briefs architecture ready

**Next ask:** $30,000–50,000 seed for Phase 2–4 (6 months runway):
- 1 backend developer (contract)
- Government data partnerships (FME, NBS, UBEC)
- MNO zero-rating negotiations
- Community data collection pilot in 3 LGAs

---

*Edu-Data Nigeria · Open Source · MIT License*
