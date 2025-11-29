# SPEC.md — Your Product Specification

Last updated: [DATE]
Owner: [YOUR NAME]

---

## 1. Core Promise

**One-line value proposition:**
> "[TARGET USER] uses [YOUR PRODUCT] to [ACHIEVE OUTCOME] so they [ULTIMATE BENEFIT]."

**Problem this solves (3–5 bullet points):**
- [Problem 1: What pain point does this address?]
- [Problem 2: What frustration are users experiencing?]
- [Problem 3: What's broken in the current solution?]
- [Problem 4: Optional - another key problem]
- [Problem 5: Optional - another key problem]

**Why this is worth paying for (2–3 bullets):**
- [Value 1: Time/money saved or gained]
- [Value 2: Competitive advantage or unique benefit]
- [Value 3: Optional - emotional or strategic value]

**Success for this MVP (concrete, 2–3 bullets):**
- [Metric 1: Specific, measurable outcome - e.g., "10 paying customers in 30 days"]
- [Metric 2: Usage or engagement goal - e.g., "Users completing signup → first action in <5 minutes"]
- [Metric 3: Optional - validation or feedback goal]

---

## 2. Scope: In vs Out

### 2.1 In Scope (MVP must-have)

**Feature 1: [FEATURE NAME]**
- **Outcome:** [What user achieves with this feature]
- **User flow:** [Step 1] → [Step 2] → [Step 3] → [Result]

**Feature 2: [FEATURE NAME]**
- **Outcome:** [What user achieves with this feature]
- **User flow:** [Step 1] → [Step 2] → [Step 3] → [Result]

**Feature 3: [FEATURE NAME]**
- **Outcome:** [What user achieves with this feature]
- **User flow:** [Step 1] → [Step 2] → [Step 3] → [Result]

**If time allows (nice-to-have, only if everything else is done):**
- [Nice-to-have feature 1]
- [Nice-to-have feature 2]

### 2.2 Out of Scope (explicitly NOT in v1)
- [What you're NOT building - be specific to prevent scope creep]
- [Feature that can wait until v2]
- [Integration or complexity that isn't essential]
- [Platform or use case you're excluding]

---

## 3. Target Users

**Primary user persona:**
- **Who:** [Describe your ideal user - role, background, tech savviness]
- **Situation:** [When/where they encounter the problem - specific context]
- **Main job-to-be-done:** 
  - "When [SITUATION], they want to [DESIRED OUTCOME], so they can [ULTIMATE BENEFIT]."

**Constraints / assumptions:**
- [Platform preference - e.g., "Desktop-first, mobile later"]
- [Language/region - e.g., "English UI, US market"]
- [Technical level - e.g., "Comfortable with basic SaaS tools"]
- [Budget/willingness to pay - e.g., "$10-50/month range"]

---

## 4. Single Happy Path

This is the ONE critical user journey that must work perfectly:

1. User [discovers product through X channel]
2. User [first action - e.g., lands on homepage, sees value prop]
3. User [signup/onboarding action]
4. User [completes core action that delivers value]
5. User [experiences "aha moment" - realizes value]
6. User [converts to paid/committed user]

**Why this path?** [Brief explanation of why this specific journey is the priority]

---

## 5. Functional Requirements (What it must do)

### 5.1 Auth & Accounts
- **Auth method:** [e.g., "Email/password" or "Google OAuth" or "Magic link"]
- **Required fields:** [What info you need from users]
- **Account features:** [e.g., "Profile editing, password reset"]
- **Limitations:** [e.g., "No social features, no team accounts in v1"]

### 5.2 Core Feature(s)

**Feature: [FEATURE NAME]**
- **Goal:** [What user accomplishes]
- **Inputs:** [What user provides - forms, uploads, selections]
- **Processing:** [What happens behind the scenes]
- **Outputs:** [What user gets - results, notifications, downloads]
- **Edge cases:** [Error states, empty states, limits to handle]

**Feature: [FEATURE NAME]**
- **Goal:** [What user accomplishes]
- **Inputs:** [What user provides]
- **Processing:** [What happens behind the scenes]
- **Outputs:** [What user gets]
- **Edge cases:** [Error states, empty states, limits to handle]

### 5.3 Data & State
- **What data do we store?** [List key database entities]
- **Data relationships:** [How entities connect - e.g., "Users have many Projects"]
- **Required fields vs optional:** [What's mandatory for the feature to work]
- **Data validation:** [Rules - e.g., "Email must be valid", "File size <10MB"]

### 5.4 Integrations (if any)
- **External service 1:** [e.g., "Stripe for payments"]
  - Purpose: [Why you need it]
  - Data flow: [What data goes where]
- **External service 2:** [e.g., "SendGrid for emails"]
  - Purpose: [Why you need it]
  - Data flow: [What data goes where]

---

## 6. UI/UX Requirements

### 6.1 Key Screens/Views
1. **[Screen name - e.g., "Landing page"]**
   - Purpose: [What user learns/does here]
   - Key elements: [Hero section, CTA, social proof, etc.]

2. **[Screen name - e.g., "Dashboard"]**
   - Purpose: [What user learns/does here]
   - Key elements: [Main nav, data view, action buttons, etc.]

3. **[Screen name - e.g., "Feature workspace"]**
   - Purpose: [What user learns/does here]
   - Key elements: [Input area, results display, controls, etc.]

### 6.2 Design Priorities
- **Visual style:** [e.g., "Clean, minimal, professional" or "Bold, colorful, playful"]
- **Key UX principles:** [e.g., "Zero to value in <2 minutes", "Mobile-responsive", "Accessible"]
- **Design assets needed:** [e.g., "Logo, color palette, 3-5 stock photos"]

---

## 7. Technical Approach

### 7.1 Stack (recommended for AI-assisted development)
- **Frontend:** [e.g., "React with Vite" or "Next.js"]
- **Backend:** [e.g., "Node.js + Express" or "Next.js API routes"]
- **Database:** [e.g., "PostgreSQL" or "Firebase" or "Supabase"]
- **Hosting:** [e.g., "Vercel" or "Railway" or "Fly.io"]
- **Auth:** [e.g., "Supabase Auth" or "Clerk" or "NextAuth"]

### 7.2 Key Technical Decisions
- **Decision 1:** [e.g., "Using server-side rendering for SEO"]
  - Why: [Reasoning]
- **Decision 2:** [e.g., "File uploads go to AWS S3"]
  - Why: [Reasoning]

### 7.3 Development Phases
**Phase 1: Core foundation (Days 1-2)**
- [ ] Set up project structure
- [ ] Configure database schema
- [ ] Implement basic auth
- [ ] Create main layout/navigation

**Phase 2: Core features (Days 3-5)**
- [ ] Build Feature 1: [Name]
- [ ] Build Feature 2: [Name]
- [ ] Build Feature 3: [Name]

**Phase 3: Polish & deploy (Days 6-7)**
- [ ] Error handling & edge cases
- [ ] Responsive design fixes
- [ ] Deploy to production
- [ ] Set up analytics

---

## 8. Success Metrics & Validation

**How we'll know this MVP works:**
- **Metric