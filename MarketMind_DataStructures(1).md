# MarketMind: Data Structures & Database Design

**Platform**: Generative AI-Powered Sales & Marketing Intelligence  
**Version**: 1.0  
**Date**: 2024  

---

## 1. Core Entities Overview

The MarketMind platform operates around 7 primary entities plus supporting structures:

| Entity | Purpose | Key Fields |
|--------|---------|-----------|
| **User** | Platform user (Sales Rep, Marketing Manager) | user_id, email, role, preferences |
| **Campaign** | Marketing campaign with AI-generated content | campaign_id, title, type, status, metrics |
| **Lead** | Sales prospect with AI scoring & insights | lead_id, contact_info, lead_score, status |
| **Content** | AI-generated marketing materials | content_id, content_type, platform, body |
| **SalesPitch** | Personalized AI-generated pitch | pitch_id, lead_id, generated_pitch_text, format |
| **Interaction** | Lead behavior event (opens, clicks, calls) | interaction_id, lead_id, type, timestamp |
| **Analytics** | Performance metrics & insights | analytics_id, entity_type, impressions, conversions |

---

## 2. Detailed Entity Schemas

### 2.1 User Entity

**Purpose**: Authenticate users and manage platform access  
**Relationships**: One-to-Many with Campaign, Lead, Content, SalesPitch, Analytics

```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(255) NOT NULL,
    role ENUM('ADMIN', 'SALES_REP', 'MARKETING_MANAGER', 'ANALYST') NOT NULL,
    company_id UUID,
    phone VARCHAR(20),
    photo_url TEXT,
    preferences JSONB DEFAULT '{}',
    api_key VARCHAR(255) UNIQUE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    last_login TIMESTAMP
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_company_id ON users(company_id);
```

**MongoDB Equivalent**:
```json
{
  "_id": "ObjectId",
  "email": "string",
  "password_hash": "string",
  "full_name": "string",
  "role": "string",
  "company_id": "ObjectId",
  "profile": {
    "phone": "string",
    "title": "string",
    "photo_url": "string",
    "bio": "string"
  },
  "preferences": {
    "theme": "light|dark",
    "notifications_enabled": "boolean",
    "language": "string"
  },
  "api_key": "string",
  "is_active": "boolean",
  "created_at": "Date",
  "last_login": "Date"
}
```

---

### 2.2 Campaign Entity

**Purpose**: Marketing campaign with AI-generated content targeting specific audiences  
**Relationships**: One-to-Many with Content, Analytics; Many-to-Many with Lead

```sql
CREATE TABLE campaigns (
    campaign_id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(user_id),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    campaign_type ENUM('EMAIL', 'SOCIAL', 'SMS', 'CONTENT', 'MULTI_CHANNEL') NOT NULL,
    status ENUM('DRAFT', 'ACTIVE', 'PAUSED', 'COMPLETED', 'CANCELLED') NOT NULL,
    budget DECIMAL(12, 2),
    target_audience JSONB NOT NULL,
    generated_content JSONB DEFAULT '[]',
    performance_metrics JSONB DEFAULT '{}',
    ai_model_used VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Target Audience Structure
-- {
--   "demographics": {"age_range": [25, 55], "job_title": ["Manager", "Director"]},
--   "interests": ["technology", "business", "innovation"],
--   "segments": ["high_value", "engaged"],
--   "geographic": ["US", "EU"],
--   "company_size": "1000+"
-- }

-- Indexes
CREATE INDEX idx_campaigns_user_id ON campaigns(user_id);
CREATE INDEX idx_campaigns_status ON campaigns(status);
CREATE INDEX idx_campaigns_created_at ON campaigns(created_at);
```

**MongoDB Equivalent**:
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId",
  "title": "string",
  "description": "string",
  "campaign_type": "string",
  "status": "string",
  "budget": "number",
  "target_audience": {
    "demographics": {},
    "interests": ["string"],
    "segments": ["string"],
    "geographic": ["string"],
    "company_size": "string"
  },
  "content_ids": ["ObjectId"],
  "performance_metrics": {
    "impressions": "number",
    "clicks": "number",
    "conversions": "number",
    "engagement_rate": "number",
    "roi": "number"
  },
  "ai_model_used": "string",
  "created_at": "Date",
  "updated_at": "Date"
}
```

---

### 2.3 Lead Entity

**Purpose**: Sales prospect with AI-generated scoring, segmentation, and insights  
**Relationships**: One-to-Many with SalesPitch, Interaction, Analytics; Many-to-Many with Campaign

```sql
CREATE TABLE leads (
    lead_id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(user_id),
    contact_info JSONB NOT NULL,
    company_info JSONB,
    lead_score INTEGER CHECK (lead_score >= 0 AND lead_score <= 100),
    scoring_factors JSONB NOT NULL,
    behavior_data JSONB DEFAULT '[]',
    segmentation_tags TEXT[] DEFAULT '{}',
    generated_insights JSONB DEFAULT '[]',
    status ENUM('NEW', 'QUALIFIED', 'ENGAGED', 'CONTACTED', 'CONVERTED', 'LOST', 'NURTURING') NOT NULL,
    predicted_conversion JSONB,
    source ENUM('CAMPAIGN', 'MANUAL_IMPORT', 'WEBSITE', 'INTEGRATION', 'API') NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Contact Info Structure
-- {
--   "name": "string",
--   "email": "string",
--   "phone": "string",
--   "title": "string",
--   "linkedin_url": "string"
-- }

-- Scoring Factors Structure
-- {
--   "engagement_score": 75,
--   "fit_score": 85,
--   "intent_score": 60,
--   "timeline_score": 80
-- }

-- Indexes
CREATE INDEX idx_leads_user_id ON leads(user_id);
CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_leads_lead_score ON leads(lead_score DESC);
CREATE INDEX idx_leads_created_at ON leads(created_at);
```

**MongoDB Equivalent**:
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId",
  "contact_info": {
    "name": "string",
    "email": "string",
    "phone": "string",
    "title": "string",
    "linkedin_url": "string"
  },
  "company_info": {
    "name": "string",
    "industry": "string",
    "size": "string",
    "annual_revenue": "number",
    "location": "string"
  },
  "lead_score": "number",
  "scoring_factors": {
    "engagement": "number",
    "fit": "number",
    "intent": "number",
    "timeline": "number"
  },
  "behavior_data": [
    {
      "type": "string",
      "timestamp": "Date",
      "details": {}
    }
  ],
  "segmentation_tags": ["string"],
  "generated_insights": [
    {
      "insight": "string",
      "confidence": "number",
      "generated_at": "Date"
    }
  ],
  "status": "string",
  "predicted_conversion": {
    "probability": "number",
    "timeline_days": "number",
    "confidence": "number"
  },
  "source": "string",
  "created_at": "Date",
  "updated_at": "Date"
}
```

---

### 2.4 Content Entity

**Purpose**: AI-generated marketing content (emails, social posts, blog articles, etc.)  
**Relationships**: Many-to-One with Campaign; One-to-Many with Analytics, Interaction

```sql
CREATE TABLE content (
    content_id UUID PRIMARY KEY,
    campaign_id UUID NOT NULL REFERENCES campaigns(campaign_id),
    user_id UUID NOT NULL REFERENCES users(user_id),
    title VARCHAR(500) NOT NULL,
    content_type ENUM('BLOG_POST', 'EMAIL', 'SOCIAL_POST', 'AD_COPY', 'LANDING_PAGE', 'VIDEO_SCRIPT') NOT NULL,
    platform ENUM('EMAIL', 'LINKEDIN', 'TWITTER', 'FACEBOOK', 'INSTAGRAM', 'WEBSITE', 'MULTI') NOT NULL,
    body TEXT NOT NULL,
    cta_text VARCHAR(255),
    cta_url TEXT,
    ai_model_used VARCHAR(100) NOT NULL,
    generation_prompt TEXT,
    optimization_tags TEXT[] DEFAULT '{}',
    version INTEGER DEFAULT 1,
    status ENUM('DRAFT', 'APPROVED', 'PUBLISHED', 'ARCHIVED') NOT NULL,
    engagement_metrics JSONB DEFAULT '{}',
    seo_metrics JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Engagement Metrics Structure
-- {
--   "views": 1500,
--   "clicks": 120,
--   "shares": 45,
--   "conversions": 8,
--   "ctr": 0.08,
--   "conversion_rate": 0.0053
-- }

-- SEO Metrics Structure
-- {
--   "keyword_density": {},
--   "readability_score": 85,
--   "word_count": 500,
--   "meta_description": "string"
-- }

-- Indexes
CREATE INDEX idx_content_campaign_id ON content(campaign_id);
CREATE INDEX idx_content_user_id ON content(user_id);
CREATE INDEX idx_content_status ON content(status);
CREATE INDEX idx_content_platform ON content(platform);
```

**MongoDB Equivalent**:
```json
{
  "_id": "ObjectId",
  "campaign_id": "ObjectId",
  "user_id": "ObjectId",
  "title": "string",
  "content_type": "string",
  "platform": "string",
  "body": "string",
  "cta": {
    "text": "string",
    "url": "string"
  },
  "ai_model_used": "string",
  "generation_prompt": "string",
  "optimization_tags": ["string"],
  "version": "number",
  "status": "string",
  "engagement_metrics": {
    "views": "number",
    "clicks": "number",
    "shares": "number",
    "conversions": "number",
    "ctr": "number"
  },
  "seo_metrics": {
    "keyword_density": {},
    "readability_score": "number",
    "word_count": "number"
  },
  "created_at": "Date",
  "updated_at": "Date"
}
```

---

### 2.5 SalesPitch Entity

**Purpose**: AI-generated personalized sales pitch tailored to specific lead  
**Relationships**: Many-to-One with Lead, User, Campaign; One-to-Many with Interaction

```sql
CREATE TABLE sales_pitches (
    pitch_id UUID PRIMARY KEY,
    lead_id UUID NOT NULL REFERENCES leads(lead_id),
    user_id UUID NOT NULL REFERENCES users(user_id),
    campaign_id UUID REFERENCES campaigns(campaign_id),
    personalization_data JSONB NOT NULL,
    generated_pitch_text TEXT NOT NULL,
    pitch_format ENUM('EMAIL', 'CALL_SCRIPT', 'VIDEO_OUTLINE', 'PRESENTATION', 'SMS') NOT NULL,
    value_propositions TEXT[] NOT NULL,
    objection_handlers JSONB DEFAULT '[]',
    next_steps TEXT[] DEFAULT '{}',
    sentiment_score FLOAT CHECK (sentiment_score >= -1 AND sentiment_score <= 1),
    effectiveness_rating INTEGER CHECK (effectiveness_rating >= 0 AND effectiveness_rating <= 10),
    ai_model_used VARCHAR(100),
    generation_prompt TEXT,
    status ENUM('DRAFT', 'SENT', 'OPENED', 'ENGAGED', 'CONVERTED', 'REJECTED') NOT NULL DEFAULT 'DRAFT',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Personalization Data Structure
-- {
--   "lead_name": "string",
--   "company_name": "string",
--   "lead_insights": ["string"],
--   "company_pain_points": ["string"],
--   "previous_interactions": ["string"],
--   "buyer_journey_stage": "awareness|consideration|decision",
--   "optimal_timing": "string"
-- }

-- Objection Handlers Structure
-- [
--   {
--     "objection": "Price is too high",
--     "response": "Here's why the ROI justifies...",
--     "confidence": 0.85
--   }
-- ]

-- Indexes
CREATE INDEX idx_sales_pitches_lead_id ON sales_pitches(lead_id);
CREATE INDEX idx_sales_pitches_user_id ON sales_pitches(user_id);
CREATE INDEX idx_sales_pitches_campaign_id ON sales_pitches(campaign_id);
CREATE INDEX idx_sales_pitches_status ON sales_pitches(status);
CREATE INDEX idx_sales_pitches_created_at ON sales_pitches(created_at);
```

**MongoDB Equivalent**:
```json
{
  "_id": "ObjectId",
  "lead_id": "ObjectId",
  "user_id": "ObjectId",
  "campaign_id": "ObjectId",
  "personalization_data": {
    "lead_name": "string",
    "company_name": "string",
    "lead_insights": ["string"],
    "company_pain_points": ["string"],
    "buyer_journey_stage": "string",
    "optimal_timing": "string"
  },
  "generated_pitch_text": "string",
  "pitch_format": "string",
  "value_propositions": ["string"],
  "objection_handlers": [
    {
      "objection": "string",
      "response": "string",
      "confidence": "number"
    }
  ],
  "next_steps": ["string"],
  "sentiment_score": "number",
  "effectiveness_rating": "number",
  "ai_model_used": "string",
  "generation_prompt": "string",
  "status": "string",
  "created_at": "Date",
  "updated_at": "Date"
}
```

---

### 2.6 Interaction Entity

**Purpose**: Track all lead behavior (email opens, link clicks, calls, website visits)  
**Relationships**: Many-to-One with Lead; Optional Many-to-One with Content, SalesPitch

```sql
CREATE TABLE interactions (
    interaction_id UUID PRIMARY KEY,
    lead_id UUID NOT NULL REFERENCES leads(lead_id),
    interaction_type ENUM('EMAIL_OPEN', 'EMAIL_CLICK', 'LINK_CLICK', 'FORM_SUBMIT', 'CALL', 'MEETING', 'WEBSITE_VISIT', 'DOCUMENT_VIEW', 'REPLY') NOT NULL,
    channel ENUM('EMAIL', 'PHONE', 'WEBSITE', 'SOCIAL', 'CRM', 'API') NOT NULL,
    content_id UUID REFERENCES content(content_id),
    pitch_id UUID REFERENCES sales_pitches(pitch_id),
    timestamp TIMESTAMP NOT NULL,
    duration_seconds INTEGER,
    metadata JSONB DEFAULT '{}',
    sentiment ENUM('POSITIVE', 'NEUTRAL', 'NEGATIVE'),
    notes TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Metadata Structure (varies by channel)
-- Email:
// {
//   "email_campaign_id": "string",
//   "subject_line": "string",
//   "open_time": "timestamp",
//   "device_type": "mobile|desktop",
//   "email_client": "gmail|outlook|etc"
// }
-- Website:
// {
//   "page_url": "string",
//   "referrer": "string",
//   "device": "mobile|desktop|tablet",
//   "browser": "string",
//   "time_on_page": "number",
//   "utm_params": {}
// }
-- Call:
// {
//   "call_duration": "number",
//   "call_recording_url": "string",
//   "transcript": "string"
// }

-- Indexes
CREATE INDEX idx_interactions_lead_id ON interactions(lead_id);
CREATE INDEX idx_interactions_type ON interactions(interaction_type);
CREATE INDEX idx_interactions_timestamp ON interactions(timestamp DESC);
CREATE INDEX idx_interactions_content_id ON interactions(content_id);
CREATE INDEX idx_interactions_pitch_id ON interactions(pitch_id);
```

**MongoDB Equivalent**:
```json
{
  "_id": "ObjectId",
  "lead_id": "ObjectId",
  "interaction_type": "string",
  "channel": "string",
  "content_id": "ObjectId",
  "pitch_id": "ObjectId",
  "timestamp": "Date",
  "duration_seconds": "number",
  "metadata": {},
  "sentiment": "string",
  "notes": "string",
  "created_at": "Date"
}
```

---

### 2.7 Analytics Entity

**Purpose**: Aggregate performance metrics for campaigns, content, leads, and pitches  
**Relationships**: Many-to-One with Campaign, Content, Lead, SalesPitch

```sql
CREATE TABLE analytics (
    analytics_id UUID PRIMARY KEY,
    entity_type ENUM('CAMPAIGN', 'CONTENT', 'LEAD', 'PITCH', 'COMPANY_WIDE') NOT NULL,
    entity_id UUID,
    user_id UUID NOT NULL REFERENCES users(user_id),
    date_start DATE NOT NULL,
    date_end DATE NOT NULL,
    impressions INTEGER DEFAULT 0,
    clicks INTEGER DEFAULT 0,
    conversions INTEGER DEFAULT 0,
    engagement_rate FLOAT,
    roi FLOAT,
    cost_per_acquisition DECIMAL(10, 2),
    cost_per_click DECIMAL(10, 2),
    funnel_stage_breakdown JSONB DEFAULT '{}',
    ai_recommendations JSONB DEFAULT '[]',
    trend_data JSONB DEFAULT '[]',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Funnel Stage Breakdown Structure
-- {
--   "awareness": {"count": 5000, "percentage": 100},
--   "consideration": {"count": 1200, "percentage": 24},
--   "decision": {"count": 300, "percentage": 6},
--   "converted": {"count": 45, "percentage": 0.9}
// }

-- AI Recommendations Structure
-- [
//   {
//     "recommendation": "Increase ad spend on high-performing segments",
//     "expected_impact": "15-20% increase in conversions",
//     "confidence": 0.87
//   }
// ]

-- Indexes
CREATE INDEX idx_analytics_entity ON analytics(entity_type, entity_id);
CREATE INDEX idx_analytics_user_id ON analytics(user_id);
CREATE INDEX idx_analytics_date_range ON analytics(date_start, date_end);
```

**MongoDB Equivalent**:
```json
{
  "_id": "ObjectId",
  "entity_type": "string",
  "entity_id": "ObjectId",
  "user_id": "ObjectId",
  "date_range": {
    "start": "Date",
    "end": "Date"
  },
  "metrics": {
    "impressions": "number",
    "clicks": "number",
    "conversions": "number",
    "engagement_rate": "number",
    "roi": "number",
    "cpa": "number",
    "cpc": "number"
  },
  "funnel_stages": {
    "awareness": {"count": "number", "percentage": "number"},
    "consideration": {"count": "number", "percentage": "number"},
    "decision": {"count": "number", "percentage": "number"},
    "converted": {"count": "number", "percentage": "number"}
  },
  "ai_recommendations": [
    {
      "recommendation": "string",
      "expected_impact": "string",
      "confidence": "number"
    }
  ],
  "trend_data": [],
  "created_at": "Date",
  "updated_at": "Date"
}
```

---

## 3. Relationship Diagrams

### Many-to-Many Relationships

```
Campaign ←→ Lead
  └─ junction table: campaign_leads (campaign_id, lead_id)

Campaign ←→ Content
  └─ direct: content.campaign_id references campaigns
```

### One-to-Many Relationships

```
User → Campaign (user creates campaigns)
User → Lead (user owns leads)
User → Content (user creates content)
User → SalesPitch (sales rep creates pitches)
User → Analytics (user views analytics)

Campaign → Content (campaign has multiple content pieces)
Campaign → Analytics (campaign tracked by analytics)

Lead → SalesPitch (lead receives multiple pitches)
Lead → Interaction (lead has interaction history)
Lead → Analytics (lead metrics)

Content → Interaction (content generates interactions)
Content → Analytics (content tracked)

SalesPitch → Interaction (pitch tracked through interactions)
SalesPitch → Analytics (pitch performance metrics)
```

---

## 4. API Data Models (FastAPI/Python)

```python
# Core Pydantic Models for API

from pydantic import BaseModel, EmailStr, Field
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum

# ===== ENUMS =====

class UserRole(str, Enum):
    ADMIN = "ADMIN"
    SALES_REP = "SALES_REP"
    MARKETING_MANAGER = "MARKETING_MANAGER"
    ANALYST = "ANALYST"

class CampaignType(str, Enum):
    EMAIL = "EMAIL"
    SOCIAL = "SOCIAL"
    SMS = "SMS"
    CONTENT = "CONTENT"
    MULTI_CHANNEL = "MULTI_CHANNEL"

class CampaignStatus(str, Enum):
    DRAFT = "DRAFT"
    ACTIVE = "ACTIVE"
    PAUSED = "PAUSED"
    COMPLETED = "COMPLETED"
    CANCELLED = "CANCELLED"

class LeadStatus(str, Enum):
    NEW = "NEW"
    QUALIFIED = "QUALIFIED"
    ENGAGED = "ENGAGED"
    CONTACTED = "CONTACTED"
    CONVERTED = "CONVERTED"
    LOST = "LOST"
    NURTURING = "NURTURING"

class ContentType(str, Enum):
    BLOG_POST = "BLOG_POST"
    EMAIL = "EMAIL"
    SOCIAL_POST = "SOCIAL_POST"
    AD_COPY = "AD_COPY"
    LANDING_PAGE = "LANDING_PAGE"
    VIDEO_SCRIPT = "VIDEO_SCRIPT"

class PitchFormat(str, Enum):
    EMAIL = "EMAIL"
    CALL_SCRIPT = "CALL_SCRIPT"
    VIDEO_OUTLINE = "VIDEO_OUTLINE"
    PRESENTATION = "PRESENTATION"
    SMS = "SMS"

class InteractionType(str, Enum):
    EMAIL_OPEN = "EMAIL_OPEN"
    EMAIL_CLICK = "EMAIL_CLICK"
    LINK_CLICK = "LINK_CLICK"
    FORM_SUBMIT = "FORM_SUBMIT"
    CALL = "CALL"
    MEETING = "MEETING"
    WEBSITE_VISIT = "WEBSITE_VISIT"
    DOCUMENT_VIEW = "DOCUMENT_VIEW"
    REPLY = "REPLY"

# ===== USER MODELS =====

class UserCreate(BaseModel):
    email: EmailStr
    password: str
    full_name: str
    role: UserRole
    company_id: Optional[str] = None

class UserResponse(BaseModel):
    user_id: str
    email: str
    full_name: str
    role: UserRole
    is_active: bool
    created_at: datetime
    
    class Config:
        from_attributes = True

# ===== CAMPAIGN MODELS =====

class TargetAudience(BaseModel):
    demographics: Optional[Dict[str, Any]] = None
    interests: Optional[List[str]] = None
    segments: Optional[List[str]] = None
    geographic: Optional[List[str]] = None
    company_size: Optional[str] = None

class CampaignCreate(BaseModel):
    title: str
    description: Optional[str] = None
    campaign_type: CampaignType
    target_audience: TargetAudience
    budget: Optional[float] = None

class CampaignResponse(CampaignCreate):
    campaign_id: str
    user_id: str
    status: CampaignStatus
    created_at: datetime
    updated_at: datetime

# ===== LEAD MODELS =====

class ContactInfo(BaseModel):
    name: str
    email: str
    phone: Optional[str] = None
    title: Optional[str] = None
    linkedin_url: Optional[str] = None

class CompanyInfo(BaseModel):
    name: str
    industry: Optional[str] = None
    size: Optional[str] = None
    annual_revenue: Optional[float] = None
    location: Optional[str] = None

class ScoringFactors(BaseModel):
    engagement_score: int = Field(ge=0, le=100)
    fit_score: int = Field(ge=0, le=100)
    intent_score: int = Field(ge=0, le=100)
    timeline_score: int = Field(ge=0, le=100)

class LeadCreate(BaseModel):
    contact_info: ContactInfo
    company_info: Optional[CompanyInfo] = None
    segmentation_tags: Optional[List[str]] = None

class LeadResponse(LeadCreate):
    lead_id: str
    user_id: str
    lead_score: int
    status: LeadStatus
    created_at: datetime

# ===== CONTENT MODELS =====

class CTA(BaseModel):
    text: str
    url: str

class ContentCreate(BaseModel):
    campaign_id: str
    title: str
    content_type: ContentType
    platform: str
    body: str
    cta: Optional[CTA] = None
    ai_model_used: str

class ContentResponse(ContentCreate):
    content_id: str
    user_id: str
    version: int
    status: str
    created_at: datetime

# ===== SALES PITCH MODELS =====

class ObjectionHandler(BaseModel):
    objection: str
    response: str
    confidence: float = Field(ge=0, le=1)

class PersonalizationData(BaseModel):
    lead_name: str
    company_name: str
    lead_insights: Optional[List[str]] = None
    company_pain_points: Optional[List[str]] = None
    buyer_journey_stage: Optional[str] = None

class SalesPitchCreate(BaseModel):
    lead_id: str
    campaign_id: Optional[str] = None
    personalization_data: PersonalizationData
    pitch_format: PitchFormat
    value_propositions: List[str]
    ai_model_used: str

class SalesPitchResponse(SalesPitchCreate):
    pitch_id: str
    user_id: str
    generated_pitch_text: str
    status: str
    created_at: datetime

# ===== INTERACTION MODELS =====

class InteractionCreate(BaseModel):
    lead_id: str
    interaction_type: InteractionType
    channel: str
    content_id: Optional[str] = None
    pitch_id: Optional[str] = None
    duration_seconds: Optional[int] = None
    metadata: Optional[Dict[str, Any]] = None
    sentiment: Optional[str] = None
    notes: Optional[str] = None

class InteractionResponse(InteractionCreate):
    interaction_id: str
    timestamp: datetime
    created_at: datetime

# ===== ANALYTICS MODELS =====

class FunnelStage(BaseModel):
    count: int
    percentage: float

class FunnelStageBreakdown(BaseModel):
    awareness: Optional[FunnelStage] = None
    consideration: Optional[FunnelStage] = None
    decision: Optional[FunnelStage] = None
    converted: Optional[FunnelStage] = None

class AIRecommendation(BaseModel):
    recommendation: str
    expected_impact: str
    confidence: float = Field(ge=0, le=1)

class AnalyticsResponse(BaseModel):
    analytics_id: str
    entity_type: str
    entity_id: Optional[str] = None
    impressions: int
    clicks: int
    conversions: int
    engagement_rate: Optional[float] = None
    roi: Optional[float] = None
    funnel_stage_breakdown: Optional[FunnelStageBreakdown] = None
    ai_recommendations: Optional[List[AIRecommendation]] = None
    date_range: Dict[str, datetime]

```

---

## 5. Database Implementation Recommendations

### Option A: PostgreSQL (Relational)

**Advantages:**
- ACID compliance ensures data integrity
- Structured relationships support complex queries
- Better for transactional workloads
- SQL familiar to most teams
- Excellent for analytics queries

**Setup**:
```bash
# Docker
docker run --name marketmind-pg -e POSTGRES_PASSWORD=password -d postgres:15

# Create database
createdb marketmind

# Install driver for FastAPI
pip install psycopg2-binary sqlalchemy
```

### Option B: MongoDB (Document)

**Advantages:**
- Flexible schema for rapidly evolving features
- Natural nested data representation (lead + interactions + insights)
- Better for real-time personalization
- Scales horizontally easily
- Good for storing AI-generated content

**Setup**:
```bash
# Docker
docker run --name marketmind-mongo -d mongo:7.0

# Install driver for FastAPI
pip install pymongo motor
```

### Option C: Hybrid Approach (Recommended)

- **PostgreSQL**: Core relational data (users, campaigns, leads)
- **MongoDB**: AI-generated content, interactions, analytics
- **Redis**: Caching, real-time metrics, session management

---

## 6. Implementation Checklist

- [ ] Set up database (PostgreSQL/MongoDB/Hybrid)
- [ ] Create migration scripts for all tables
- [ ] Implement authentication & authorization (JWT)
- [ ] Build CRUD endpoints for each entity
- [ ] Set up data validation (Pydantic models)
- [ ] Implement database indexing for performance
- [ ] Create AI model integration layer
- [ ] Add caching layer (Redis)
- [ ] Set up logging and monitoring
- [ ] Implement rate limiting for APIs
- [ ] Create seed data for testing
- [ ] Set up backup & disaster recovery
- [ ] Document API endpoints
- [ ] Create database schema visualization tool
- [ ] Set up automated testing

---

## 7. API Endpoint Overview

```
# Authentication
POST   /auth/register
POST   /auth/login
POST   /auth/refresh
POST   /auth/logout

# Users
GET    /api/users/{user_id}
PUT    /api/users/{user_id}
DELETE /api/users/{user_id}

# Campaigns
GET    /api/campaigns
POST   /api/campaigns
GET    /api/campaigns/{campaign_id}
PUT    /api/campaigns/{campaign_id}
DELETE /api/campaigns/{campaign_id}
GET    /api/campaigns/{campaign_id}/analytics

# Leads
GET    /api/leads
POST   /api/leads
GET    /api/leads/{lead_id}
PUT    /api/leads/{lead_id}
GET    /api/leads/{lead_id}/interactions
GET    /api/leads/{lead_id}/pitches
POST   /api/leads/{lead_id}/score  # Trigger AI scoring

# Content
GET    /api/content
POST   /api/content  # Trigger AI generation
GET    /api/content/{content_id}
PUT    /api/content/{content_id}
DELETE /api/content/{content_id}

# Sales Pitches
GET    /api/pitches
POST   /api/pitches  # Trigger AI pitch generation
GET    /api/pitches/{pitch_id}
PUT    /api/pitches/{pitch_id}

# Interactions
GET    /api/interactions
POST   /api/interactions  # Log interaction
GET    /api/interactions/lead/{lead_id}

# Analytics
GET    /api/analytics/campaign/{campaign_id}
GET    /api/analytics/lead/{lead_id}
GET    /api/analytics/content/{content_id}
GET    /api/analytics/dashboard  # Company-wide metrics

# AI Operations
POST   /api/ai/generate-campaign
POST   /api/ai/generate-content
POST   /api/ai/generate-pitch
POST   /api/ai/score-leads
POST   /api/ai/get-insights/{entity_type}/{entity_id}
```

---

## 8. Performance Considerations

1. **Indexing Strategy**
   - Always index foreign keys
   - Index frequently queried fields (status, created_at, lead_score)
   - Create composite indexes for common query patterns

2. **Caching**
   - Cache user preferences (Redis)
   - Cache analytics calculations (24-hour TTL)
   - Cache AI-generated content versions

3. **Query Optimization**
   - Use pagination for large result sets (default: 20, max: 100)
   - Eager load relationships where needed (avoid N+1 queries)
   - Denormalize heavily-accessed metrics

4. **Scaling**
   - Separate read replicas for analytics queries
   - Partition leads by company_id for multi-tenancy
   - Archive old interactions (>12 months)

---

## 9. Security Considerations

1. **Data Protection**
   - Hash passwords with bcrypt or argon2
   - Encrypt sensitive fields (API keys, phone numbers)
   - Use HTTPS/TLS for all connections

2. **Access Control**
   - Implement role-based access control (RBAC)
   - Users can only access their own data
   - Admins can view company-wide analytics

3. **Audit Logging**
   - Log all data modifications
   - Track who accessed sensitive data
   - Maintain audit trail for compliance

---

**End of Document**
