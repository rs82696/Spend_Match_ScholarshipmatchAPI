# Mock AI Service Implementation Guide

**This guide is for Option A: Mock AI Service**

If you chose Option B (Real AI API), see `API-KEY-SETUP.md` instead.

---

## Overview

Instead of calling an external AI API, you'll implement a function that generates personalized scholarship explanations using template-based logic and string manipulation.

**What we're testing:**
- Can you generate personalized natural language from structured data?
- Do you understand what makes a good explanation?
- Is your code clean and maintainable?
- Can you think like an AI prompt engineer (even without the API)?

---

## Requirements

Your explanation function should:

1. ✅ **Be 2-4 sentences long**
2. ✅ **Reference specific student attributes:**
   - GPA and how it compares to the requirement
   - Major/field of study match (if relevant)
   - Demographics (gender, ethnicity, first-generation status)
   - Financial situation (if relevant to scholarship)
   - Special qualifications (community service, military affiliation, etc.)
3. ✅ **Include scholarship details:**
   - Scholarship name
   - Award amount (formatted with $)
   - Provider name
   - Why it's a good fit
4. ✅ **Be encouraging and actionable**
5. ✅ **Feel natural and personalized** (not robotic)

---

## Example Outputs

### ✅ Good Example 1
**Student:** Maria (3.6 GPA, Computer Science, Female, Hispanic, First-Gen, Financial Need)
**Scholarship:** Women in STEM Excellence Scholarship

> "The Women in STEM Excellence Scholarship is an excellent match for you. Your 3.6 GPA in Computer Science exceeds the 3.2 minimum requirement and demonstrates strong academic performance in a qualifying STEM field. As a female student pursuing CS, you align perfectly with the scholarship's mission to empower women in technology. This $10,000 award from TechForward Alliance could significantly support your educational goals."

**Why this is good:**
- References specific GPA (3.6) and requirement (3.2)
- Mentions major (Computer Science) and field (STEM)
- Notes gender relevance
- Includes amount ($10,000) and provider
- Encouraging tone

---

### ✅ Good Example 2
**Student:** Tyler (2.8 GPA, Business, Rural, First-Gen, Financial Need)
**Scholarship:** Rural Students Success Fund

> "The Rural Students Success Fund is a great opportunity for you. Growing up in a rural community and being the first in your family to attend college, you exemplify what this scholarship aims to support. Your 2.8 GPA meets the 2.5 requirement, and with demonstrated financial need, this $3,500 award from Heartland Education Trust could help bridge the funding gap for your college education."

**Why this is good:**
- Emphasizes rural background and first-gen status
- Connects student's story to scholarship mission
- Mentions GPA requirement
- References financial need
- Personal and encouraging

---

### ❌ Poor Example 1
> "You match this scholarship. Your GPA is good."

**Why this is bad:**
- Generic and not personalized
- No specific details
- No mention of scholarship name or amount
- Not encouraging

---

### ❌ Poor Example 2
> "First Generation College Student Award, amount $5000, you qualify."

**Why this is bad:**
- Robotic and transactional
- No explanation of WHY they match
- No encouragement
- Poor sentence structure

---

## Implementation Approaches

### Approach 1: Template with Dynamic Parts

```typescript
export function generateScholarshipExplanation(
  student: Student,
  scholarship: Scholarship
): string {
  // Build the opening
  const opening = `The ${scholarship.name} is an excellent match for you.`;
  
  // Build reasons based on eligibility
  const reasons: string[] = [];
  
  // Check GPA
  if (student.gpa >= scholarship.eligibility.gpa_minimum) {
    reasons.push(
      `Your ${student.gpa} GPA exceeds the ${scholarship.eligibility.gpa_minimum} minimum requirement`
    );
  }
  
  // Check major/field of study
  if (scholarship.fields_of_study.length > 0 && 
      scholarship.fields_of_study.includes(student.major)) {
    reasons.push(
      `your ${student.major} major aligns with their focus in ${scholarship.fields_of_study.join(', ')}`
    );
  }
  
  // Check first-generation status
  if (scholarship.eligibility.first_generation && student.first_generation) {
    reasons.push(
      `as a first-generation college student, you embody this scholarship's mission`
    );
  }
  
  // Check financial need
  if (scholarship.eligibility.financial_need && student.financial_need) {
    reasons.push(
      `with demonstrated financial need, you meet a key eligibility requirement`
    );
  }
  
  // Build the body
  const body = reasons.length > 0 
    ? reasons.join(', and ') + '.' 
    : 'You meet the key eligibility criteria.';
  
  // Build the closing
  const closing = `This $${scholarship.amount.toLocaleString()} award from ${scholarship.provider} could significantly support your educational goals.`;
  
  return `${opening} ${body} ${closing}`;
}
```

---

### Approach 2: Structured Builder Pattern

```typescript
class ExplanationBuilder {
  private parts: string[] = [];
  
  addIntro(scholarshipName: string): this {
    this.parts.push(`The ${scholarshipName} is an excellent match for you.`);
    return this;
  }
  
  addGPAMatch(studentGPA: number, minGPA: number): this {
    if (studentGPA >= minGPA) {
      this.parts.push(
        `Your ${studentGPA} GPA exceeds the ${minGPA} minimum requirement.`
      );
    }
    return this;
  }
  
  addMajorMatch(major: string, fields: string[]): this {
    if (fields.includes(major)) {
      this.parts.push(
        `Your ${major} major aligns perfectly with their focus areas.`
      );
    }
    return this;
  }
  
  addFirstGenMatch(): this {
    this.parts.push(
      `As a first-generation college student, you embody this scholarship's mission.`
    );
    return this;
  }
  
  addClosing(amount: number, provider: string): this {
    this.parts.push(
      `This $${amount.toLocaleString()} award from ${provider} could significantly support your educational goals.`
    );
    return this;
  }
  
  build(): string {
    return this.parts.join(' ');
  }
}

export function generateScholarshipExplanation(
  student: Student,
  scholarship: Scholarship
): string {
  const builder = new ExplanationBuilder();
  
  builder.addIntro(scholarship.name);
  
  if (student.gpa >= scholarship.eligibility.gpa_minimum) {
    builder.addGPAMatch(student.gpa, scholarship.eligibility.gpa_minimum);
  }
  
  if (scholarship.fields_of_study.includes(student.major)) {
    builder.addMajorMatch(student.major, scholarship.fields_of_study);
  }
  
  if (scholarship.eligibility.first_generation && student.first_generation) {
    builder.addFirstGenMatch();
  }
  
  builder.addClosing(scholarship.amount, scholarship.provider);
  
  return builder.build();
}
```

---

### Approach 3: Context-Aware Templates

```typescript
type MatchContext = {
  gpaMatch: boolean;
  majorMatch: boolean;
  firstGenMatch: boolean;
  financialNeedMatch: boolean;
  genderMatch: boolean;
  demographicMatch: boolean;
};

function analyzeMatch(student: Student, scholarship: Scholarship): MatchContext {
  return {
    gpaMatch: student.gpa >= scholarship.eligibility.gpa_minimum,
    majorMatch: scholarship.fields_of_study.length === 0 || 
                scholarship.fields_of_study.includes(student.major),
    firstGenMatch: scholarship.eligibility.first_generation === student.first_generation,
    financialNeedMatch: !scholarship.eligibility.financial_need || student.financial_need,
    genderMatch: !scholarship.eligibility.gender || 
                 scholarship.eligibility.gender === student.gender,
    demographicMatch: checkDemographicMatch(student, scholarship)
  };
}

function generateByPriority(
  student: Student, 
  scholarship: Scholarship, 
  context: MatchContext
): string {
  const sentences: string[] = [
    `The ${scholarship.name} is an excellent match for you.`
  ];
  
  // Prioritize the most relevant match reasons
  if (context.firstGenMatch && scholarship.eligibility.first_generation) {
    sentences.push(
      `As a first-generation college student with a ${student.gpa} GPA, you exemplify what this scholarship aims to support.`
    );
  } else if (context.gpaMatch && context.majorMatch) {
    sentences.push(
      `Your ${student.gpa} GPA in ${student.major} exceeds their ${scholarship.eligibility.gpa_minimum} requirement and aligns with their focus areas.`
    );
  } else if (context.gpaMatch) {
    sentences.push(
      `Your ${student.gpa} GPA demonstrates strong academic performance, exceeding the ${scholarship.eligibility.gpa_minimum} minimum.`
    );
  }
  
  // Add closing with amount
  sentences.push(
    `This $${scholarship.amount.toLocaleString()} award from ${scholarship.provider} could significantly support your educational goals.`
  );
  
  return sentences.join(' ');
}

export function generateScholarshipExplanation(
  student: Student,
  scholarship: Scholarship
): string {
  const context = analyzeMatch(student, scholarship);
  return generateByPriority(student, scholarship, context);
}
```

---

## Handling Different Match Types

### GPA Match
```typescript
// Strong GPA (exceeds by 0.5+)
if (student.gpa >= scholarship.eligibility.gpa_minimum + 0.5) {
  return `Your outstanding ${student.gpa} GPA significantly exceeds the ${scholarship.eligibility.gpa_minimum} requirement`;
}
// Meets requirement
else if (student.gpa >= scholarship.eligibility.gpa_minimum) {
  return `Your ${student.gpa} GPA meets the ${scholarship.eligibility.gpa_minimum} minimum requirement`;
}
```

### Major Match (STEM Example)
```typescript
if (scholarship.fields_of_study.includes(student.major)) {
  // Exact match
  return `Your ${student.major} major is specifically listed as an eligible field`;
} else if (isSTEMField(student.major) && scholarship.tags.includes('STEM')) {
  // Related match
  return `Your ${student.major} major aligns with their STEM focus`;
}
```

### First-Generation Match
```typescript
if (scholarship.eligibility.first_generation && student.first_generation) {
  return `As a first-generation college student, you embody this scholarship's mission to support students who are the first in their families to pursue higher education`;
}
```

### Financial Need Match
```typescript
if (scholarship.eligibility.financial_need && student.financial_need) {
  return `With demonstrated financial need, this scholarship's support could make a meaningful difference in your ability to afford college`;
}
```

### Demographic Match (Handle Sensitively)
```typescript
if (scholarship.eligibility.gender === student.gender) {
  return `This scholarship specifically supports ${student.gender} students in your field`;
}

if (scholarship.eligibility.ethnicity?.some(e => student.ethnicity?.includes(e))) {
  return `This scholarship celebrates and supports students with your cultural heritage`;
}
```

---

## Tips for Natural Language

### Vary Your Vocabulary
**Instead of always saying "meets requirement":**
- "exceeds the minimum"
- "aligns perfectly with"
- "demonstrates eligibility through"
- "satisfies the criteria"
- "qualifies based on"

### Use Encouraging Language
- "excellent match"
- "strong fit"
- "great opportunity"
- "could significantly support"
- "aligns perfectly with"
- "embodies the mission"

### Connect to Impact
- "could make a meaningful difference"
- "support your educational goals"
- "help bridge the funding gap"
- "enable you to focus on your studies"
- "reduce financial burden"

---

## Edge Cases to Handle

### No Specific Criteria Matched (Open Scholarship)
```typescript
if (scholarship.fields_of_study.length === 0 && 
    !scholarship.eligibility.first_generation &&
    !scholarship.eligibility.financial_need) {
  return `The ${scholarship.name} welcomes students from all backgrounds. Your ${student.gpa} GPA and dedication to ${student.major} make you a competitive candidate for this ${scholarship.amount.toLocaleString()} award.`;
}
```

### Multiple Strong Matches
```typescript
const matchCount = countStrongMatches(student, scholarship);
if (matchCount >= 3) {
  return `The ${scholarship.name} is an exceptional fit. You meet multiple key criteria including...`;
}
```

### Renewable Scholarships
```typescript
if (scholarship.renewable) {
  return `...This renewable $${scholarship.amount.toLocaleString()} award could support you throughout your college career if you maintain the ${scholarship.renewable_conditions}.`;
}
```

---

## Testing Your Implementation

### Test with Sample Students

```typescript
// Test 1: Maria Garcia -> Women in STEM
const explanation1 = generateScholarshipExplanation(
  mariGarcia,  // 3.6 GPA, CS, Female
  womenInSTEM  // 3.2 min GPA, STEM majors, Female
);
console.log(explanation1);
// Should mention: GPA, CS/STEM, gender, amount

// Test 2: Tyler Johnson -> Rural Students Fund
const explanation2 = generateScholarshipExplanation(
  tylerJohnson,    // 2.8 GPA, rural, first-gen
  ruralStudents    // Rural requirement, first-gen focus
);
console.log(explanation2);
// Should mention: rural background, first-gen, financial need

// Test 3: Generic Scholarship
const explanation3 = generateScholarshipExplanation(
  anyStudent,
  communityLeadership  // No specific major requirement
);
console.log(explanation3);
// Should still be personalized and encouraging
```

---

## Code Organization

### Recommended File Structure

```
src/
├── services/
│   ├── ai/
│   │   ├── explanation-generator.ts    # Main logic
│   │   ├── templates.ts                # Text templates
│   │   └── match-analyzer.ts           # Analyze match context
│   └── matching/
│       └── scholarship-matcher.ts      # Matching logic
├── types/
│   ├── student.ts
│   └── scholarship.ts
└── utils/
    └── formatters.ts                   # Format currency, etc.
```

### Clean Interface

```typescript
// explanation-generator.ts
export interface ExplanationGenerator {
  generate(student: Student, scholarship: Scholarship): string;
}

export class MockExplanationGenerator implements ExplanationGenerator {
  generate(student: Student, scholarship: Scholarship): string {
    // Your implementation here
  }
}

// Later you can add:
export class OpenAIExplanationGenerator implements ExplanationGenerator {
  // Real API implementation
}
```

This makes it easy to swap implementations!

---

## Bonus: Make It Configurable

```typescript
type ExplanationConfig = {
  maxLength?: number;        // Character limit
  includeDeadline?: boolean; // Mention deadline
  includeCallToAction?: boolean; // "Apply today!"
  tone?: 'formal' | 'friendly' | 'encouraging';
};

export function generateScholarshipExplanation(
  student: Student,
  scholarship: Scholarship,
  config: ExplanationConfig = {}
): string {
  // Generate based on config
  const explanation = buildExplanation(student, scholarship);
  
  if (config.includeDeadline && isDeadlineSoon(scholarship.deadline)) {
    explanation += ` The deadline is ${formatDate(scholarship.deadline)} - apply soon!`;
  }
  
  if (config.maxLength && explanation.length > config.maxLength) {
    return truncate(explanation, config.maxLength);
  }
  
  return explanation;
}
```

---

## Evaluation Criteria

We'll evaluate your mock AI implementation on:

1. **Personalization (5 pts)**
   - Does it reference specific student attributes?
   - Does it vary based on match type?
   - Does it feel personalized, not generic?

2. **Quality (5 pts)**
   - Is it 2-4 sentences as specified?
   - Is it encouraging and helpful?
   - Does it include scholarship name, amount, provider?
   - Is the language natural?

3. **Code Quality (5 pts)**
   - Is the code clean and readable?
   - Good function/variable names?
   - Appropriate abstraction?
   - Easy to maintain/extend?

---

## Want to Upgrade to Real API Later?

Design with this interface:

```typescript
// ai-service.interface.ts
export interface AIService {
  generateExplanation(
    student: Student, 
    scholarship: Scholarship
  ): Promise<string>;
}

// mock-ai.service.ts
export class MockAIService implements AIService {
  async generateExplanation(
    student: Student, 
    scholarship: Scholarship
  ): Promise<string> {
    // Your template logic
    return generateScholarshipExplanation(student, scholarship);
  }
}

// openai.service.ts (future)
export class OpenAIService implements AIService {
  async generateExplanation(
    student: Student, 
    scholarship: Scholarship
  ): Promise<string> {
    // OpenAI API call
  }
}

// app.ts - Easy switching!
const aiService: AIService = process.env.USE_REAL_AI === 'true'
  ? new OpenAIService()
  : new MockAIService();
```

This shows excellent software engineering even if you only implement the mock!

---


This approach tests your ability to:
- Understand personalization logic
- Write clean, maintainable code
- Generate natural language programmatically
- Think about user experience


Good luck! 🚀
