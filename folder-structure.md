Tech Stack & Folder Structure

## Tech Stack

### Frontend & Backend (Next.js Full-Stack)

- _Next.js 14_ (App Router) - Full-stack framework
- _React 18_ - UI library
- _TypeScript_ - Type safety
- _Tailwind CSS_ - Styling
- _shadcn/ui_ - UI components
- _Recharts_ - Charts for price history
- _Zustand_ - Lightweight state management

### Web Scraping & Automation

- _Cheerio_ - HTML parsing (simple scraping)
- _Puppeteer_ or _Playwright_ - For JS-heavy sites (optional for MVP)
- _node-cron_ - Schedule scraping jobs

### Database & Storage

- _Spostgres(prisma) with supabase.

### AI Integration (Optional for MVP, but recommended)

- _Github OpenAI GPT-4o - For price predictions and insights
- _Github OpenAI GPT-40_ - Alternative for AI analysis

### Automation (Phase 2)

- _n8n_ - Can be integrated later via webhooks

## Folder Structure

competitor-price-tracker/
├── src/
│ ├── app/
│ │ ├── layout.tsx
│ │ ├── page.tsx # Dashboard home
│ │ ├── globals.css
│ │ ├── api/
│ │ │ ├── scrape/
│ │ │ │ └── route.ts # Trigger scraping
│ │ │ ├── competitors/
│ │ │ │ ├── route.ts # GET/POST competitors
│ │ │ │ └── [id]/
│ │ │ │ └── route.ts # UPDATE/DELETE competitor
│ │ │ ├── prices/
│ │ │ │ └── route.ts # Get price history
│ │ │ ├── alerts/
│ │ │ │ └── route.ts # Get active alerts
│ │ │ └── insights/
│ │ │ └── route.ts # AI-powered insights
│ │ ├── dashboard/
│ │ │ └── page.tsx # Main dashboard view
│ │ └── setup/
│ │ └── page.tsx # Competitor setup form
│ │
│ ├── components/
│ │ ├── ui/ # shadcn components
│ │ │ ├── button.tsx
│ │ │ ├── card.tsx
│ │ │ ├── table.tsx
│ │ │ ├── input.tsx
│ │ │ ├── badge.tsx
│ │ │ └── alert.tsx
│ │ ├── dashboard/
│ │ │ ├── PriceComparisonTable.tsx
│ │ │ ├── PriceHistoryChart.tsx
│ │ │ ├── CompetitivePosition.tsx
│ │ │ ├── AlertsList.tsx
│ │ │ └── SuggestedActions.tsx
│ │ ├── setup/
│ │ │ ├── CompetitorForm.tsx
│ │ │ └── ProductMappingForm.tsx
│ │ └── shared/
│ │ ├── Header.tsx
│ │ └── LoadingSpinner.tsx
│ │
│ ├── lib/
│ │ ├── db/
│ │ │ ├── index.ts # Database initialization
│ │ │ ├── schema.ts # Database schema
│ │ │ └── queries.ts # Database queries
│ │ ├── scrapers/
│ │ │ ├── base-scraper.ts # Base scraper class
│ │ │ ├── cheerio-scraper.ts # Cheerio implementation
│ │ │ └── scraper-factory.ts # Scraper selector
│ │ ├── ai/
│ │ │ ├── openai-client.ts # OpenAI integration
│ │ │ └── price-analyzer.ts # AI price analysis
│ │ ├── utils/
│ │ │ ├── price-calculator.ts # Price comparison logic
│ │ │ ├── alert-checker.ts # Alert threshold logic
│ │ │ └── date-helpers.ts # Date formatting
│ │ └── types/
│ │ └── index.ts # TypeScript types
│ │
│ └── jobs/
│ └── scraping-job.ts # Cron job for scheduled scraping
│
├── prisma/ # If using Prisma (optional)
│ └── schema.prisma
│
├── public/
│ └── favicon.ico
│
├── .env.local # Environment variables
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── next.config.js
└── README.md

## Key Files Breakdown

### Database Schema (src/lib/db/schema.ts)

// SQLite schema
export interface Competitor {
id: string;
name: string;
url: string;
selector: string; // CSS selector for price
created_at: string;
}

export interface Product {
id: string;
name: string;
internal_price: number;
competitor_id: string;
competitor_url: string;
}

export interface PriceHistory {
id: string;
product_id: string;
price: number;
scraped_at: string;
}

export interface Alert {
id: string;
product_id: string;
threshold: number; // percentage
triggered_at: string;
message: string;
}

## Environment Variables (.env.local)

env

# Database

DATABASE_URL="file:./dev.db"

# OpenAI (optional for AI features)

OPENAI_API_KEY="your-key-here"

# Scraping settings

SCRAPE_INTERVAL="0 _/6 _ \* \*" # Every 6 hours
MAX_SCRAPE_RETRIES=3

## Package.json Dependencies

{
"dependencies": {
"next": "^14.0.0",
"react": "^18.2.0",
"react-dom": "^18.2.0",
"typescript": "^5.3.0",
"tailwindcss": "^3.4.0",
"cheerio": "^1.0.0-rc.12",
"better-sqlite3": "^9.2.0",
"node-cron": "^3.0.3",
"recharts": "^2.10.0",
"zustand": "^4.4.7",
"openai": "^4.20.0",
"axios": "^1.6.0",
"zod": "^3.22.0"
},
"devDependencies": {
"@types/node": "^20.0.0",
"@types/react": "^18.2.0",
"@types/better-sqlite3": "^7.6.8",
"@types/node-cron": "^3.0.11"
}
}

## Quick Start Commands

# Create Next.js project

npx create-next-app@latest competitor-tracker --typescript --tailwind --app

# Install dependencies

npm install cheerio better-sqlite3 node-cron recharts zustand axios zod

# Optional: AI features

npm install openai

# Optional: shadcn/ui

npx shadcn-ui@latest init
npx shadcn-ui@latest add button card table input badge alert

# Run development server

npm run dev

This structure is _MVP-ready_ and can be built in _4-6 hours_ while remaining scalable for future features like authentication, n8n integration, and advanced AI capabilities.
Write to Alexis Grantuza
