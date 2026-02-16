# TuitionPlanner - Scholarship Matching API
## Take-Home Technical Assessment

**Time Limit:** 3-4 hours maximum (we value your time!)

**What You'll Build:** A scholarship matching API that helps students find relevant funding opportunities based on their profile.

---

## 🎯 Assignment Overview

Build a TypeScript API with three core features:
1. **Database Design** - Schema for students and scholarships
2. **Matching Logic** - Algorithm to match students with eligible scholarships
3. **Personalized Explanations** - Generate "why this matches you" text

---

## 📋 Requirements

### 1. Database Design (30-45 minutes)

Design a PostgreSQL database schema for:
- **Students** - Academic info, demographics, financial data
- **Scholarships** - Award details, eligibility criteria

**Deliverable:** 
- Prisma schema file (`schema.prisma`) OR
- SQL schema file (`schema.sql`)

**What we're evaluating:**
- Appropriate data types and constraints
- Proper indexing for common queries
- Normalization and relationships
- Clear field names and documentation

### 2. API Implementation (2-2.5 hours)

**Tech Stack:**
- Language: **TypeScript** (or JavaScript if more comfortable)
- Framework: **Express** or **NestJS** (your choice)
- Database: **PostgreSQL** (or SQLite for simplicity)

**Required Endpoints:**

#### `POST /api/students`
Create a new student profile

**Request Body:**
```json
{
  "name": "Maria Garcia",
  "email": "maria@email.com",
  "gpa": 3.6,
  "major": "Computer Science",
  "enrollment_status": "high_school_senior",
  "household_income": 42000,
  "first_generation": true,
  "state": "CA"
}
```

**Response:**
```json
{
  "id": "stu_001",
  "name": "Maria Garcia",
  "email": "maria@email.com",
  "created_at": "2025-01-06T10:00:00Z"
}
```

#### `GET /api/scholarships`
List all available scholarships

**Response:**
```json
{
  "scholarships": [
    {
      "id": "sch_001",
      "name": "First Generation College Student Award",
      "amount": 5000,
      "deadline": "2025-03-15",
      "provider": "National Education Foundation"
    }
  ],
  "total": 12
}
```

#### `GET /api/students/:id/matches`
Get matched scholarships for a student

**Response:**
```json
{
  "student_id": "stu_001",
  "student_name": "Maria Garcia",
  "total_matches": 4,
  "total_potential_aid": 21500,
  "matches": [
    {
      "scholarship": {
        "id": "sch_001",
        "name": "First Generation College Student Award",
        "amount": 5000,
        "provider": "National Education Foundation",
        "deadline": "2025-03-15",
        "url": "https://example.org/first-gen-award"
      },
      "match_reasons": [
        "GPA requirement met (3.6 >= 2.5)",
        "First-generation student status",
        "Financial need demonstrated"
      ],
      "explanation": "The First Generation College Student Award is an excellent match for you. Your 3.6 GPA exceeds the 2.5 minimum requirement. As a first-generation college student with demonstrated financial need, you embody this scholarship's mission. This $5,000 award from National Education Foundation could significantly support your educational goals."
    }
  ]
}
```

**Matching Logic:**

A student matches a scholarship if they meet ALL eligibility criteria:
- ✅ **GPA:** Student's GPA >= scholarship's minimum GPA
- ✅ **Enrollment Status:** Student's status in scholarship's allowed list
- ✅ **Citizenship:** Student's status in scholarship's allowed list
- ✅ **Major:** Student's major in scholarship's fields (if specified)
- ✅ **Special Requirements:** first_generation, financial_need, etc. (if specified)

See `MATCHING-GUIDE.md` for detailed test cases and expected results.

### 3. AI Integration (30-45 minutes)

For the **top matching scholarship**, generate a personalized explanation of why it's a good fit.

**🎯 You have TWO options - BOTH are equally acceptable:**

#### Option A: Mock AI Service (If you want to avoid using Real AI API)
Use template-based logic to generate explanations. No external APIs required.

**Pros:**
- ✅ Zero setup time
- ✅ No costs or API keys needed
- ✅ Faster to implement
- ✅ Deterministic and testable

See `MOCK-AI-GUIDE.md` for detailed implementation guidance.

#### Option B: Real AI API (if you're comfortable using this)
Integrate OpenAI, Anthropic, or HuggingFace API for AI-generated explanations.

**Pros:**
- ✅ Demonstrates real API integration skills
- ✅ More dynamic outputs

**Cons:**
- ⚠️ Requires API key setup (~15-30 min)
- ⚠️ May cost $0.10-0.50
- ⚠️ Additional complexity

See `API-KEY-SETUP.md` for setup instructions.

---

### AI Options Comparison

| Aspect | Option A: Mock Logic | Option B: Real API |
|--------|---------------------|-------------------|
| **Setup Time** | 0 minutes | 15-30 minutes |
| **Cost** | $0 | $0.10-0.50 |
| **External Dependencies** | None | API account required |
| **What It Tests** | Logic, personalization, code quality | Same + API integration |
| **Evaluation Weight** | 100% | 100% (same scoring) |
| **Recommended For** | Everyone | Those with extra time |

**Important:** We evaluate both options using identical criteria. Choosing the mock option will NOT hurt your evaluation.

**Our recommendation:** Pick any option you are comfortable with, we wanted to provide you the flexibility. 

---

## 📦 What's Included in This Package

- **README.md** - This file (main instructions)
- **scholarships.json** - 12 diverse scholarship opportunities with detailed eligibility
- **students-sample.json** - 5 test student profiles for verification
- **MATCHING-GUIDE.md** - Expected matching results to verify your logic
- **MOCK-AI-GUIDE.md** - Detailed guide for implementing mock AI service
- **API-KEY-SETUP.md** - Optional guide for real AI API integration if you choose option B
- **.env.example** - Environment variable template
- **FAQ.md** - Common questions answered

---

## 📤 Submission Requirements

**Create a GitHub repository with:**

### Required Files:
1. **Source code** - All implementation files
2. **Database schema** - Prisma schema OR SQL file
3. **README.md** - Must include:
   - Setup instructions (how to run your project)
   - Design decisions (why you chose certain approaches)
   - Time breakdown (roughly how long each section took)
   - Which AI option you chose (Mock or Real API)
   - Assumptions made
   - Known limitations or future improvements
4. **.env.example** - Show required environment variables (no actual secrets!)
5. **.gitignore** - Don't commit node_modules, .env, etc.
6. **package.json** - With all dependencies

### Optional but Valued:
- Tests (unit tests for matching logic)
- Clean git commit history

---

## 🎯 Evaluation Criteria

| Criteria | Weight | What We're Looking For |
|----------|--------|------------------------|
| **Database Design** | 25% | Normalization, appropriate data types, indexes, relationships |
| **Code Quality** | 25% | Organization, readability, TypeScript usage, error handling |
| **Matching Logic** | 25% | Correctness, efficiency, edge case handling |
| **AI Integration** | 15% | Personalization quality, code organization (same for both options) |
| **Documentation** | 10% | Clear README, setup instructions, code comments |

### Bonus Points:
- Unit tests for matching logic
- Comprehensive error handling
- Clean git commit history with meaningful messages
- Thoughtful code comments
- API documentation

---

## ❓ Frequently Asked Questions

**Q: Will choosing the mock AI option hurt my chances?**
A: Absolutely not. Both options are evaluated identically on the same rubric. We're assessing your ability to generate personalized content and write clean code, not API navigation skills.

**Q: Can I spend more than 4 hours?**
A: Please don't! We'd rather see a well-implemented subset than a rushed full solution. Document what you would add with more time.

**Q: What if I get stuck?**
A: Document your approach and explain what you tried. Partial solutions with good explanations are valuable. You can also note questions in your README.

**Q: Can I use ChatGPT/Claude for help?**
A: Yes, absolutely but the code should reflect your understanding. We may ask you to explain your design decisions in a follow-up conversation.

**Q: Should I deploy this?**
A: No need. Local development is perfectly fine.

**Q: What if the real API fails during evaluation?**
A: We'll evaluate based on your code quality and approach. Include error handling and document any issues in your README.

**Q: Can I implement both Mock and Real API?**
A: Sure! That's impressive but not required. If you do, make it easy to switch between them (e.g., environment variable).

**Q: Which framework should I use - Express or NestJS?**
A: Your choice! Use what you're comfortable with. Express is simpler, NestJS is more structured.

**Q: Do I need to implement authentication?**
A: No, skip authentication for this assignment. Focus on the core features.


---

## 📞 Questions?
Refer FAQ.md first.

If anything is still unclear, please email: krupkarekara@spend-match.com

**Submit to:** krupakarekar@spend-match.com

---

## 🎉 Final Tips

1. **Read MATCHING-GUIDE.md carefully** - It has expected results for verification
2. **Commit frequently** - Show your development process
3. **Test edge cases** - What if GPA is null? What if no scholarships match?
4. **Document assumptions** - If something is unclear, explain your interpretation
5. **Focus on code quality** - We value readable, maintainable code over complex features

We're excited to see your solution! Good luck! 🚀

---

