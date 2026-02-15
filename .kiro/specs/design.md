# Freelance Dev Assistant - Design Document

## Overview

A mobile-first AI assistant built with Flutter (frontend), Serverpod (backend), and MySQL (database), deployed on AWS. The app helps new freelance developers communicate professionally, price projects confidently, generate business documents, and handle tricky client situations.

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Frontend | Flutter | Cross-platform (iOS, Android, Web) from single codebase |
| Backend | Serverpod | Dart-native backend framework, seamless Flutter integration |
| Database | MySQL | Reliable, well-supported by Serverpod out of the box |
| AI Engine | AWS Bedrock (Claude) | Managed AI service, no model hosting needed |
| Hosting | AWS EC2 / ECS | Serverpod deployment |
| Storage | AWS S3 | PDF document storage and exports |
| Auth | AWS Cognito | User authentication and management |
| CDN | AWS CloudFront | Fast content delivery for static assets |

---

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Flutter App                        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │
│  │  Chat UI  │ │ Pricing  │ │  Doc Gen  │ │Advisor │ │
│  └─────┬────┘ └─────┬────┘ └─────┬────┘ └───┬────┘ │
│        └─────────────┴───────────┴───────────┘      │
│                       │                              │
│              Serverpod Client SDK                    │
└───────────────────────┬─────────────────────────────┘
                        │ (WebSocket + REST)
┌───────────────────────┴─────────────────────────────┐
│                  Serverpod Backend                    │
│  ┌──────────────────────────────────────────────┐   │
│  │              API Endpoints                     │   │
│  │  /chat  /pricing  /documents  /situations     │   │
│  └──────────────────┬───────────────────────────┘   │
│                     │                                │
│  ┌─────────────┐  ┌┴────────────┐  ┌────────────┐  │
│  │ AI Service   │  │ Doc Service  │  │ User Svc   │  │
│  │ (Bedrock)    │  │ (PDF Gen)    │  │ (Auth)     │  │
│  └──────┬──────┘  └──────┬──────┘  └─────┬──────┘  │
│         │                │                │          │
└─────────┼────────────────┼────────────────┼─────────┘
          │                │                │
   ┌──────┴──────┐  ┌─────┴─────┐  ┌──────┴──────┐
   │ AWS Bedrock  │  │  AWS S3    │  │ AWS Cognito  │
   │ (Claude AI)  │  │ (Storage)  │  │ (Auth)       │
   └─────────────┘  └───────────┘  └──────────────┘
                                          │
                                   ┌──────┴──────┐
                                   │   MySQL DB   │
                                   │  (RDS/Local) │
                                   └─────────────┘
```

---

## Database Schema

### Users Table
```sql
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  cognito_id VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  skill_level ENUM('beginner', 'intermediate', 'experienced') DEFAULT 'beginner',
  region VARCHAR(50),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Conversations Table
```sql
CREATE TABLE conversations (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  type ENUM('communication', 'pricing', 'situation', 'document') NOT NULL,
  title VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Messages Table
```sql
CREATE TABLE messages (
  id INT PRIMARY KEY AUTO_INCREMENT,
  conversation_id INT NOT NULL,
  role ENUM('user', 'assistant') NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (conversation_id) REFERENCES conversations(id)
);
```

### Documents Table
```sql
CREATE TABLE documents (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  type ENUM('proposal', 'contract', 'invoice', 'report') NOT NULL,
  title VARCHAR(255) NOT NULL,
  content JSON NOT NULL,
  s3_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Pricing History Table
```sql
CREATE TABLE pricing_history (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  project_description TEXT NOT NULL,
  suggested_min DECIMAL(10,2),
  suggested_max DECIMAL(10,2),
  currency VARCHAR(3) DEFAULT 'INR',
  accepted_price DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

## Core Feature Design

### 1. AI Communication Assistant

**Flow:**
1. User selects communication type (proposal, response, difficult conversation)
2. User describes the situation in natural language
3. Backend sends context + system prompt to AWS Bedrock
4. AI generates professional response with explanation
5. User can edit, copy, or regenerate

**System Prompt Strategy:**
- Role: "You are a professional freelance business communication coach"
- Context: User's skill level, conversation history, situation type
- Output format: Professional message + brief explanation of why it works
- Tone: Warm but professional, never robotic

**Serverpod Endpoint:**
```dart
class ChatEndpoint extends Endpoint {
  Future<ChatResponse> generateMessage(
    Session session,
    String situationType,
    String userInput,
    String? conversationContext,
  ) async {
    // 1. Build prompt with context
    // 2. Call AWS Bedrock via AI Service
    // 3. Store in messages table
    // 4. Return response with explanation
  }
}
```

### 2. Smart Pricing Calculator

**Flow:**
1. User describes project requirements
2. App asks clarifying questions (skill level, tech stack, timeline)
3. AI analyzes complexity considering all factors
4. Returns price range with detailed breakdown
5. Stores in pricing history for future reference

**Pricing Factors Model:**
```dart
class PricingInput {
  String projectDescription;
  String techStack;
  String skillLevel;       // beginner, intermediate, experienced
  String clientType;       // startup, small_business, enterprise
  String region;           // for market rate context
  int? estimatedHours;
}

class PricingOutput {
  double minFixed;
  double maxFixed;
  double hourlyMin;
  double hourlyMax;
  int estimatedHours;
  String currency;
  String reasoning;        // WHY this price makes sense
  String negotiationTip;   // how to present this to client
}
```

### 3. Document Generator

**Flow:**
1. User selects document type (proposal, contract, invoice)
2. App collects required fields via guided form
3. AI generates document content
4. User previews and customizes
5. Export as PDF (stored in S3)

**Document Templates:**
- Each type has a structured JSON schema
- AI fills in content based on user input
- PDF generation using a Dart PDF library (e.g., `pdf` package)
- Stored in S3 with signed URLs for access

### 4. Situation Advisor

**Flow:**
1. User describes situation in plain language
2. AI categorizes the situation (scope creep, payment, conflict, etc.)
3. Returns 2-3 response options with pros/cons
4. User picks preferred approach
5. AI can then draft the actual message if needed

---

## AWS Services Breakdown

| Service | Purpose | Estimated Cost (MVP) |
|---------|---------|---------------------|
| EC2 (t3.small) | Serverpod hosting | ~$15/month |
| RDS (db.t3.micro) | MySQL database | ~$15/month |
| S3 | Document storage | ~$1/month |
| Bedrock (Claude) | AI responses | Pay per token |
| Cognito | Authentication | Free tier (50k users) |
| CloudFront | CDN | Free tier covers MVP |

**Total MVP cost: ~$30-50/month + AI token costs**

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/chat/generate` | POST | Generate professional message |
| `/chat/history` | GET | Get conversation history |
| `/pricing/calculate` | POST | Get pricing recommendation |
| `/pricing/history` | GET | Get past pricing queries |
| `/documents/generate` | POST | Generate document |
| `/documents/list` | GET | List user's documents |
| `/documents/export` | POST | Export as PDF to S3 |
| `/situations/advise` | POST | Get situation advice |
| `/auth/profile` | GET/PUT | User profile management |

---

## Flutter App Structure

```
lib/
├── main.dart
├── app.dart
├── config/
│   └── theme.dart
├── features/
│   ├── auth/
│   │   ├── screens/
│   │   └── providers/
│   ├── chat/
│   │   ├── screens/
│   │   │   └── chat_screen.dart
│   │   ├── widgets/
│   │   │   ├── message_bubble.dart
│   │   │   └── suggestion_chips.dart
│   │   └── providers/
│   │       └── chat_provider.dart
│   ├── pricing/
│   │   ├── screens/
│   │   │   └── pricing_screen.dart
│   │   ├── widgets/
│   │   │   └── price_breakdown.dart
│   │   └── providers/
│   │       └── pricing_provider.dart
│   ├── documents/
│   │   ├── screens/
│   │   │   ├── document_list_screen.dart
│   │   │   └── document_preview_screen.dart
│   │   └── providers/
│   │       └── document_provider.dart
│   └── advisor/
│       ├── screens/
│       │   └── advisor_screen.dart
│       └── providers/
│           └── advisor_provider.dart
├── shared/
│   ├── widgets/
│   └── models/
└── services/
    └── serverpod_client.dart
```

---

## Security Considerations

- All API calls authenticated via Cognito JWT tokens
- Serverpod endpoints validate session before processing
- Client data encrypted at rest (RDS encryption)
- S3 documents accessible only via signed URLs
- No client PII stored in AI prompts beyond current session
- Rate limiting on AI endpoints to prevent abuse

---

## MVP Scope (Hackathon Build)

**What to build for demo:**
1. Simple auth (email/password via Cognito)
2. Chat-based UI for all 4 features (single conversational interface)
3. AI communication generation (proposals + difficult conversations)
4. Pricing calculator with breakdown
5. Basic proposal document generation
6. Clean, professional UI

**What to skip for hackathon:**
- PDF export (show preview only)
- Full contract/invoice generation
- Conversation history persistence
- Resource library
- Payment tracking

**Demo script:**
1. "I just got a client who wants an e-commerce site" → Generate proposal
2. "What should I charge?" → Pricing breakdown
3. "Client wants extra features" → Scope creep response
4. Show the generated proposal document
