# Frequently Asked Questions

## General Questions

### Q: How much time should I spend on this?
**A:** Maximum 4 hours. We value your time and would rather see a well-implemented subset than a rushed full solution. If you hit 4 hours, submit what you have and document what you'd add next.

### Q: Can I spend more than 4 hours if I want to?
**A:** We discourage it. This assessment is designed to be completable in 3-4 hours. Spending significantly more time doesn't necessarily improve your evaluation and may indicate over-engineering.

### Q: What if I don't finish everything?
**A:** That's okay! Submit what you have with a clear README explaining:
- What you completed
- What's pending
- How you would approach the remaining work
- Any blockers you encountered

Partial solutions with good documentation are valuable.

---

## AI Integration Questions

### Q: Will choosing the Mock AI option hurt my chances?
**A:** Absolutely not. Both Mock and Real API options are evaluated using identical criteria. We're assessing:
- Your ability to generate personalized content
- Code organization and quality  
- Understanding of what makes a good explanation

We're NOT primarily testing your ability to integrate external APIs.

### Q: Can I implement both Mock and Real AI?
**A:** Sure! That's impressive but not required. If you do:
- Make it easy to switch via environment variable
- Document how to use each option
- Don't sacrifice code quality for completeness

### Q: The AI API is giving me errors, what should I do?
**A:** 
1. Include error handling in your code
2. Document the issue in your README
3. Consider falling back to mock service
4. We'll evaluate based on your approach, not whether the API worked perfectly

### Q: Which AI provider should I choose (if going with option B)?
**A:**
- **Easiest:** HuggingFace (free, no credit card)
- **Best quality:** OpenAI (requires $5 credit)
- **Alternative:** Anthropic Claude

Or just use the Mock service - equally valid!

---

## Technical Questions

### Q: Should I use Express or NestJS?
**A:** Your choice! 

Choose what you're comfortable with or want to demonstrate.

### Q: Can I use JavaScript instead of TypeScript?
**A:** Yes, sure can, if you're more comfortable with that.


### Q: Which database should I use?
**A:** Your choice:
- **PostgreSQL:** Production-ready, full-featured
- **SQLite:** Simpler setup, good for testing
- **In-memory:** Fastest for demo, data doesn't persist

Document your choice and reasoning.

### Q: Do I need to implement authentication?
**A:** No, skip authentication. Focus on core features:
- Database design
- Matching logic
- AI integration

### Q: Should I deploy this?
**A:** No need. Local development is perfectly fine. We'll run it locally to evaluate.

### Q: Can I use an ORM like Prisma?
**A:** Yes! Prisma is great and we recommend it for TypeScript projects. Other options:
- TypeORM
- Sequelize
- Raw SQL queries

Choose whatever you're comfortable with.

---

## Matching Logic Questions

### Q: What if a scholarship field is empty/null?
**A:** Handle gracefully:
- Empty `fields_of_study[]` = open to all majors (don't filter)
- `null` or `undefined` = optional requirement (don't filter)
- Only filter when specific values are provided

### Q: Should GPA comparison be >= or >?
**A:** Use `>=` (greater than or equal). If a scholarship requires 3.0 GPA, a student with exactly 3.0 should match.

### Q: How do I determine "financial need"?
**A:** Use a simple rule:
- `household_income < $50,000` = financial need
- Or use the `financial_need` boolean directly from student data

Document your approach in README.

### Q: Is "Nursing" a STEM major?
**A:** This is ambiguous! Either interpretation is fine:
- **Yes:** Healthcare/science-based
- **No:** Technically not traditional STEM

Document your decision and reasoning.

### Q: What if citizenship is an array like ["US Citizen", "Permanent Resident"]?
**A:** This means ANY of these values qualifies. Check if student's status is IN the array:
```typescript
scholarship.eligibility.citizenship.includes(student.citizenship_status)
```

---

## Submission Questions

### Q: Should my repository be public or private?
**A:** Either works:
- **Public:** Just send us the link
- **Private:** Invite us as collaborators (GitHub username: @krupakarekar)

### Q: What should I name my repository?
**A:** Something clear and professional:

- ✅ `tuitionplanner-takehome-[yourname]`
- ❌ `test123`
- ❌ `my-project`

### Q: How should I structure my commits?
**A:** Make meaningful commits as you work:
- ✅ `feat: add student creation endpoint`
- ✅ `fix: handle null GPA values`
- ✅ `docs: update README with setup instructions`
- ❌ `asdf`
- ❌ `fixed stuff`
- ❌ One massive commit at the end

### Q: Can I use ChatGPT or Claude for help?
**A:** Absolutely, yes, in fact, we'd encourage you do, but:
- The code should reflect YOUR understanding
- Don't just copy-paste without comprehension
- We may ask you to explain your decisions
- Document where you got help (if significant)

Tools are okay, but the implementation should be yours.

### Q: What if I find a bug after submitting?
**A:** 
- Minor bug: Note it in a follow-up email if needed
- Major bug: You can push a fix and notify us, but we'll primarily evaluate the initial submission
- Better: Test thoroughly before submitting!

---

## Evaluation Questions

### Q: What are you mainly looking for?
**A:** In order of importance:
1. **Correct matching logic** (25%)
2. **Code quality and organization** (25%)
3. **Database design** (25%)
4. **AI integration** (15%)
5. **Documentation** (10%)

### Q: Do I need tests?
**A:** Not required, but valued:
- Basic matching logic tests = good
- Full test coverage = great but not expected in 4 hours
- No tests = okay if other areas are strong

### Q: Will you run my code?
**A:** Yes! We'll:
1. Clone your repository
2. Follow your setup instructions
3. Run the application
4. Test with sample data
5. Review code quality

Make sure setup instructions are clear!


### Q: What would be most inpressive?
**A:**
- Clean, readable code
- Thoughtful README with reasoning
- Good error handling
- Handles edge cases
- Clear git history
- Tests (even a few)


---

## Scope Questions

### Q: Should I implement pagination?
**A:** Not required. With 12 scholarships, pagination isn't necessary. Focus on core features.

### Q: Should I add filtering/sorting to scholarship list?
**A:** Not required, but nice bonus if time permits. Basic list endpoint is fine.

### Q: What about rate limiting?
**A:** Not required for this assessment.

### Q: Should I add logging?
**A:** Basic console.log for debugging is fine. Fancy logging framework not needed.

### Q: What about input validation?
**A:** Basic validation is good:
- Check required fields exist
- Validate data types
- Return proper error messages
- Libraries like Zod are great but not required

---

## After Submission

### Q: When will I hear back?
**A:** We aim to review within 3-5 business days. We'll email you with next steps.

### Q: What happens next?
**A:** If your submission looks good:
1. Technical discussion about your implementation
2. Team fit conversation
3. Decision and offer (if it's a match!)

### Q: Can I ask questions after submitting?
**A:** Absolutely! Email krupakarekar@spend-match.com with any questions or clarifications.

### Q: Should I continue improving my submission after sending it?
**A:** We'll evaluate based on the submission time, but feel free to improve it for your portfolio!

---

## Final Tip

> "Perfect is the enemy of good. We'd rather see working code with a few rough edges than over-engineered complexity that's 90% done."

Focus on:
1. ✅ Core features work
2. ✅ Code is clean and readable  
3. ✅ README is clear
4. ✅ Submitted on time

Good luck! 🚀

---

**Still have questions?** Email: krupakarekar@spend-match.com
